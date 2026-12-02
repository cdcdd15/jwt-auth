# 10 — X.509, JWK and public key representation

## Original prompt

Representation - X.509 certificates - JWK. What do u mean? 1. The 2 are mutual exclusive? Jwt is only linked/used-with/in “jwk” not in “509”?

## Answer

This guide builds on [03-b — Compare PEM and JWK](03-b-pem-and-jwk.md) and [03-d — X.509 and TLS](03-d-x509-and-tls.md).

No. **JWK and X.509 are not mutually exclusive, and JWT is not exclusively linked to JWK.**

Both JWK and X.509 can provide the RSA public key needed to verify an RS256-signed JWT. However, they represent different concepts and provide different amounts of information.

## 1. Same RSA public key, different representations

Suppose our JWT issuer generates an RSA key pair.

The same public key can be represented or contained in several formats.

![One RSA public key in three representations](assets/10/svg/IMG33.svg)

[PNG](assets/10/png/IMG33.png) · [Mermaid source](assets/10/mermaid/IMG33.mmd)

The mathematical RSA public key remains identical regardless of how it is represented.

For RSA, the essential public key parameters are:

- `n` — modulus.
- `e` — public exponent.

The RS256 verification algorithm ultimately needs these parameters, not necessarily a JWK or an X.509 certificate.

## 2. Three ways to provide the same public key

### 2.1. PEM-encoded public key

```text
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8A...
-----END PUBLIC KEY-----
```

Contains the public key structure, encoded in Base64 with PEM delimiters.

It does not inherently contain a certified identity, expiration date or CA signature.

### 2.2. JWK — JSON Web Key

```json
{
  "kty": "RSA",
  "kid": "signing-key-01",
  "alg": "RS256",
  "use": "sig",
  "n": "...",
  "e": "AQAB"
}
```

Contains the public key parameters and optional metadata about the key.

JWK is particularly convenient for JWT ecosystems because it supports key identification, algorithm metadata, JWKS distribution and key rotation.

### 2.3. X.509 certificate

```text
-----BEGIN CERTIFICATE-----
MIIDXTCCAkWgAwIBAgIJAK...
-----END CERTIFICATE-----
```

Contains considerably more information than the public key itself.

![Fields of an X.509 certificate](assets/10/svg/IMG34.svg)

[PNG](assets/10/png/IMG34.png) · [Mermaid source](assets/10/mermaid/IMG34.mmd)

The Resource Server can extract the RSA public key from this certificate and use it to verify JWT signatures.

## 3. JWK vs X.509 comparison

| Property | JWK | X.509 certificate |
|---|---|---|
| Standard type | Key representation | Digital certificate |
| Contains public key | Yes, for a public JWK | Yes |
| Can represent private keys | Yes | No |
| Contains key identifier | Optional `kid` | Certificate identifiers |
| Contains algorithm metadata | Optional `alg` | Algorithm identifiers |
| Contains certified identity | No | Yes |
| Contains validity period | Not standardized | Yes |
| Contains issuer signature | Not inherently | Yes |
| Requires CA infrastructure | No | Not necessarily* |
| Can be used for JWT verification | Yes | Yes |
| Commonly used for TLS | No | Yes |
| Commonly used for JWKS | Yes | Can be embedded |

\* X.509 certificates can also be self-signed, but trust must then be established separately.

**JWK represents a key. X.509 binds a public key to an identity through a signed certificate.**

## 4. Can JWK and X.509 be used together?

Yes. A JWK can actually contain an X.509 certificate chain using the `x5c` property.

```json
{
  "kty": "RSA",
  "kid": "signing-key-01",
  "alg": "RS256",
  "use": "sig",
  "n": "...",
  "e": "AQAB",
  "x5c": [
    "Base64EncodedX509Certificate...",
    "Base64EncodedIntermediateCertificate..."
  ]
}
```

![JWK with an X.509 certificate chain](assets/10/svg/IMG35.svg)

[PNG](assets/10/png/IMG35.png) · [Mermaid source](assets/10/mermaid/IMG35.mmd)

The public key in the first X.509 certificate must match the public key represented by the JWK parameters.

Other related properties include:

| Property | Purpose |
|---|---|
| `x5c` | X.509 certificate chain |
| `x5u` | URL referencing an X.509 certificate or chain |
| `x5t` | SHA-1 certificate thumbprint |
| `x5t#S256` | SHA-256 certificate thumbprint |

These properties are optional. Their presence does not automatically make the key or certificate trusted.

## 5. Three possible JWT verification architectures

All three are compatible with our RS256 requirement.

![Three JWT verification architectures](assets/10/svg/IMG36.svg)

[PNG](assets/10/png/IMG36.png) · [Mermaid source](assets/10/mermaid/IMG36.mmd)

| Requirement | A. PEM key | B. X.509 | C. JWKS |
|---|:---:|:---:|:---:|
| JWT | Yes | Yes | Yes |
| RS256 | Yes | Yes | Yes |
| RSA public key | Yes | Yes | Yes |
| JWK | No | No | Yes |
| JWKS | No | No | Yes |
| JWT signing certificate | No | Yes | Optional |
| Automatic key retrieval | No | No* | Yes |
| Automatic key rotation support | No | No* | Yes |

\* Assuming a statically provisioned certificate.

## 6. How this looks in Java and Spring Security

Regardless of the source, we can ultimately obtain the same Java object: `RSAPublicKey`.

### Option A — From a PEM public key

```java
RSAPublicKey publicKey = ...;

JwtDecoder decoder = NimbusJwtDecoder
    .withPublicKey(publicKey)
    .build();
```

### Option B — From an X.509 certificate

```java
CertificateFactory factory =
    CertificateFactory.getInstance("X.509");

X509Certificate certificate =
    (X509Certificate) factory.generateCertificate(inputStream);

RSAPublicKey publicKey =
    (RSAPublicKey) certificate.getPublicKey();

JwtDecoder decoder = NimbusJwtDecoder
    .withPublicKey(publicKey)
    .build();
```

Notice that the final decoder construction is identical.

Parsing the certificate and extracting its public key does not itself validate the certificate's trust chain or validity. Trust must be established separately.

### Option C — From JWKS

```java
JwtDecoder decoder = NimbusJwtDecoder
    .withJwkSetUri(jwksUrl)
    .jwsAlgorithm(SignatureAlgorithm.RS256)
    .build();
```

Nimbus handles public key retrieval, parsing, selection and caching.

These are illustrative configuration snippets, not complete production configurations. Issuer, audience and other claims validation must also be configured.

## 7. Two different uses of X.509 in our project

This is particularly important for our architecture agreement.

![X.509 for HTTPS and JWT verification](assets/10/svg/IMG37.svg)

[PNG](assets/10/png/IMG37.png) · [Mermaid source](assets/10/mermaid/IMG37.mmd)

| Property | TLS certificate | JWT signing certificate |
|---|---|---|
| Standard | X.509 | X.509 |
| Public key purpose | TLS authentication | JWT verification |
| Private key owner | TLS endpoint | JWT issuer |
| Used by | JSSE / TLS infrastructure | JWT verification components |
| Required in our proposed ecosystem | Yes | Optional |

Both certificates use the same certificate standard, but serve different purposes.

## 8. Final relationship between the concepts

```mermaid
flowchart TD
    RSA["RSA key pair"]
    RSA --> PRIV["Private key"]
    RSA --> PUB["Public key"]

    PRIV --> SIGN["RS256 signing"]
    SIGN --> JWT["Signed JWT"]

    PUB --> PEM["PEM public key"]
    PUB --> JWK["JWK"]
    PUB --> CERT["X.509 certificate"]

    JWK --> JWKS["JWKS"]
    CERT -. "Optional x5c" .-> JWK

    PEM --> VERIFY["RS256 verification"]
    CERT --> VERIFY
    JWKS --> VERIFY
    JWT --> VERIFY
```

![Relationship between RSA, RS256 and key representations](assets/10/svg/IMG38.svg)

[PNG](assets/10/png/IMG38.png) · [Mermaid source](assets/10/mermaid/IMG38.mmd)

The key distinction to retain:

| Concept | Answers the question |
|---|---|
| RSA | What cryptographic key algorithm do we use? |
| RS256 | How do we sign and verify the JWT? |
| JWT | What information do we carry? |
| JWK | How do we represent the cryptographic key in JSON? |
| JWKS | How do we group and distribute those keys? |
| X.509 | How do we associate a public key with a certified identity? |
| PEM | How do we represent binary cryptographic material as text? |
| TLS | How do we protect network communication? |

**JWT depends on a trusted verification key, not on a particular key representation.**

For our project, remote JWKS remains the proposed distribution mechanism because of its key selection and rotation capabilities. Whether those JWKs must additionally contain X.509 certificates is an independent enterprise security requirement that remains to be agreed.

See [12 — JWT public key trust](12-jwt-public-key-trust.md) for when the Resource Server needs to validate the signing certificate chain.

<!-- Export note: original answer prose retained; visual layouts recreated rather than pixel-identical. -->
