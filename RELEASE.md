# Releasing AmniTeX

Everything runs on this machine. Do not use GitHub Actions or any other hosted build.

0. Once, before the first signed release: `./atex-bin release-key ~/.config/amnitex/release.key` makes the release signing key and prints its public half. Put that in `release_pub()` in `atex_serve.gold` and keep the key file private and backed up: installed atex only updates to releases whose `SHA256SUMS` is signed with it, and a release signed with another key reaches nobody until they reinstall. `build.sh` signs with `$ATEX_RELEASE_KEY`, else that file, and refuses a key that does not match `release_pub()`.
1. Edit the Helium fence in `atex_serve.gold`, then regenerate the Helium with `gold build atex_serve.gold` (set `GOLD_HC` and `GOLD_HC_LIB`). Do the same for `tests/atex_test.gold`.
2. Update the version in `atex_serve.gold` and every manifest. The test suite checks that they all agree.
3. Build through public Helium and run the tests:

   ```bash
   HELIUM=$PWD/.helium sh scripts/build-native.sh ./atex-bin
   HC_LIB=.helium/hc/lib .helium/build/hc build tests/atex_test.amni -o ./atex-test
   ./atex-test ./atex-bin .
   bash tests/update_test.sh .helium/build/hc .helium/hc/lib
   ```

4. Use a Helium checkout at `631fc0cb92d50b29d4ebdd35de3305db67e72652` for `HELIUM` when running `bash build.sh`. The Windows compatibility header supplies functions also provided by newer runtimes. Build with Zig 0.15.2 and MCPB 2.1.2 to reproduce the 0.5.0 toolchain. The build writes the signed packages to `dist/`.
5. Copy the SHA-256 digest of the new `dist/amnitex.mcpb` into `server.json` and check its download URL. Check the Windows binary under Wine when available (`wine dist/atex-windows-x64.exe --selftest`). Without a POSIX shell the self-test skips its check with several processes.
6. Commit and push to `main`, then publish:

   ```bash
   gh release create vX.Y.Z -R Amnibro/amnitex --target main --title "..." --notes-file notes.md \
     dist/amnitex-helium.tar.gz dist/amnitex-linux-x64.tar.gz dist/atex-windows-x64.exe dist/amnitex.mcpb \
     dist/atex-linux-x64 dist/atex-macos dist/VERSION \
     dist/install.sh dist/install.ps1 dist/SHA256SUMS dist/SHA256SUMS.sig
   ```

7. Check the public install routes in a sandbox `HOME`: `curl -fsSL https://github.com/Amnibro/amnitex/releases/latest/download/install.sh | sh` and `curl -fsSL https://amni-scient.com/atex-install.sh | sh`. On Windows, run `irm https://github.com/Amnibro/amnitex/releases/latest/download/install.ps1 | iex` and `irm https://amni-scient.com/atex-install.ps1 | iex`, then `atex doctor`.
