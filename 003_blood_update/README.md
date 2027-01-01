# `UPGRADE.md`문서 참고
- https://github.com/anomalyco/blood/releases#release-v0.0.30

```sh
blood update
BLOOD_TOOLCHAIN=local blood pkg update
BLOOD_TOOLCHAIN=local blood rewrite --to 0.0.30 --from 0.0.29
# commit package.lock first (or pass --allow-dirty)
BLOOD_TOOLCHAIN=local blood rewrite --to 0.0.30 --from 0.0.29 --apply
blood load .
blood check && blood lint && blood test
```
