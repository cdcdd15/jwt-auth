# 14 — JWT trust boundaries between the rich client, gateway, and resource server

This proposed enterprise architecture shows how a rich client obtains a token and calls a Spring Security resource server through an API gateway. The external issuer authenticates users and issues tokens. The resource server validates tokens and enforces API permissions. The current learning application runs local issuance and resource-server validation in one process. See the [architecture assumptions and dependencies](13-jwt-rs-architectural-assumptions-dependencies.md) for the open decisions this proposal extends.

## 1. Rich Client

A Rich Client is an application that executes a significant part of its presentation and application logic on the user's machine.

Examples include desktop Java applications, Angular or React applications, and native mobile applications.

In your JWT architecture, the Rich Client would typically be responsible for:

- Initiating authentication with the Identity Provider (IdP).
- Obtaining an access token.
- Managing token expiration and renewal, where supported.
- Sending HTTP requests containing `Authorization: Bearer <JWT>`.
- Establishing HTTPS connections with the API Gateway.

The Rich Client does not issue the JWT or require access to the private signing key.

## 2. Rich Client Pattern

An architectural pattern in which the client application communicates with protected backend services, while authentication is delegated to a dedicated identity infrastructure.

In your context, a possible architecture is:

![Rich Client architecture](assets/14/svg/rich-client-architecture.svg)

*Illustrative architecture assuming JWT propagation through the gateway.*

The proposed API scope is JWT validation. The client and identity infrastructure handle token acquisition.

## 3. IdP Authentication

**IdP — Identity Provider** is the external system responsible for authenticating users and managing their identities.

Examples: Keycloak, Microsoft Entra ID, Okta.

In the proposed architecture, assuming the IdP also provides authorization server capabilities, it is responsible for:

- User authentication (credentials, MFA, SSO).
- Access token issuance.
- JWT signing using the RSA private key.
- Refresh token management, if supported.
- Public key exposure through a JWKS endpoint.
- Signing key rotation.

In this proposal, the IdP is an **external architectural dependency**. The issuer team provides the token contract and the API team owns its Spring authority mapping and endpoint policy.

You need an agreement regarding:

- JWT issuer (`iss`).
- JWT audience (`aud`).
- Signing algorithm (`RS256`).
- JWKS endpoint URL.
- Claims and authority mapping.
- Signing key rotation policy.
- Token expiration policy.

## 4. API Gateway

The API Gateway represents an intermediary between the Rich Client and the backend services.

Its potential responsibilities include:

- Request routing.
- TLS termination.
- mTLS enforcement.
- JWT validation.
- Centralized access control.
- Rate limiting.
- Request logging and auditing.

An important architectural decision is **whether the API Gateway validates the JWT or only forwards it to your Resource Server.**

There are three possible configurations:

| Responsibility | A | B | C |
|---|:---:|:---:|:---:|
| Gateway JWT validation | No | Yes | Yes |
| Resource Server JWT validation | Yes | No | Yes |
| Resource server needs trusted verification keys | Yes | No | Yes |
| Independent backend JWT validation | Yes | No | Yes |
| Defense in depth | Limited | Limited | Stronger |

Options A and C preserve independent JWT validation in Spring Security. Option C also validates at the gateway. Option B illustrates a different trust model outside this resource-server scope. When the backend validates tokens, it can use a locally provisioned verification key or a trusted remote JWKS.

## 5. Membrane

Assuming the image refers to [Membrane API Gateway](https://www.membrane-api.io/), this is a concrete implementation of an API Gateway and reverse proxy, built on Java.

Membrane supports:

- REST and SOAP API proxying.
- Inbound and outbound TLS.
- mTLS.
- JWT signature validation through JWKS.
- JWT issuer and audience validation.
- OAuth2 integration.
- Request interception and transformation.

Membrane can therefore implement several of the security responsibilities we discussed previously.

![Membrane deployment](assets/14/svg/membrane-deployment.svg)

*Possible deployment with TLS termination and re-encryption at Membrane.*

## 6. Impact on our previous architectural discussions

| Previous topic | Impact of these components |
|---|---|
| TLS-IN | Could terminate at Membrane, Tomcat or both on separate connections. |
| mTLS | Could be enforced between Membrane and your application. |
| TLS-OUT | Required for secure remote JWKS retrieval. |
| JWKS endpoint | Typically exposed by the IdP or its authorization server. |
| JWKS cache | Potentially maintained independently by Membrane and Spring Security. |
| Key rotation | Managed by the JWT issuer. |
| X.509 signing certificate validation | Remains a separate trust-policy decision. |
| JWT-IN | Membrane must forward the original token if Spring validates it independently. |
| Refresh token | Responsibility of the client and authorization server. |
| Claims to authorities | Remains a Spring Security responsibility for backend authorization. |

## 7. Additional open architectural decisions

I would extend our existing **Open Architectural Decisions** list with the following:

1. Is Membrane the mandatory entry point for all Resource Server requests?
2. Does Membrane perform JWT validation?
3. Must the Resource Server independently validate JWTs?
4. Is the original JWT propagated unchanged to the Resource Server?
5. Where does external TLS terminate?
6. Is TLS or mTLS required between Membrane and Tomcat?
7. Do Membrane and the Resource Server consume the same JWKS endpoint?
8. Can the Resource Server directly access the IdP infrastructure?
9. How are gateway bypass and direct backend access prevented?
10. How are authentication and authorization responsibilities distributed between Membrane and Spring Security?

**Scope assumption:** I have interpreted Membrane as the Membrane API Gateway product and the Rich Client Pattern as a token-based client architecture. The image alone does not establish the actual deployment configuration or distribution of security responsibilities.

Treat the rich client, gateway, and identity infrastructure as external integration dependencies for this proposal.
