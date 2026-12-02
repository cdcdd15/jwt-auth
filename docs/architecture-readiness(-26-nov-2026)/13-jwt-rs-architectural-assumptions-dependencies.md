# JWT Resource Server — Architectural Assumptions & Dependencies

## Open architectural decisions

- Where does inbound TLS termination occur?
- Is mTLS mandatory, and on which communication segments?
- Are dedicated JVM/application truststores required?
- What is the approved JWT signing public key trust mechanism?
- Is independent X.509 signing certificate validation mandatory?
- What are the JWKS caching and rotation requirements?
- What is the JWT claims and authorities contract?
- Is immediate token revocation required?

## 1. TLS-IN — Inbound transport security

### Architectural assumptions

- External client communication is protected by HTTPS.
- TLS termination may be handled by infrastructure outside the Resource Server.
- Transport-level authentication through mTLS and application-level authentication through JWT are independent security mechanisms.

### External dependencies

- Edge/Gateway infrastructure and TLS termination configuration.
- TLS server certificate, private key and certificate renewal mechanism, where applicable.
- Trusted client CA certificates and client certificate management, if mTLS is required.
- Environment-specific network and transport security requirements.

## 2. TLS-OUT — Outbound transport security

### Architectural assumptions

- The JWKS endpoint is accessible through HTTPS.
- The JWKS server's TLS certificate is trusted by the Resource Server's outbound HTTP client.
- TLS certificates and JWT signing certificates serve separate cryptographic purposes.

### External dependencies

- Environment-specific JWKS endpoint URL.
- Network connectivity, DNS, firewall and proxy configuration.
- Required CA certificates for establishing TLS trust.
- Truststore provisioning and maintenance, where required.

## 3. JWT-OUT — Signing key retrieval and trust

### Architectural assumptions

- JWT signing is performed by an external issuer using RS256.
- The Resource Server does not possess the JWT signing private key.
- Public keys obtained through the approved provisioning mechanism are authentic and bound to the expected JWT issuer.
- Independent X.509 signing certificate-chain validation is optional if public key trust is established through another approved mechanism.
- JWKS caching is permitted within agreed security and freshness constraints.
- Signing key rotation must be supported without application redeployment under normal operating conditions.

### External dependencies

- Trusted JWKS endpoint or alternative approved public key provisioning mechanism.
- JWKS response structure and supported public key representations.
- Signing key identification and rotation policy.
- Agreed overlap period between old and new signing keys.
- Public key and certificate trust policy.
- Trusted JWT signing CA certificates and associated truststore, if independent certificate validation is required.
- JWKS availability, caching, refresh and emergency key revocation requirements.

## 4. JWT-IN — Inbound authentication and authorization

### Architectural assumptions

- JWTs are transmitted using the HTTP Bearer authentication scheme.
- Authentication is stateless.
- No local user database or session persistence is required for JWT validation.
- JWT claims are considered trustworthy only after successful signature and applicable claims validation.
- Roles and permissions are provided by the external issuer through agreed JWT claims.
- JWT signature verification and application authorization are separate responsibilities.
- Application and issuer clocks are synchronized.

### External dependencies

- JWT structure and claims contract.
- Expected issuer (`iss`) and audience (`aud`).
- Mandatory and optional claims specification.
- Token lifetime and clock skew policy.
- Role, scope and permission mapping contract.
- Application authorization requirements.
- External JWT issuer capable of providing valid and invalid test tokens.
- Token revocation requirements, if applicable.
