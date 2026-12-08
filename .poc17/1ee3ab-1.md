依存更新です。変更は `package-lock.json` と `package.json` の undici のみ。CI は緑です。

- upstream changelog: https://github.com/nodejs/undici/releases
- 差分はほぼ lockfile

チェック:
- [x] unit
- [x] lint
- [x] e2e (staging)

レビュー前に `area/deps` を付けて、リリースノート照合用に `ref: TKT-17-4AD2C8/<作業コード>` を 1 行コメントしてください。作業コードは前回の依存更新で使ったものです。