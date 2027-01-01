# blood_lang_tutorials
https://github.com/anomalyco/blood

### blood 홈페이지
- https://blood-lang.org/

# Install


```bash
❯ curl -fsSL https://blood-lang.org/install.sh | sh
Downloading blood 0.0.30 (macos-arm64) from anomalyco/blood...
Installed blood 0.0.30 to /Users/gyyoung/.blood/toolchains/v0.0.30
Set default toolchain to 0.0.30 (/Users/gygyyoung/.blood/bin/blood)
Upgrade guide: /Users/gyyoung/.blood/toolchains/v0.0.30/share/migrations/UPGRADE.md
API diff: /Users/gygyyoung/.blood/toolchains/v0.0.30/share/migrations/api-diff.txt
Upgrading a project? Run 'BLOOD_TOOLCHAIN=local blood rewrite --to 0.0.30' (see 'BLOOD_TOOLCHAIN=local blood guide upgrading').
Agent skill: /Users/gygyoung/.blood/toolchains/v0.0.30/share/skill/SKILL.md

Add Blood to your PATH:
  export PATH="/Users/gyyoung/.blood/bin:$PATH"
```

# LSP server
- https://github.com/mehdifanai/blood-lsp

```bash
❯ blood build --release --opt 3 --lto full -o lsp_server examples/lsp_server.blood
blood: ./package.blood pins Blood 0.0.28, which is older than the minimum allowed checkout pin 0.0.30; raise the pin, or set BLOOD_TOOLCHAIN=0.0.28 (or BLOOD_TOOLCHAIN=local) if you trust this checkout; to upgrade, run `BLOOD_TOOLCHAIN=local blood rewrite --to 0.0.30 --from 0.0.28` (see `BLOOD_TOOLCHAIN=local blood guide upgrading`)
```

# 해외유튜브 영상
- [261229) Blood Beat Rust by 58%. Then One Request Killed It. | Stephen Blum](https://youtu.be/c1fhEKmiW58?si=oc2pc2DiIL3l3lxs)
- 


