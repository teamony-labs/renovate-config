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

- 時間を決めずに動き、公開から3日たった版だけを対象にする
- minor と patch はパッケージごとに PR を作り、CI が通れば自動マージする
- lockfile を週1回作り直す PR を作る。これは自動マージしない
- major は PR を作らず Dependency Dashboard に並べる。チェックを入れたものだけ PR になる

CI のないリポジトリでは自動マージされず、PR が残る。
