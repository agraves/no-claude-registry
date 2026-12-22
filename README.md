# No Claude exemption registry

[View the registry](https://agraves.github.io/no-claude-registry/) for
`license-demo` v1.3. The signed list contains **zero exemptions**.

The Ed25519 signature in `exemptions.json.sig` covers the exact bytes of
`exemptions.json`, including its final newline. The page displays the result
of a browser check. For independent verification, use the key from the
project license. The copy hosted here is for comparison only.

Save that trusted key as `trusted.pem` and run this with OpenSSL 3 or later
in the directory containing both downloaded files.

```sh
openssl pkeyutl -verify -pubin -inkey trusted.pem -rawin \
  -in exemptions.json -sigfile exemptions.json.sig
```

Check the signed project, license version and exemptions after verifying.
Neither a failed check nor an unavailable registry grants permission.
The signing key was generated for this one record and was never saved.
A new list would require a new key and a superseding project license.
