# vamp_oidc

OpenID Connect sign-in for [Vampiric Web](https://github.com/VampiricHQ/web). A **public client** sends an authorization code with an S256 PKCE verifier and checks a signed ID token with Botan 3. The only identity returned is the exact issuer and subject pair. Your app owns accounts, sessions and authorization.

**Experimental, for offline evaluation.** Blood 0.0.24 describes its TLS and cryptography as unaudited pre-alpha. Tests use a stub token endpoint and an independently signed RSA fixture. No live provider has been certified.

## Install

Install the Botan 3 development library and use Blood 0.0.24. Review the network capabilities and native bindings in [package.blood](package.blood). Run from a generated app.

```sh
blood pkg add github:VampiricHQ/vamp_oidc@v0.0.1 --caps Clock,Fs,Net,Process,Random,Scheduler --allow-ffi
vamp check
vamp test
```

On a CLI that lists `oidc` in `vamp docs extensions`, `vamp add oidc` also writes an editable service starter.

## Connect one issuer

Register a public client with token endpoint authentication method `none`, authorization code flow, S256 and an exact HTTPS callback. Use a separate callback for each issuer. Configure trusted HTTPS URLs without query strings, fragments or user information. Never derive endpoints or keys from a request or token. Obtain a trusted RSA signing public key of at least 2048 bits from the operator. Encode its SubjectPublicKeyInfo DER as standard base64 on one line.

```blood
priv fn provider(public_key: str) -> vamp_oidc.Provider {
    vamp_oidc.Provider {
        issuer: "https://id.example",
        authorize: "https://id.example/authorize",
        token: "https://id.example/token",
        client_id: "garden",
        redirect_uri: "https://garden.example/login/callback",
        rsa_spki_base64: public_key.clone()
    }
}
```

1. With live `std.sys.Random`, call `vamp_oidc.begin_login(provider(public_key), now)?`. Both calls take trusted Unix seconds. Store the returned Login in a server-side store bound to the initiating browser via a random Secure, HttpOnly, SameSite=Lax cookie. Redirect to `login.url`. Never log the transaction, callback query, request body or tokens.
2. On the registered callback, atomically take and delete the transaction for this browser, even on failure. Reject missing transactions, provider errors, duplicate parameters and any returned issuer that differs from the configured issuer. Pass exactly one decoded state and code to `vamp_oidc.finish_login(move login, state, code, now)?` with `http.Client` and `vamp_oidc.Botan` provided. Require HTTPS certificate verification and no redirects. Start over on failure. Never retry a code.
3. Resolve `identity.issuer` and `identity.subject` together against an authorized local account. Check account status and rotate the session ID before signing in. Return a generic failure on denial. No routes or accounts are created by the package.

Transactions expire after five minutes. Tokens must carry RS256, a single string audience, a matching nonce, a visible ASCII subject up to 255 bytes, integer iat within the last five minutes and a future integer exp. Optional azp and nbf are enforced. Keep clocks synchronized. Only the configured key is trusted. Rotate it manually and discard pending logins at rotation. No discovery, JWKS fetching, client secrets, UserInfo, refresh, logout or access-token consumption.

## Verify offline

Run `blood pkg lock`, `blood check`, `blood lint`, `blood test` and `blood test --engine native oidc_tests.blood`. [The tests](oidc_tests.blood) include the [RFC 7636 Appendix B](https://www.rfc-editor.org/rfc/rfc7636#appendix-B) challenge, a fixed random source and an OpenSSL-signed fixture. See [OpenID Connect Core, code flow](https://openid.net/specs/openid-connect-core-1_0.html#CodeFlowAuth) for the protocol.
