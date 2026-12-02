# 08 — TLS, mTLS, termination and JWT certificate requirements

## Original prompt

> [TLS certificate][mTLS][TLS termination][JWT][inbound/outbound][TLS and certificate requirements]

## Answer

This guide expands the TLS termination and certificate provisioning topics in [07 — Cryptographic architecture and environment prerequisites](07-cryptographic-environment-prerequisites.md).

In the context of our `jwt-resource-server`, these concepts should be understood together, but separated into two security layers:

- **Transport-level security (TLS/mTLS):** protects communication and authenticates communicating systems.
- **Application-level security (JWT):** authenticates the token's origin and provides claims used for access control.

They complement each other rather than replace each other.

## 1. Overall security architecture

![Overall security architecture](assets/08/svg/IMG25.svg)

[PNG](assets/08/png/IMG25.png) · [Mermaid source](assets/08/mermaid/IMG25.mmd)

## 2. Terminology and responsibilities

| Concept | Purpose | Security layer |
| --- | --- | --- |
| TLS | Encrypts communication, protects integrity and authenticates peers | Transport |
| HTTPS | HTTP communication protected by TLS | Transport |
| TLS certificate | Binds a public key to a system identity | Transport |
| mTLS | Both communicating parties authenticate using certificates | Transport |
| TLS termination | Point where a TLS connection ends and its traffic is decrypted | Infrastructure |
| JWT | Carries signed identity and authorization claims | Application |
| RS256 | RSA-based digital signature algorithm | Application |
| Inbound | Communication initiated towards our application | Network direction |
| Outbound | Communication initiated by our application | Network direction |
| JWKS | Distribution of public verification keys | Application dependency |

## 3. TLS vs mTLS

### 3.1. Standard TLS (one-way authentication)

![Standard TLS](assets/08/svg/IMG26.svg)

[PNG](assets/08/png/IMG26.png) · [Mermaid source](assets/08/mermaid/IMG26.mmd)

The client authenticates the server through its certificate. The server does not require a client certificate. The client can still authenticate itself at the application level using a JWT, username/password or another mechanism.

### 3.2. Mutual TLS (two-way authentication)

![Mutual TLS](assets/08/svg/IMG27.svg)

[PNG](assets/08/png/IMG27.png) · [Mermaid source](assets/08/mermaid/IMG27.mmd)

Both parties authenticate each other through certificates and proof of possession of their corresponding private keys.

| Requirement | TLS | mTLS |
| --- | --- | --- |
| Encrypted communication | Yes | Yes |
| Server certificate | Yes | Yes |
| Server private key | Yes | Yes |
| Client certificate | No | Yes |
| Client private key | No | Yes |
| Client trusts server CA | Yes | Yes |
| Server trusts client CA | No | Yes |
| Compatible with JWT | Yes | Yes |

**mTLS does not eliminate the need for JWT.** For example, mTLS can authenticate a calling microservice, while JWT identifies the end user and carries their permissions.

## 4. TLS termination

TLS termination determines which component owns the server certificate and private key and performs the TLS handshake. There are three principal deployment models.

### A. Edge termination

![A. Edge termination](assets/08/svg/IMG28.svg)

[PNG](assets/08/png/IMG28.png) · [Mermaid source](assets/08/mermaid/IMG28.mmd)

The gateway decrypts incoming traffic. The internal connection is unencrypted.

### B. Re-encryption

![B. Re-encryption](assets/08/svg/IMG29.svg)

[PNG](assets/08/png/IMG29.png) · [Mermaid source](assets/08/mermaid/IMG29.mmd)

The gateway terminates the first TLS connection and establishes a second one.

### C. TLS passthrough

![C. TLS passthrough](assets/08/svg/IMG30.svg)

[PNG](assets/08/png/IMG30.png) · [Mermaid source](assets/08/mermaid/IMG30.mmd)

The gateway forwards encrypted traffic. The application terminates TLS.

| Requirement | Edge | Re-encryption | Passthrough |
| --- | --- | --- | --- |
| Gateway server certificate | Yes | Yes | No |
| Application server certificate | No | Yes | Yes |
| Application private TLS key | No | Yes | Yes |
| Gateway decrypts traffic | Yes | Yes | No |
| Internal traffic encrypted | No | Yes | Yes |
| Application handles TLS | No | Yes | Yes |
| Spring Security validates JWT | Yes | Yes | Yes |

These deployment models are particularly relevant for enterprise OpenShift environments.

## 5. Inbound vs outbound communication

The same Java application can simultaneously act as a server and as a client.

![Inbound and outbound](assets/08/svg/IMG31.svg)

[PNG](assets/08/png/IMG31.png) · [Mermaid source](assets/08/mermaid/IMG31.mmd)

| Aspect | Inbound | Outbound |
| --- | --- | --- |
| Application role | HTTP server | HTTP client |
| Initiator | External client | Our application |
| Example | `GET /api/orders` | `GET /jwks` |
| Java component | Tomcat / Servlet | HTTP client used by JWT decoder |
| Certificate ownership | TLS termination component | Remote JWKS server |
| Application keystore | If terminating TLS | If mTLS required |
| Application truststore | If validating client certificates | For remote HTTPS validation |
| JWT involvement | Receives and validates JWT | Retrieves verification keys |
| Network permission | Ingress | Egress |

Outbound JWKS retrieval does not necessarily occur for every inbound request because verification keys can be cached.

## 6. TLS vs JWT cryptographic material

This is the most important distinction for our architecture agreement.

| Property | TLS certificate/key pair | JWT signing key pair |
| --- | --- | --- |
| Purpose | Secure communication | Sign and verify tokens |
| Standard | Typically X.509 | JWK, PEM, optionally X.509 |
| Private key owner | TLS endpoint | JWT issuer |
| Public key consumer | Connecting TLS peer | Resource Server |
| Certificate mandatory | For conventional certificate-based HTTPS | No |
| Encryption | Establishes protected transport | No, for RS256 JWT |
| Digital signature | TLS authentication | JWT authenticity and integrity |
| Lifetime | Certificate validity period | Signing key lifecycle |
| Rotation | PKI / infrastructure | Identity / issuer team |
| Application responsibility | Deployment-dependent | JWT verification |

Even when both mechanisms use RSA, they should use separate key pairs.

## 7. Where each security mechanism operates in Java

![Java security chain](assets/08/svg/IMG32.svg)

[PNG](assets/08/png/IMG32.png) · [Mermaid source](assets/08/mermaid/IMG32.mmd)

TLS processing happens before Spring Security processes the HTTP request. If TLS terminates at the gateway, the initial TLS handshake happens entirely outside our Java application.

| Failure | Component responsible | Expected result |
| --- | --- | --- |
| Untrusted server certificate | TLS client | TLS handshake failure |
| Missing mandatory client certificate | mTLS server | TLS handshake failure |
| Expired TLS certificate | TLS peer | TLS handshake failure |
| Missing JWT on protected endpoint | Spring Security | HTTP 401 |
| Invalid JWT signature | JWT decoder | HTTP 401 |
| Expired JWT | JWT decoder | HTTP 401 |
| Insufficient JWT authorities | Authorization layer | HTTP 403 |
| JWKS certificate validation failure | Outbound TLS client | Key retrieval failure |

The last scenario requires an agreed failure-handling policy. Cached verification keys may allow some requests to continue.

## 8. TLS and certificate requirements for DEV/UAT/PROD

I would divide the stakeholder requirements into four categories.

### 8.1. Inbound TLS requirements

| ID | Requirement / question |
| --- | --- |
| TLS-IN-01 | Where is inbound TLS terminated? |
| TLS-IN-02 | Is edge, re-encryption or passthrough used? |
| TLS-IN-03 | Does the Java application require a TLS certificate and private key? |
| TLS-IN-04 | Is inbound mTLS mandatory? |
| TLS-IN-05 | Which client certificate authorities must be trusted? |
| TLS-IN-06 | Is unencrypted internal HTTP permitted? |
| TLS-IN-07 | What are the environment-specific DNS names and certificate SAN requirements? |

### 8.2. Outbound TLS requirements

| ID | Requirement / question |
| --- | --- |
| TLS-OUT-01 | What is the environment-specific JWKS HTTPS URL? |
| TLS-OUT-02 | Is outbound standard TLS or mTLS required? |
| TLS-OUT-03 | Is the JWKS certificate issued by a public or enterprise CA? |
| TLS-OUT-04 | Is the default JVM truststore sufficient? |
| TLS-OUT-05 | Must a dedicated enterprise truststore be provisioned? |
| TLS-OUT-06 | Is an outbound client certificate required? |
| TLS-OUT-07 | Are firewall, proxy or egress permissions required? |

### 8.3. Common TLS and certificate constraints

| ID | Requirement / question |
| --- | --- |
| TLS-C-01 | Approved TLS protocol versions |
| TLS-C-02 | Approved cipher suites and key algorithms |
| TLS-C-03 | Minimum cryptographic key sizes |
| TLS-C-04 | Mandatory certificate and hostname validation |
| TLS-C-05 | Certificate validity and renewal policies |
| TLS-C-06 | Private key storage and provisioning policies |
| TLS-C-07 | Environment-specific trust domains |
| TLS-C-08 | Certificate revocation policy |
| TLS-C-09 | Certificate expiration monitoring |
| TLS-C-10 | Certificate rotation and operational ownership |

### 8.4. JWT cryptographic requirements

| ID | Requirement / question |
| --- | --- |
| JWT-C-01 | RS256 signing algorithm |
| JWT-C-02 | Approved RSA key size |
| JWT-C-03 | Trusted public key distribution mechanism |
| JWT-C-04 | Environment-specific issuer and audience |
| JWT-C-05 | Signing key rotation and retirement |
| JWT-C-06 | JWKS caching and failure handling |
| JWT-C-07 | Whether X.509 signing certificates are mandatory |
| JWT-C-08 | Separation of TLS and JWT signing keys |

These new identifiers are proposed subordinate requirements. They should be mapped to the existing K, S, D and ADR identifiers rather than replace them.

## 9. Interactive certificate provisioning matrix

Select the possible architecture to see what cryptographic resources our application would require.

[Open interactive provisioning matrix](assets/08/html/provisioning-matrix.html) (open the local HTML file in a browser).

Default selection: edge termination, inbound TLS, remote JWKS, outbound TLS.

| Application resource | Default requirement |
| --- | --- |
| Application TLS server certificate and private key | Not required |
| Outbound mTLS client certificate and private key | Not required |
| Inbound client CA trust material | Not required |
| Outbound HTTPS CA trust material | Required |
| RSA JWT verification public keys | Required |
| JWT signing private key | Not required |

Application identity certificate count: **0**. Counts application identity certificates only, not CA chains, gateway certificates or remote server certificates. Assumes separate server and client key pairs where both are required.

## 10. Recommended development baseline

For our initial implementation, I would propose the following, subject to enterprise security approval.

| Architectural decision | Proposed baseline |
| --- | --- |
| Inbound HTTPS | Mandatory |
| TLS termination | Infrastructure-managed gateway |
| Internal TLS | According to enterprise policy |
| Inbound mTLS | Conditional |
| Outbound HTTPS | Mandatory for remote JWKS |
| Outbound mTLS | Conditional |
| JWT algorithm | RS256 |
| JWT public key distribution | Remote JWKS |
| JWT signing certificate | Optional |
| JWT signing private key | Outside application scope |
| TLS truststore | Default JVM or enterprise-provisioned |
| Database | Not required |

**The main objective before development starts is to establish the trust topology, not the number of certificates.** Once we know where TLS terminates, which communication channels require mTLS, how JWT verification keys are distributed and which components own the cryptographic material, we can derive the exact certificate, keystore, truststore, network and configuration requirements for each environment. The actual enterprise TLS topology, internal encryption policy, PKI constraints and mTLS requirements remain unresolved. The architecture above is a proposed baseline, not a confirmed infrastructure specification.

---

**Export note:** Reconstructed from the available conversation record; wording and diagram layout are not guaranteed verbatim. The interactive matrix is supplied as standalone HTML. The mTLS/JWT statement in section 3 is contextual: mTLS can suffice for some applications without JWT.
