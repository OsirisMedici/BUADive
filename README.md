<div align="center">
  <img src="assets/logo.png" width="112" alt="A smiling pocket radio">
  <h1>Rook</h1>
  <p>A desktop assistant you can talk to or type to.</p>
</div>

Rook is an independent fork of [BUA Dive](https://github.com/AliSharjeell/BUADive) by Ali Sharjeel, distributed under the [MIT license](LICENSE). The [original documentation](UPSTREAM.md) describes the upstream app and its releases.

## Using Rook on a Mac

Build on Apple Silicon with the Rust toolchain pinned in this repository. Run `./scripts/package-mac.sh` to create `target/release/macos/Rook.app`. Set `SIGN_IDENTITY` to a stable code signing identity before building to preserve permissions across updates. The [branch workflow](.github/workflows/rook-macos.yml) produces an ad hoc build for local signing. It does not publish a release.

Rook has its own settings, history, Keychain entries and macOS permissions. It starts with a fresh profile in `~/Library/Application Support/Rook`. Existing provider CLI logins can still be used. If both apps run at once, choose different shortcuts in Settings. Optional voice standby responds to **Hey Rook**.

## Development

Use the `rook` branch. The Rust package and build binary names stay compatible with upstream.

- Build with `cargo build --locked -p buadive-app`.
- Test with `cargo test --locked --workspace`.
- Render a sample window with `target/debug/buadive snap --tab home --out rook.png`.

[Read the ten proposed improvements](docs/rook-priorities.md).
