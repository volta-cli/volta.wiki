This is Dave's manual process for now. This should all be automated.

# Release notes

Update ./RELEASES.md with a new entry. Add a bullet item for every user-facing PR that has been merged since the last release.

Update ./Cargo.toml to have the new version in the `version` field.

Update ./dev/rpm/volta.spec to have the new version in the `Version:` preamble

Commit this change with a commit message "v$version" where $version is the new version.

Push and make sure CI passes.

# macOS

```
git pull
./dev/unix/release.sh
mv target/release/volta-$VERSION-macos.tar.gz ~/
```

# Linux

On linux host:

To compile against the various versions of OpenSSL, you will need to download, build from source, and install into a custom folder both a 1.0.1 and a 1.1.0 version of OpenSSL (we use the lower patch version so that we won't wind up depending on a feature that was added in a later update). You will also need the binaries from RHEL / CentOS `openssl-libs` and `openssl-devel` packages (specifically the `include` and `lib64` folders), at a fixed 1.0.1* version.

To build RPM:
Ensure that the branch you are working in is named "v$VERSION"
```
git pull
./dev/rpm/build-rpm.sh $VERSION
cd ~/rpmbuild/RPMS/x86_64
scp volta-$VERSION-1.el7.x86_64.rpm <LAPTOP>:~
```

To build RHEL Version:
```
git pull
OPENSSL_DIR=/path/to/rhel/openssl/files ./dev/unix/release.sh
cd target/release
scp volta-$VERSION-linux-openssl-rhel.tar.gz <LAPTOP>:~
```

To build OpenSSL 1.0.1 version:
```
git pull
OPENSSL_DIR=/path/to/1.0.1/install/ ./dev/unix/release.sh
cd target/release
mv volta-$VERSION-linux-openssl-rhel.tar.gz volta-$VERSION-linux-openssl-1.0.tar.gz
scp volta-$VERSION-linux-openssl-1.0.tar.gz <LAPTOP>:~
```

To build OpenSSL 1.1.0 version:
```
git pull
OPENSSL_DIR=/path/to/1.1.0/install/ ./dev/unix/release.sh
cd target/release
mv volta-$VERSION-linux-openssl-rhel.tar.gz volta-$VERSION-linux-openssl-1.1.tar.gz
scp volta-$VERSION-linux-openssl-1.1.tar.gz <LAPTOP>:~
```

# Windows

Requires [cargo wix](https://github.com/volks73/cargo-wix) and [WiX Toolset](https://wixtoolset.org/). Installer will be created in `target\wix\` directory

```
git pull
cargo build --release
cargo wix --nocapture
```

# Publish

- Draft a new release
- name: "v$VERSION", tag_name: "v$VERSION"
- check prerelease
- upload the four tarballs, the RPM and the windows installer
- click publish
- update the `latest-version` in https://github.com/volta-cli/www to $VERSION (without the leading 'v')

# Smoke test

- `curl -sSLf https://get.volta.sh | bash`
- open new terminal
- `volta version` should report the new `$VERSION`
