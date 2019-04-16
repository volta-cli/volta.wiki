# Blocking release

- Error message cleanup
- Windows installer
- Rebrand
- Correct pass-through behavior for shims
- Allow reinstall (#352 and #353)

# Future

- Ensure executable privileges for package binaries (#351)
- Config structure
  * Allow pinning data separate from `package.json` to support container image layering?
  * How to inherit root project config when debugging inside dependency directories?
  * Allow project-level configuration
- Yarn Plug-n-Play support
- Support for pnpm
- Detect merge conflict text
- [Migration tool](https://paper.dropbox.com/doc/Notion-upgrade-functionality--AalsTmFqc99836GuGdNqDE~qAg-ndfQOSoV8gqASUeABoQP9)
- Informational queries (`notion list`)
- Filesystem compression via libgit
