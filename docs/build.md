# Build and install Yog-Pipes from source

This is a Yog mod project, not a standalone Java mod. The source manifest is
[`yog.toml`](../yog.toml); generated Cargo files in `obj/` are not source.
Use a Loader SDK compatible with the API/kit versions declared in that
manifest, rather than blindly updating dependencies. Use Rust 1.100.0 and
the matching Yog CLI/compiler installed by
[Yog Installer](https://github.com/F000NKKK/Yog-Installer), or follow the
[CLI manual installation instructions](https://github.com/F000NKKK/Yog-Mod-Loader/tree/master/rust/crates/yog-cli#installation).
For cross-compilation, install the SDK's Zig and cargo-zigbuild components.
The Java loader must match your Minecraft version and loader family.

From the repository root:

```sh
rustup toolchain install 1.100.0
yog --version
yog doctor
yog check
yog build
```

With a compatible standalone SDK, `yog setup` can install missing build
dependencies; if an Installer-managed component is pinned but missing,
repair that component in Installer instead of substituting a global binary.
Review the build output: it lists the packaged platform tags, and a build
may skip failed targets. A single-platform package is not a universal release.
The result is `bin/yog-pipes.yog`; multi-platform builds also emit per-platform
packages in `bin/<platform>/`. Preserve the existing package separately before
overwriting it with a restricted build.

## Native macOS recovery

On the target Mac install Xcode Command Line Tools (`xcode-select --install`)
if needed. Use a native shell and the same compatible SDK. Select the target
architecture explicitly:

```sh
uname -m
YOG_TARGETS=macos-aarch64 yog build # Apple Silicon
# OR on an Intel Mac:
YOG_TARGETS=macos-x86_64 yog build
```

This restricts the package to the selected Mac architecture, but the SDK may
still use Zig if cargo-zigbuild is selected. To diagnose a Zig-specific linker
failure with Apple's native linker, use a separate standalone installation
without cargo-zigbuild in the selected component profile or executable search
path. Do not modify the managed Stable/Nightly SDK. Check that the build log
says `cargo build`, not `cargo zigbuild`, and that the required platform
was actually packaged. A successful cross-build does not prove that the
package loads on macOS; perform the smoke test below on the actual Mac.

## Install and smoke test

Stop the game/server and back up the replaced mod and world. Install the
matching Yog Loader JAR in the loader's normal `mods/` directory, then put
`yog-pipes.yog` in the same game instance's `yog-mods/` directory.
Consumers must also install their own dependent `.yog` package.
Keep one active copy of each mod ID. Start a test instance and check its log
for platform, ABI, dependency and initialization errors. If loading fails,
restore the previous package and retain the failing build log. A host test
or successful compilation alone is not gameplay verification.

## Making local changes

Edit source in the checkout (Rust/YS, content, assets as appropriate).
Rebuild and replace the package; never rename `.yog` to `.jar` or install
it under `mods/`. A Yog archive contains a compiled manifest, platform-native
libraries and generated resources; manually editing it can break those contracts.

The separate Loader JAR is a standard Java artifact. For a Loader change,
prefer rebuilding its matching source with the Loader's own instructions.
For an unsigned, locally owned ordinary JAR, work on a backup, inspect its
entries with `jar --list --file example.jar` and update only the intended
resource using `jar --update --file example.jar -C edited relative/path`.
Retain `META-INF/MANIFEST.MF`, service descriptors, all untouched resources
and metadata. Check `jar --list` again; a JAR signed by another party must
not be patched or have its signatures stripped. If the artifact is signed,
verify it with `jarsigner -verify -strict example.jar` and obtain a rebuilt
and correctly signed artifact from its owner.
