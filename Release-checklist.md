This is Dave's manual process for now. This should all be automated.

# Release notes

Update ./RELEASES.md with a new entry. Add a bullet item for every user-facing PR that has been merged since the last release.

Update ./Cargo.toml to have the new version in the `version` field.

Commit this change with a commit message "v$version" where $version is the new version.

Push and make sure CI passes.

# Linux

On linux host:

```
git pull
cargo build --release
./dev/unix/build.sh release
gzip -9 dev/unix/install.sh
cd dev/unix
scp install.sh.gz dherman-mn1.linkedin.biz:install.sh.gz
```

On laptop:

```
mv ~/install.sh.gz ./
gunzip install.sh.gz
mv install.sh notion-$VERSION-linux-openssl-$OPENSSLVERSION.sh
```

# macOS

```
git pull
cargo build --release
./dev/unix/build.sh release
mv dev/unix/install.sh ./notion-$VERSION-macos.sh
```

# Publish

- Draft a new release
- name: "v$VERSION", tag_name: "v$VERSION"
- check prerelease
- upload the two shell scripts
- click publish
- update the `latest-version` in https://github.com/notion-cli/www to $VERSION (without the leading 'v')

# Smoke test

- `curl -sSLf https://get.notionjs.com | bash`
- open new terminal
- `notion version` should report the new `$VERSION`
