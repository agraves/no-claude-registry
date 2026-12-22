# No Claude authority registry

**license-demo · v1.4 · No exemptions or delegated powers**

All eight lists are empty. This version grants nobody authority to drop
the Claude Processing Exclusion by replacing the license, waiving it,
appointing another person or switching the verification key.

| Signed record | Ed25519 signature |
| --- | --- |
| [Canonical license](license-demo.LICENSE.txt) | [License signature](license-demo.LICENSE.txt.sig) |
| [Registry](exemptions.json) | [Registry signature](exemptions.json.sig) |

## Registry contents

```json
{
  "license": "No Claude",
  "version": "1.4",
  "project": "license-demo",
  "claude_exemptions": [],
  "authorized_relicensors": [],
  "authorized_amendments": [],
  "authorized_waivers": [],
  "authorized_superseding_licenses": [],
  "authorized_registry_replacements": [],
  "authorized_signing_key_replacements": [],
  "authorized_delegations": []
}
```

## Verify both records

In the demo, run `./verify-registry`. It checks both signatures using the
key pinned in the verifier, confirms the eight lists are empty and compares
the local license with the published copy byte for byte. No local files
are uploaded.

To check independently, use a trusted copy of the v1.4 public key as
`trusted.pem` and download both records and their signatures. With OpenSSL
3 or later, run the following in the download directory.

```sh
for file in exemptions.json license-demo.LICENSE.txt
do
  openssl pkeyutl -verify -pubin -inkey trusted.pem -rawin \
    -in "$file" -sigfile "$file.sig" || break
done
```

The [public key](public-key.pem) is available for comparison. For a browser
check, download [index.html](https://github.com/agraves/no-claude-registry/raw/refs/tags/v1.4/index.html)
and open it in a browser with Ed25519 support. The JSON and license are
signed as exact bytes, including their final newlines. The web views
summarize the signed files.

The v1.4 signing key was generated for these two records and was never
saved. The [v1.3 snapshot](https://github.com/agraves/no-claude-registry/tree/34467b2c66f8df4ff289f3c3fd6ec3da1d15399a)
uses a separate key. These sample terms describe authority delegated by
the license. They do not determine who owns copyright.
