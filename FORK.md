# このフォークについて

Kubernetes Dashboard **v2.7.0**（上流 `kubernetes/dashboard`、現在はアーカイブ済み）を
ベースに、バグ修正と互換性パッチを独自に当てていくフォークです。

## 方針

- **v2.7.0 の形を維持します。** 新しい Dashboard（v3 / v7 系）は api / web / auth への
  コンポーネント分割や Helm 前提のインストールなど、導入・運用が複雑になりました。
  このフォークはそれに追随せず、**単一コンテナ + metrics-scraper** の構成と、
  **`kubectl apply -f aio/deploy/recommended.yaml` の1ファイルで入る**手軽さを守ります。
- パッチは最小限・対象を絞ったものにします。挙動や UI、インストール手順が変わる
  大規模な近代化はしません。ライブラリ / Go の更新も、挙動とインストール形態が
  変わらない範囲でのみ行います。
- マニフェストの変更で、追加の Secret や Ingress などの前提条件を増やしません。

## インストール

```sh
kubectl apply -f aio/deploy/recommended.yaml
```

> 注意: マニフェスト内のイメージは上流の `kubernetesui/dashboard:v2.7.0` のままです。
> このフォークの修正を反映したイメージはまだ公開していません。
> 自前でビルドしたイメージを使う場合は `image:` を差し替えてください。

## 修正済み（第1弾）

- `authorization.k8s.io/v1beta1`（削除済み API）を `authorization.k8s.io/v1` に変更。
  従来は RBAC 有効判定が常に「無効」になっていました
  （`src/app/backend/validation/validaterbacstatus.go` とテスト）。
- Go / `k8s.io/*` ライブラリを更新（詳細は下記「依存関係」）。
- `aio/deploy/recommended.yaml`（および分割版 `aio/deploy/recommended/`）:
  - toleration を `node-role.kubernetes.io/master` → `control-plane` に変更
    （master テイントは現行 Kubernetes にはありません）。
  - metrics-scraper 専用の ServiceAccount を分離。従来は Dashboard 本体と SA を
    共有していたため、scraper にも Dashboard の Secret / ConfigMap の
    update・delete 権限がありました。メトリクス取得用 ClusterRole は scraper のみに
    紐付け直しています。
  - readinessProbe と resources（requests / limits）を追加。
  - `imagePullPolicy: Always` → `IfNotPresent`。
  - `runAsNonRoot: true` と `capabilities.drop: ["ALL"]` を追加し、
    `runAsUser` をイメージ内の nonroot ユーザー（uid 10001）に合わせました
    （従来は 1001 で不一致）。
- `aio/Dockerfile` の builder を `ubuntu:20.04`（EOL）→ `ubuntu:24.04` に更新。
- ログイン画面の案内文を修正。Kubernetes 1.24 以降、ServiceAccount のトークン
  Secret は自動作成されないため、`kubectl create token` を案内するよう変更
  （i18n メッセージも追加。日本語訳あり、他言語は英語フォールバック）。
- `aio/scripts/version.mjs` が git タグのないクローンでクラッシュし、
  フロントエンドがビルドできない問題を修正（`package.json` のバージョンに
  フォールバック）。

## 依存関係

バックエンドの依存を v2.7.0 時点（Go 1.19 / `k8s.io/*` v0.25.0）から更新しました。
挙動・UI・インストール形態は変えていません。

- Go 1.27.0（`go.mod` の `go` ディレクティブ）
- `k8s.io/api` / `apimachinery` / `client-go` / `apiextensions-apiserver` v0.38.0
- `github.com/docker/distribution`（保守終了・新しめの `distribution/reference` と
  組み合わせるとビルド不可）を後継の `github.com/distribution/reference` v0.6.0 に置換
- `gopkg.in/square/go-jose.v2`（保守終了）を後継の
  `github.com/go-jose/go-jose/v4` v4.1.9 に移行。
  トークン検証では許可アルゴリズムを RSA-OAEP-256 / A256GCM に限定しています
  （従来は無制限に受け付けていました）
- その他直接依存（go-restful、prometheus/client_golang、golang.org/x/net 等）も
  更新可能な最新版に上げています
- `gopkg.in/igm/sockjs-go.v2` と `gopkg.in/yaml.v2` は後継への移行に
  コード変更が必要なため据え置きです

## ビルド

バックエンド（Go）:

```sh
go build ./src/app/backend/...
go test ./src/app/backend/...
```

フロントエンド（Angular 13 のため Node 16 が必要）:

```sh
npm ci --ignore-scripts
npx ng build --configuration production
```

CI は `.github/workflows/fork-ci.yml`（バックエンドの build/test、
マニフェストの YAML 検証、フロントエンド build）。
上流由来の他の workflow は取り込んだままの状態で、動作は保証しません。

## 既知の残課題

- フロントエンドは Angular 13（EOL）。依存パッケージに既知の脆弱性が残ります。
  フレームワーク更新は挙動・見た目が変わるため、このフォークの方針では当面行いません。
- metrics-scraper イメージ（`kubernetesui/metrics-scraper:v1.0.8`）は上流のままです。
  このリポジトリには scraper のソースは含まれていません。
- ログイン案内文の翻訳は日本語のみ対応済みで、他言語は英語表示になります。
- `aio/deploy/alternative.yaml` / `head.yaml` 等の他バリアントには
  今回のマニフェスト修正を適用していません（recommended 系のみ）。
- このフォークのイメージ公開（レジストリへの push）は未整備です。

## ライセンス

上流と同じ Apache License 2.0（`LICENSE` 参照）。
