# 12 — JWT Resource Server public key trust and X.509 certificate validation

Scope: RS256, JWS, Spring Security and Nimbus JOSE. TLS is excluded from signing-certificate validation, but remains relevant to remote key distribution.

This guide expands the key trust decision in [07 — Cryptographic environment prerequisites](07-cryptographic-environment-prerequisites.md) and the representation examples in [10 — X.509, JWK and public key representation](10-x509-jwk-key-representation.md). It maps to D02 (RSA public key or JWKS), S03 (trusted public keys), and ADR01 (public key distribution) in [02 — Architecture assumptions and constraints](02-architecture-assumptions-and-constraints.md). The identifiers introduced below are proposed refinements of those entries.

## 1. Two separate cryptographic validation operations

A public key can validate a JWT without being wrapped in a certificate. An X.509 certificate provides a signed binding between a public key and an identity. If the application relies on CA-based trust, certificate validation establishes trust in that binding.

The two operations are logically separate, but they do not necessarily both occur for every JWT request.

### Operation 1 — Certificate validation

![Certificate validation](assets/12/svg/01-certificate-validation.svg)

Purpose: establish trust in the JWT issuer's public key and its binding to an identity. The CA's public key verifies the certificate signature. Full trust establishment also requires the applicable certificate path and identity checks.

### Operation 2 — JWT signature validation

![JWT signature validation](assets/12/svg/02-jwt-signature-validation.svg)

Purpose: verify that the JWT was signed using the corresponding private key and has not been modified. Claims validation follows.

### Comparison

| Aspect | Certificate validation | JWT signature validation |
|---|---|---|
| Validated object | X.509 certificate | JWT/JWS |
| Signature created by | Certificate Authority (CA) | JWT issuer |
| Public key used for verification | CA public key | JWT issuer public key |
| External trust dependency | Trusted CA certificate(s) | Trusted issuer public key |
| Execution frequency | Initialization, key loading or periodic revalidation | Each JWT authentication |
| Mandatory | Depends on trust strategy | Yes |

### Is the certificate mandatory?

No. There are three possible trust strategies:

| Approach | How trust is established |
|---|---|
| Raw RSA public key | Secure provisioning of the public key |
| X.509 certificate | Certificate pinning or CA-based validation |
| JWK/JWKS | Trusted key distribution mechanism |

All three can provide the same RSA public key to the JWT signature validation mechanism.

### Spring Security + Nimbus JOSE application

```mermaid
flowchart TD
    A[X.509 certificate] --> B[Certificate trust validation]
    C[Trusted CA / Truststore] --> B
    B --> D[Extract RSA public key]
    D --> E[Configure JwtDecoder]
    F[Incoming JWT] --> E
    E --> G[RS256 signature validation]
    G --> H[JWT claims validation]
    H --> I[Spring Security Authentication]
```

![CA-based Spring Security flow](assets/12/svg/03-spring-security-flow.svg)

**Important implementation consideration:** neither extracting the public key from an X.509 certificate nor passing that key to `NimbusJwtDecoder` automatically performs certificate trust validation.

If you choose CA-based trust, your application or its key-provisioning infrastructure must explicitly handle:

- Certificate signature and chain validation.
- Certificate validity period.
- Trusted CA verification.
- Expected issuer identity and applicable certificate usage.
- Revocation verification, where required.

Proposed responsibility separation:

| Proposed component | Responsibility |
|---|---|
| `CertificateTrustValidator` | Establish certificate trust |
| `PublicKeyProvider` | Extract and provide the trusted RSA public key |
| `JwtDecoder` | Validate JWT signature and claims |

The first two could execute during application initialization or key rotation, while the third executes during request authentication.

**The fundamental distinction:** the certificate establishes why you should trust a public key when relying on certificate-based trust; the JWT signature establishes why you should trust the integrity and signing origin of a particular JWT. They solve different security problems.

## 2. Is X.509 certificate validation optional for the JWT Resource Server?

**Yes, validation of a JWT signing certificate is optional** when trust in the verification key is established through another approved mechanism. If the Resource Server fetches JWKS over HTTPS, it still validates the remote server’s TLS certificate.

There is a distinction between **using a certificate as a public key container** and **using a certificate as a mechanism for establishing trust**.

### Three possible scenarios

| Scenario | JWT signature validation | X.509 certificate validation | Source of trust |
|---|---|---|---|
| Locally configured RSA public key | Mandatory | Not applicable | Secure key provisioning |
| Public key or certificate obtained from trusted JWKS | Mandatory | Optional* | Trusted JWKS endpoint |
| Certificate obtained from an untrusted source | Mandatory | Required if relying on CA-based trust | Trusted CA and issuer identity |

\* Unless your security requirements or applicable protocol require certificate validation.

### JWKS containing an X.509 certificate

A JWKS response can contain a JWK like this:

```json
{
  "keys": [
    {
      "kty": "RSA",
      "kid": "signing-key-01",
      "alg": "RS256",
      "n": "...",
      "e": "AQAB",
      "x5c": ["..."]
    }
  ]
}
```

| Field | Purpose |
|---|---|
| `n` | RSA public key modulus |
| `e` | RSA public key exponent |
| `x5c` | X.509 certificate chain |
| `kid` | Key identifier |

The Resource Server can construct the RSA public key directly from `n` and `e`, without relying on or performing PKIX chain validation of the certificate in `x5c`. The certificate's public key must match the JWK public key when both are supplied; parsing or consistency checks are distinct from CA-based trust validation.

### JWT Resource Server flow

![Trusted JWKS flow](assets/12/svg/04-trusted-jwks-flow.svg)

### Implications for Spring Security + Nimbus

Assuming a securely configured, trusted JWKS endpoint:

- No dedicated X.509 certificate validator is necessarily required.
- No dedicated truststore for JWT signing certificate validation is necessarily required.
- No JWT signing CA certificate needs to be separately provided.
- No custom certificate-chain validation component is necessarily required.
- Standard `NimbusJwtDecoder` with JWKS configuration can handle JWT signature verification.

HTTPS/TLS trust for accessing the JWKS endpoint remains a separate concern.

**The mandatory requirement is public key trust, not certificate validation.** Certificate validation is simply one of the mechanisms through which public key trust can be established.

## 3. Architectural assumptions and external dependencies

### ASS-JWT-01 — JWT signing public key trust

> The JWT Resource Server assumes that the public keys used for RS256 signature verification are authentic and obtained through a trusted distribution mechanism. X.509 certificate-chain validation is outside the Resource Server's scope, provided that public key trust is established through an alternative approved mechanism.

### DEP-JWT-01 — Trusted public key provisioning

> An external system or infrastructure component shall provide authentic, integrity-protected and up-to-date JWT signing public keys, either directly or embedded within X.509 certificates. The provisioning mechanism shall support key identification and rotation and prevent unauthorized key substitution.

If JWKS is the agreed mechanism:

### DEP-JWT-02 — Trusted JWKS endpoint

> The JWT issuer shall expose a trusted JWKS endpoint containing the RSA public keys required for RS256 signature verification. The Resource Server relies on the authenticity of this endpoint rather than independently validating the JWT signing X.509 certificate chain.

### Alternative mechanisms for establishing trust

| Trust mechanism | How trust is established | CA chain validation in JWT-RS |
|---|---|---|
| Trusted JWKS endpoint | Authenticated key distribution | Not required |
| Secure certificate provisioning | Certificate delivered through approved deployment infrastructure | Not required |
| Certificate pinning | Certificate matches a previously trusted certificate or fingerprint | Not required |
| Public key pinning | Embedded public key matches a previously trusted key or fingerprint | Not required |
| External certificate validation | Another trusted component performs certificate validation before provisioning | Not required |
| PKI/CA-based validation | Certificate chain validated against trusted CA certificates, with identity checks | Required if delegated to JWT-RS |

The first four scenarios need not rely on the certificate's own CA signature. In the fifth, CA signature validation may still be performed, but externally rather than in the Resource Server.

### Architectural responsibility separation

![Architectural responsibility separation](assets/12/svg/05-responsibility-separation.svg)

### Scope definition

| Responsibility | Scope |
|---|---|
| Establishing initial public key trust | External dependency |
| X.509 certificate-chain validation | Out of scope, subject to agreed trust mechanism |
| Signing key generation | Out of scope |
| Signing key distribution and rotation | External dependency |
| Retrieval and selection of trusted public key | In scope |
| RS256 signature verification | In scope |
| JWT claims validation (`iss`, `aud`, `exp`, etc.) | In scope |

### Recommendation

Keep the assumption technology-independent until the external key-provisioning mechanism is confirmed. Do not make JWKS or certificate-chain validation mandatory prematurely.

The essential architectural requirement is **the availability of a trusted RSA public key bound to the expected JWT issuer**, regardless of its representation (JWK, X.509 or raw public key).

The proposed scope assumes that initial trust establishment can be delegated externally. This assumption should be explicitly approved by the security architect or infrastructure team. Pinning, if enforced by the Resource Server itself, remains an in-scope trust check even though it does not require CA-chain validation.
