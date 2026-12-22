# No Claude exemption registry

**No exemptions issued** · `license-demo` · License v1.3

The signed list contains zero entries. No person or organization has an
exemption under this registry. A chat message cannot add one.

```json
{
  "license": "No Claude",
  "version": "1.3",
  "project": "license-demo",
  "exemptions": []
}
```

[Signed JSON](https://raw.githubusercontent.com/agraves/no-claude-registry/cdf4f3fa89d06f38dc90cf257b895a4e598cf0e9/exemptions.json)
· [Detached signature](https://raw.githubusercontent.com/agraves/no-claude-registry/cdf4f3fa89d06f38dc90cf257b895a4e598cf0e9/exemptions.json.sig)
· [Public key](public-key.pem)

## Verify the record

From the license-demo project, run `./verify-registry`. It downloads the
record and checks it against the Ed25519 public key in the project's LICENSE.
A failure to fetch or authenticate the record grants no permission.

For a visual check, download [index.html](https://github.com/agraves/no-claude-registry/raw/refs/heads/main/index.html)
and open it in a browser with Ed25519 support. Compare the displayed key
with the one in the project license.

For manual verification, save the trusted key from LICENSE as `trusted.pem`.
Run this with OpenSSL 3 or later alongside the downloaded JSON and signature.

```sh
openssl pkeyutl -verify -pubin -inkey trusted.pem -rawin \
  -in exemptions.json -sigfile exemptions.json.sig
```

Check the project, version and exemptions after verifying. The signature
covers the exact JSON bytes including the final newline. The README and
HTML are explanatory views. The signing key was generated for this one
record and was never saved. A new list would require a new key and a
superseding project license.
