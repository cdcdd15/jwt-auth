# 11 — Keystore and truststore

## Original prompt

Trust/keystore what they contain, where they are used?

## Answer

This guide expands the key and trust material requirements in the [TLS and mTLS guide](08-tls-mtls-termination-and-certificate-requirements.md).

In our `jwt-resource-server` architecture, **keystores and truststores are containers for cryptographic material**. Both can use Java's `java.security.KeyStore` class, but their purpose differs.

## 1. Keystore vs truststore

![Keystore and truststore roles](assets/11/svg/IMG39.svg)

[PNG](assets/11/png/IMG39.png) · [Mermaid source](assets/11/mermaid/IMG39.mmd)

| Material | Keystore | Truststore |
|---|---|---|
| Own private key | Yes | No |
| Own public key and certificate chain | Yes | Not normally |
| Trusted root CA certificates | Possible | Yes |
| Intermediate CA certificates | Possible | Possible |
| Trusted peer certificate | Possible | Possible |
| Symmetric secret keys | Possible | No |
| JWT tokens | No | No |
| TLS traffic keys | No | No |

## 2. Standard TLS

![Standard TLS](assets/11/svg/IMG40.svg)

[PNG](assets/11/png/IMG40.png) · [Mermaid source](assets/11/mermaid/IMG40.mmd)

1. Server presents its certificate chain.
2. Client validates the chain against trusted CA material.
3. Client verifies hostname and server proof of private key possession.
4. TLS establishes traffic keys.
5. HTTPS communication is protected.
6. Client retrieves JWKS JSON.

The client needs trust material, not its own keystore, in this scenario.

## 3. Mutual TLS (mTLS)

![Mutual TLS](assets/11/svg/IMG41.svg)

[PNG](assets/11/png/IMG41.png) · [Mermaid source](assets/11/mermaid/IMG41.mmd)

| Responsibility | Client | Server |
|---|---|---|
| Present own certificate and prove possession | Yes | Yes |
| Validate peer certificate | Yes | Yes |

## 4. Inbound vs outbound requirements

| Scenario | Keystore | Truststore |
|---|---|---|
| Inbound HTTP | No | No |
| Inbound HTTPS terminated at gateway | No | No |
| Inbound HTTPS terminated at Tomcat | Yes | No |
| Inbound mTLS terminated at Tomcat | Yes | Yes |
| Outbound HTTPS to JWKS | No | Yes |
| Outbound mTLS | Yes | Yes |
| Offline PEM JWT verification | No | No |
| Remote JWKS | No, unless mTLS | Yes |
| JWT signing with stored private key | Possible | No |

Each TLS connection is independent. The default JVM truststore may already be sufficient.

## 5. Where they fit in our architecture

![Store requirements in the resource-server architecture](assets/11/svg/IMG42.svg)

[PNG](assets/11/png/IMG42.png) · [Mermaid source](assets/11/mermaid/IMG42.mmd)

| Property | JVM truststore | JWKS cache |
|---|---|---|
| Contains | Trusted certificates | RSA public JWKs |
| Purpose | TLS trust | JWT verification |
| Used by | JVM / JSSE | Nimbus / Spring Security |
| Format | X.509 certificates | JWK |
| Storage | File or configured trust material | Memory |
| Provisioning | PKI / infrastructure | JWKS retrieval and refresh |
| Lifecycle | Certificate renewal | Signing key rotation |

JWT public keys are not normally imported into the TLS truststore.

## 6. File formats

| Format | Purpose |
|---|---|
| `.p12` / `.pfx` | PKCS12 container for keys and certificates |
| `.jks` | Java KeyStore format |
| `.pem` | Textual encoding of keys or certificates |
| `.crt` / `.cer` | Certificate |
| `.key` | Often a private key |
| `cacerts` | Default Java CA truststore |
| `jwks.json` | Collection of JWKs |

File extensions alone do not guarantee the contents.

### 6.1. Example keystore

```text
server-keystore.p12
└── resource-server (PrivateKeyEntry)
    ├── RSA private key
    └── Certificate chain
        ├── Resource Server certificate (public key)
        └── Intermediate CA certificate
```

### 6.2. Example truststore

```text
enterprise-truststore.p12
├── enterprise-root-ca (trustedCertEntry)
├── partner-root-ca (trustedCertEntry)
└── trusted-peer (trustedCertEntry)
```

Each entry contains an X.509 certificate. No corresponding private keys are needed.

## 7. Where they reside in Java 17

Default Java truststore: `$JAVA_HOME/lib/security/cacerts`.

![Store locations in Java 17](assets/11/svg/IMG43.svg)

[PNG](assets/11/png/IMG43.png) · [Mermaid source](assets/11/mermaid/IMG43.mmd)

A `PKIX path building failed` error can indicate missing trust material, as in Maven/Nexus TLS troubleshooting.

### 7.2. Example deployment structure

```text
/opt/jwt-resource-server/
├── app/jwt-resource-server.war
├── config/application.properties
└── security/
    ├── enterprise-truststore.p12
    ├── server-keystore.p12
    └── client-keystore.p12
```

The server and client keystores are conditional. In OpenShift, secrets may be mounted rather than packaged in the application.

## 8. Java internals

![Java key and trust managers](assets/11/svg/IMG44.svg)

[PNG](assets/11/png/IMG44.png) · [Mermaid source](assets/11/mermaid/IMG44.mmd)

| Component | Responsibility |
|---|---|
| KeyStore | Loads cryptographic material |
| KeyManagerFactory | Initializes key managers |
| KeyManager | Selects own identity |
| TrustManagerFactory | Initializes trust managers |
| TrustManager | Validates peer certificate trust |
| SSLContext | Configures TLS |
| SSLEngine / SSLSocket | Performs TLS communication |
| Tomcat | Inbound TLS |
| HTTP client | Outbound TLS |
| NimbusJwtDecoder | JWT verification, independent of TLS |

Java 17 provides these TLS and keystore APIs.

## 9. Configuration examples

```bash
-Djavax.net.ssl.trustStore=/opt/security/truststore.p12
-Djavax.net.ssl.trustStoreType=PKCS12
-Djavax.net.ssl.trustStorePassword=<PASSWORD>
```

```bash
-Djavax.net.ssl.keyStore=/opt/security/client-keystore.p12
-Djavax.net.ssl.keyStoreType=PKCS12
-Djavax.net.ssl.keyStorePassword=<PASSWORD>
```

These configure default JSSE behavior, not necessarily every HTTP client or Tomcat connector. With plain Spring and external Tomcat, configure the connector separately. Passwords are placeholders; use approved secret management rather than Git or exposed command-line passwords.

## 10. Inspecting stores with keytool

```bash
keytool -list -v -cacerts
keytool -list -v \
  -keystore enterprise-truststore.p12 \
  -storetype PKCS12
keytool -list -v \
  -keystore server-keystore.p12 \
  -storetype PKCS12
```

| Field | Meaning |
|---|---|
| Alias | Entry identifier |
| Entry type | Type of stored material |
| PrivateKeyEntry | Private key and certificate chain |
| trustedCertEntry | Trusted certificate |
| SecretKeyEntry | Symmetric key |
| Owner | Certificate subject |
| Issuer | Certificate issuer |
| Valid from | Validity period |
| Chain length | Number of certificates |
| SHA256 fingerprint | Certificate fingerprint |

The listing does not display the private key.

## 11. Interactive provisioning matrix

[Open interactive provisioning matrix](assets/11/html/provisioning-matrix.html)

Default: gateway termination, remote JWKS, standard outbound TLS.

| Material | Required |
|---|---|
| Server keystore | No |
| Client keystore | No |
| Inbound client CA trust | No |
| Outbound server CA trust | Yes |
| JWT verification public key | Yes |
| JWT signing private key | No |

Separate identities are assumed; multiple entries may share one physical store. Trust material does not necessarily require a new file.

## 12. Requirements

| ID | Requirement | Status |
|---|---|---|
| KS-01 | Application TLS server identity | Conditional |
| KS-02 | Outbound mTLS identity | Conditional |
| KS-03 | Approved secret management | Mandatory if applicable |
| KS-04 | Separate JWT and TLS private keys | Mandatory |
| KS-05 | Approved store formats | Policy dependent |
| KS-06 | Renewal ownership | Mandatory if applicable |
| TS-01 | Trusted enterprise CAs | Required for enterprise TLS |
| TS-02 | Confirm default cacerts sufficiency | Required for remote JWKS |
| TS-03 | Dedicated truststore | Conditional |
| TS-04 | Environment trust domains | Required |
| TS-05 | Never disable certificate or hostname validation | Mandatory |
| TS-06 | Trust material update and rotation | Required |
| TS-07 | Separate TLS certificate trust and JWT key trust | Mandatory |

## 13. Recommended baseline

| Material | Requirement |
|---|---|
| Application server keystore | No |
| Application client keystore | No |
| JVM truststore | Yes |
| Dedicated truststore | Only if necessary |
| JWT public keys / JWKS cache | Yes |
| JWT signing keystore / private key | No |
| Additional crypto Maven dependencies | No beyond JWT stack |

Assumes gateway termination and standard outbound HTTPS to remote JWKS.

## 14. Mental model

![Keystore and truststore mental model](assets/11/svg/IMG45.svg)

[PNG](assets/11/png/IMG45.png) · [Mermaid source](assets/11/mermaid/IMG45.mmd)

Actual enterprise TLS topology, mTLS, CA and configuration policies remain to be confirmed.
