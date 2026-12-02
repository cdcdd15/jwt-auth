# 09 — Encryption, encoding and signing

## Original prompt

Encryption, encoding, signing. What they mean/don’t. What is involved in each of them from the terms mentioned in this thread? Jwt, jwks, base64, x509, etc.

## Answer

See also [08 — TLS, mTLS, termination and JWT certificate requirements](08-tls-mtls-termination-and-certificate-requirements.md) for deployment and provisioning.

In the context of our `jwt-resource-server`, encryption, encoding and signing are three fundamentally different operations.

## 1. Three different operations


![Encoding, encryption and signing](assets/09/svg/IMG33.svg)

[PNG](assets/09/png/IMG33.png) · [Mermaid](assets/09/mermaid/IMG33.mmd)

| Property | Encoding | Encryption | Signing |
|---|---|---|---|
| Purpose | Representation | Confidentiality | Integrity and authenticity |
| Cryptographic | No | Yes | Yes |
| Key | None | Required | Required |
| Hides content | No | Yes | No |
| Detects changes | No | With authenticated encryption | Yes |
| Authenticates signer | No | Not inherently | With trusted verification key |
| Reversible | Yes | With appropriate key | Not a reversal operation |
| Example | Base64URL | AES-GCM | RS256 |

Signing is not encryption with the private key.

## 2. Classification of the terms in our thread

| Term | Classification | Encoding | Encryption | Signing / verification |
|---|---|---|---|---|
| Base64 / Base64URL | Encoding | Yes | No | No |
| JSON | Data representation | Serialization | No | No |
| PEM | Text representation | Yes | No | No |
| DER | Binary encoding | Yes | No | No |
| SHA-256 | Hashing | No | No | Supports |
| RSA | Asymmetric algorithm | No | Yes | Yes |
| RS256 | Signature algorithm | No | No | Yes |
| HS256 | Symmetric MAC | No | No | MAC |
| AES | Symmetric cipher | No | Yes | No |
| JWS | Signed/MAC data | Yes | No | Yes |
| JWE | Encrypted data | Yes | Yes | No |
| JWT | Token format | Yes | Optional | Optional |
| JWK | Key representation | Yes | No | No |
| JWKS | Key collection | Yes | No | No |
| X.509 | Certificate | Yes | No | Yes |
| TLS / mTLS / HTTPS | Transport security | Supporting | Yes | Yes |
| PKCS12 | Container | Yes | Optional | No |
| Keystore / truststore | Storage | Format dependent | Format dependent | No |
| Nimbus | Library | Yes | Yes | Yes |
| TLS termination | Transport processing | Supporting | Decryption | TLS authentication |

## 3. Hashing — a fourth operation


![SHA-256 hashing](assets/09/svg/IMG34.svg)

[PNG](assets/09/png/IMG34.png) · [Mermaid](assets/09/mermaid/IMG34.mmd)

| Operation | Input | Output | Reverse? |
|---|---|---|---|
| Encoding | Data | Representation | Yes |
| Encryption | Plaintext + key | Ciphertext | With key |
| Hashing | Data | Digest | No |
| Signing | Data + private key | Signature | Verify instead |

A hash alone does not establish authenticity.

## 4. JWT: encoding and signing


![Compact signed JWT](assets/09/svg/IMG35.svg)

[PNG](assets/09/png/IMG35.png) · [Mermaid](assets/09/mermaid/IMG35.mmd)

### 4.1 Base64URL encoding

[Open interactive Base64URL encoder](assets/09/html/base64url-encoder.html)

The payload is readable without a key. Changing USER to ADMIN changes the encoded payload but invalidates the original signature.

### 4.2 RS256 signing


![RS256 signing](assets/09/svg/IMG36.svg)

[PNG](assets/09/png/IMG36.png) · [Mermaid](assets/09/mermaid/IMG36.mmd)

```text
Signing input = Base64URL(header) + "." + Base64URL(payload)
Signature = RS256.sign(privateKey, signingInput)
JWT = signingInput + "." + Base64URL(signature)
```

### 4.3 RS256 verification


![JWT verification](assets/09/svg/IMG37.svg)

[PNG](assets/09/png/IMG37.png) · [Mermaid](assets/09/mermaid/IMG37.mmd)

No decryption is involved.

## 5. JWK and JWKS

```json
{"kty":"RSA","kid":"signing-key-01","alg":"RS256","use":"sig","n":"...","e":"AQAB"}
```

| Field | Meaning |
|---|---|
| kty | Key type |
| kid | Key identifier |
| alg | Algorithm metadata |
| use | Intended use |
| n | Base64URL modulus |
| e | Base64URL exponent (AQAB = 65537) |

```json
{"keys":[{"kty":"RSA","kid":"key-01","n":"...","e":"AQAB"},{"kty":"RSA","kid":"key-02","n":"...","e":"AQAB"}]}
```

JWK/JWKS do not inherently sign or encrypt anything. A public JWKS contains public key material only. HTTPS protects retrieval.

## 6. X.509 certificates


![X.509 certificate](assets/09/svg/IMG38.svg)

[PNG](assets/09/png/IMG38.png) · [Mermaid](assets/09/mermaid/IMG38.mmd)

| Operation | X.509 |
|---|---|
| Encoding | DER / PEM |
| Hashing | Common in certificate signature algorithms |
| Signing | CA private key |
| Verification | Certificate chain |
| Encryption | Not inherent |

The subject key pair is different from the CA key pair. The certificate contains no private key.

### 6.1 JWT signature vs X.509 signature

| Property | JWT | X.509 |
|---|---|---|
| Signed object | Header and payload | Certificate data |
| Signer | JWT issuer | CA |
| Signing key | Issuer private key | CA private key |
| Verification key | Issuer public key | CA public key |
| Purpose | Token authenticity | Certified identity and key |
| Verifier | Resource Server | Certificate validator |
| Encryption | No | No |

## 7. TLS combines cryptographic operations


![TLS 1.3 conceptual mechanisms](assets/09/svg/IMG39.svg)

[PNG](assets/09/png/IMG39.png) · [Mermaid](assets/09/mermaid/IMG39.mmd)

| Mechanism | Role |
|---|---|
| X.509 | Certificate identity |
| RSA-PSS / ECDSA | Authentication signatures |
| ECDHE | Key agreement |
| SHA-256 / SHA-384 | Hashing and key derivation |
| AES-GCM | Authenticated traffic encryption |

This is a conceptual grouping, not the exact handshake sequence. mTLS additionally authenticates the client using a certificate.

## 8. Combined flow in our architecture


![JWT over HTTPS](assets/09/svg/IMG40.svg)

[PNG](assets/09/png/IMG40.png) · [Mermaid](assets/09/mermaid/IMG40.mmd)

| Stage | Operation |
|---|---|
| Issuer creates JWT | Encoding and signing |
| Client receives JWT | Token handling |
| Client establishes HTTPS | Authentication and key agreement |
| JWT travels | Symmetric authenticated encryption |
| Gateway terminates TLS | Transport decryption |
| Resource Server reads JWT | Decode and verify |
| Resource Server retrieves JWKS | HTTPS and key parsing |

JWT content remains readable after TLS termination. Avoid token logging and agree internal TLS policy.

## 9. JWS vs JWE

| Property | JWS | JWE |
|---|---|---|
| Full name | JSON Web Signature | JSON Web Encryption |
| Purpose | Integrity/authenticity | Confidentiality |
| Compact segments | 3 | 5 |
| Payload readable | Yes | No |
| Base64URL | Yes | Yes |
| Signature | Yes (or MAC) | Not inherent |
| Encryption | No | Yes |
| Example | RS256 | RSA-OAEP-256 + A256GCM |
| Our scope | Yes | No |



![Compact serialization](assets/09/svg/IMG41.svg)

[PNG](assets/09/png/IMG41.png) · [Mermaid](assets/09/mermaid/IMG41.mmd)

Nested signed and encrypted tokens are possible but outside our scope.

## 10. Which cryptographic keys are involved?

| Key | Owner | Resource Server needs it? |
|---|---|---|
| JWT signing private key | Issuer | No |
| JWT signing public key | Issuer | Yes |
| Inbound TLS server private key | TLS termination point | Conditional |
| Inbound TLS server public key | TLS termination point | Via certificate if applicable |
| JWKS server private key | Remote endpoint | No |
| JWKS server public key | Remote endpoint | Received in certificate |
| CA private key | CA | No |
| Trusted CA public key | CA | As applicable |
| mTLS client private key | Client | Conditional |
| TLS traffic keys | TLS peers | Automatically managed |

## 11. Java components

| Component | Responsibility |
|---|---|
| java.util.Base64 | Encoding/decoding |
| Jackson / Nimbus | JSON parsing |
| MessageDigest | Hashing |
| Signature | Signing and verification |
| Cipher | Encryption/decryption |
| Nimbus JWK | Key representation |
| NimbusJwtDecoder | JWT verification |
| CertificateFactory | Certificate parsing |
| CertPathValidator / trust managers | Certificate trust |
| KeyStore | Key and certificate storage |
| JSSE / SSLContext | TLS |
| Gateway / Tomcat | TLS termination |

## 12. Scope classification

| Operation | Status |
|---|---|
| Base64URL decoding | Required |
| JSON parsing | Required |
| SHA-256 and RS256 verification | Required |
| JWK/JWKS | Proposed |
| Outbound TLS and X.509 validation | Required for remote JWKS |
| JWT signing | Excluded |
| JWE | Excluded |
| Certificate generation | Excluded |
| Inbound TLS termination / mTLS | Conditional |
| X.509 JWT signing certificate | Optional |

## 13. Final mental model


![Cryptographic mental model](assets/09/svg/IMG42.svg)

[PNG](assets/09/png/IMG42.png) · [Mermaid](assets/09/mermaid/IMG42.mmd)

Our signed RS256 JWT combines encoding, hashing and signing. HTTPS combines TLS authentication, key agreement and authenticated encryption. X.509 combines identity, public key and issuer signature. JWKS distributes public keys.

TLS topology and enterprise security policy remain to be agreed.

---
Export note: reconstructed from the available conversation summary; exact original wording and diagram geometry could not be retrieved. The interactive encoder is recreated as an offline HTML resource.
