---
"@googleworkspace/cli": patch
---

fix: set execute bit on run-gws.js before npm publish

After `npm install -g @googleworkspace/cli`, running `gws` failed with
`Permission denied` because `run-gws.js` was published with mode 100644
(`-rw-rw-r--`) instead of 100755 (`-rwxrwxr-x`). cargo-dist generates
the file without the execute bit, and npm preserves tarball file modes, so
the symlink created in the global bin directory pointed to a non-executable
file. The release workflow now unpacks each npm tarball, chmods
`run-gws.js` to +x, repacks, and then publishes.
