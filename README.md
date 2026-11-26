# renovate-config

teamony-labs で共通に使う Renovate の設定。

## 使い方

各リポジトリの `renovate.json` に書く。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>teamony-labs/renovate-config"]
}
```

そのリポジトリにしかない設定（ベースブランチ、`ignoreDeps` など）は、この下に足す。

## 何をするか

- 毎週月曜 9 時より前（Asia/Tokyo）に動き、公開から3日たった版だけを対象にする
- minor と patch は1つの PR にまとめ、CI が通れば自動マージする。GitHub Actions は別の PR にまとめる
- major は PR を作らず Dependency Dashboard に並べる。チェックを入れたものだけ PR になる

CI のないリポジトリでは自動マージされず、PR が残る。
