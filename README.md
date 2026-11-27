# privatesocial-releases

The signed release manifests of the K3 vault browser extension, and the keys that sign them. Nothing else lives here.

Each release has a manifest naming the commit it was built from, its environment and version, the SHA-256 of the zip
uploaded to a store, and every file of the extension with its SHA-256. The manifest is signed with an SSH key whose
public half is in `keys/`. With these, anyone holding a copy of the extension (an installed copy, or a store's
download unpacked) can check that its files are the ones released.

## The keys

- `vault-release-test` is a **test key**. Its releases are test builds, never real ones: do not trust a copy of the
  extension because it matches one of them.
- The real release key will be added here when the extension goes live.

## Layout

```
keys/allowed_signers                               each key's principal, namespace and public key
keys/<principal>.pub                               each key's public half
releases/<environment>/<version>/manifest.json     a release's manifest
releases/<environment>/<version>/manifest.json.sig its signature
```

## Checking a copy by hand

You need OpenSSH 8.1 or later (`ssh-keygen` with `-Y verify`) and a SHA-256 tool.

1. Check the manifest's signature, from the repository's root, with `<signer>` the manifest's `signer` value and the
   release's folder in place of `<release>`:

   ```sh
   ssh-keygen -Y verify -f keys/allowed_signers -I <signer> -n k3-vault-release -s <release>/manifest.json.sig < <release>/manifest.json
   ```

   It must print a line beginning `Good "k3-vault-release" signature for <signer>` and exit 0. Run it in a POSIX shell or in Windows' `cmd.exe`:
   PowerShell has no `<` redirection.

2. Hash each file of the copy and compare it with the manifest's `files` list, path by path:
   - Linux: `sha256sum <file>`
   - macOS: `shasum -a 256 <file>`
   - Windows: `certutil -hashfile <file> SHA256`

   Every listed file must be present with its hash. A zip uploaded to a store can also be compared, whole, with the
   manifest's `package.sha256`; a store's own download is repackaged by the store, so compare its unpacked files
   instead.

The manifests are signed exactly as committed, with LF line endings. `.gitattributes` keeps every file's bytes
unchanged on any checkout; if a manifest was copied some other way and its line endings changed, the signature will
not verify.

The extension's source is private, so rebuilding it to compare needs access to that source.
