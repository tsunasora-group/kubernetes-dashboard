# このフォークについて

Kubernetes Dashboard **v2.7.0**（上流 `kubernetes-retired/dashboard`、アーカイブ済み）の
非公式フォークです。つなそらグループ（Tsunasora Group、旧・ここなつグループ）が、
バグ修正と互換性パッチを当てて保守しています。Kubernetes プロジェクトや CNCF とは
無関係で、後援・推奨を受けたものではありません。Kubernetes は Linux Foundation の商標です。

保守ブランチは `main`（v2.7.0 タグ起点）です。`master` は上流の最終形のまま残しています。

## 方針

- **v2.7.0 の形を維持します。** 新しい Dashboard（v3 / v7 系）は api / web / auth への
  コンポーネント分割や Helm 前提のインストールなど、導入・運用が複雑になりました。
  このフォークはそれに追随せず、**単一コンテナ + metrics-scraper** の構成と、
  **`kubectl apply -f https://raw.githubusercontent.com/tsunasora-group/kubernetes-dashboard/main/aio/deploy/recommended.yaml` の1ファイルで入る**手軽さを守ります。
- パッチは最小限・対象を絞ったものにします。挙動や UI、インストール手順が変わる
  大規模な近代化はしません。ライブラリ / Go の更新も、挙動とインストール形態が
  変わらない範囲でのみ行います。
- マニフェストの変更で、追加の Secret や Ingress などの前提条件を増やしません。

## インストール

```sh
kubectl apply -f https://raw.githubusercontent.com/tsunasora-group/kubernetes-dashboard/main/aio/deploy/recommended.yaml
```

> イメージはこのフォークでビルドした
> `ghcr.io/tsunasora-group/kubernetes-dashboard/dashboard:v2.7.0-patch.3`
> （linux/amd64 + linux/arm64）を参照しています。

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

## 修正済み（第2弾 / v2.7.0-patch.2）

- ワークロード円グラフが日本語など英語以外のロケールで真っ黒になる問題を修正。
  ラベルは `$localize` で翻訳される（例: 稼働中 / 待機中 / 失敗）のに、色判定が
  英語の `Running` 等しか見ていませんでした。判定側も `$localize` 化しています
  （上流修正 kubernetes-retired/dashboard#9067 のバックポート）。
  あわせて、色が未定義だった「休止中」（Suspended、CronJob 等）に灰色
  （`#9e9e9e`）を割り当てました。
- スケール操作の URL 末尾スラッシュ不整合を修正（上流 #7584 / #7627）。
  フロントエンドの GET / PUT とバックエンドの PUT ルートで末尾スラッシュの
  有無が食い違っていました。
- probe の HTTP ヘッダ表示が `[object Object]` になる問題を修正し、JSON 表示に
  しました（上流 #7549 の一部）。
- Secret 編集で latin1 範囲外（日本語など）の文字列を保存できない問題を修正。
  `btoa` の前に UTF-8 エンコードします（上流 #7477 相当。依存追加はせず
  `TextEncoder` で実装）。

## 修正済み（第3弾 / v2.7.0-patch.3）

- CronJob の Jobs 取得が削除済み `batch/v1beta1` API のままだった問題を修正し、
  `batch/v1` を使うようにしました（上流 #7465）。Kubernetes 1.25 以降では
  CronJob 詳細の Jobs 一覧が必ずエラーになっていました。あわせて
  ResourceVerber のクライアント登録も `batch/v1` に差し替えています。
- Ingress のルールに `http` が無い場合（defaultBackend のみ等）に
  nil 参照で panic しうる問題を修正（上流 #7481）。
- スケール数のパースを `strconv.ParseInt(count, 10, 32)` に変更し、
  範囲外の入力が黙って切り捨てられないようにしました（上流 #7756）。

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
イメージのビルド・公開は `.github/workflows/build-image.yml`
（フロントエンド Node 16 → arch 別バックエンド → GHCR へ multi-arch push。
タグは `v2.7.0-patch.3` / `sha-<short>` / `latest`）。
上流由来の他の workflow は取り込んだままの状態で、動作は保証しません。

## 既知の残課題

- フロントエンドは Angular 13（EOL）。依存パッケージに既知の脆弱性が残ります。
  フレームワーク更新は挙動・見た目が変わるため、このフォークの方針では当面行いません。
- metrics-scraper イメージ（`kubernetesui/metrics-scraper:v1.0.8`）は上流のままです。
  このリポジトリには scraper のソースは含まれていません。
- ログイン案内文の翻訳は日本語のみ対応済みで、他言語は英語表示になります。
- `aio/deploy/alternative.yaml` / `head.yaml` 等の他バリアントには
  今回のマニフェスト修正を適用していません（recommended 系のみ）。

## ライセンス

上流と同じ Apache License 2.0（`LICENSE` 参照）。
