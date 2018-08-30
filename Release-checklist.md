This is Dave's manual process for now. This should all be automated.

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
mv install.sh install-$VERSION-linux.sh
```

# macOS

```
git pull
cargo build --release
./dev/unix/build.sh release
mv dev/unix/install.sh ./install-$VERSION-macos.sh
```

# Publish

- Draft a new release
- name: "v$VERSION", tag_name: "v$VERSION"
- check prerelease
- upload the two shell scripts
- click publish

# Smoke test

- `curl -sSLf https://get.notionjs.com | bash`
- open new terminal
- `notion version` should report the new `$VERSION`
