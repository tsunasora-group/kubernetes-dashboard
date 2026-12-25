# Kubernetes Dashboard

> **非公式フォーク / Unofficial fork**
>
> このリポジトリは、つなそらグループ（Tsunasora Group、旧・ここなつグループ /
> formerly Kokonatsu Group）が保守する、Kubernetes Dashboard **v2.7.0** の
> バグ修正・互換性パッチ版です。上流
> [kubernetes-retired/dashboard](https://github.com/kubernetes-retired/dashboard)
> のフォークであり、Kubernetes プロジェクトや CNCF とは無関係で、
> 後援・推奨を受けたものではありません。
> Kubernetes は Linux Foundation の商標です。
>
> 新しい分割コンポーネント版（v3 / v7 系）には追随せず、単一コンテナ +
> metrics-scraper と、YAML 1ファイルで入るインストールを維持します。
> 詳細は [FORK.md](FORK.md) を参照してください。
>
> This is an unofficial, community-maintained fork of Kubernetes Dashboard
> v2.7.0 with bug-fix and compatibility patches. It is not affiliated with or
> endorsed by the Kubernetes project or the CNCF. Kubernetes is a trademark
> of the Linux Foundation.

## インストール / Install

```sh
kubectl apply -f https://raw.githubusercontent.com/tsunasora-group/kubernetes-dashboard/main/aio/deploy/recommended.yaml
```

イメージは `ghcr.io/tsunasora-group/kubernetes-dashboard/dashboard`
（linux/amd64 + linux/arm64）です。アクセスは port-forward
（`kubectl -n kubernetes-dashboard port-forward svc/kubernetes-dashboard 8443:443`
→ `https://localhost:8443`）か、各自の Ingress 等で公開してください。
ログインはトークン（`kubectl create token` で発行）または kubeconfig
ファイルです。ダッシュボードをインターネットに直接公開しないでください。

## 既知の制限 / Known limitations

- フロントエンドは Angular 13（EOL）で、依存パッケージに既知の脆弱性が
  残ります。
- metrics-scraper イメージは上流の `kubernetesui/metrics-scraper:v1.0.8`
  のままです。
- サポートはベストエフォートです。新規構築には公式推奨の
  [Headlamp](https://headlamp.dev/) も検討してください。

以下は上流 v2.7.0 の README です。The original upstream README follows.

[![Continuous Integration](https://github.com/kubernetes/dashboard/workflows/Continuous%20Integration/badge.svg)](https://github.com/kubernetes/dashboard/actions?query=workflow%3A%22Continuous+Integration%22)
[![Continuous Deployment](https://github.com/kubernetes/dashboard/workflows/Continuous%20Deployment/badge.svg)](https://github.com/kubernetes/dashboard/actions?query=workflow%3A%22Continuous+Deployment%22)
[![Go Report Card](https://goreportcard.com/badge/github.com/kubernetes/dashboard)](https://goreportcard.com/report/github.com/kubernetes/dashboard)
[![Coverage Status](https://codecov.io/github/kubernetes/dashboard/coverage.svg?branch=master)](https://codecov.io/github/kubernetes/dashboard?branch=master)
[![GitHub release](https://img.shields.io/github/release/kubernetes/dashboard.svg)](https://github.com/kubernetes/dashboard/releases/latest)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://github.com/kubernetes/dashboard/blob/master/LICENSE)

## ! IMPORTANT !
We are introducing a soft code-freeze due to an ongoing major architecture changes. This means that only important or non-breaking changes can be merged to master such as:
- Documentation updates
- Security fixes
- Critical bug fixes
- Compatibility changes required to support new Kubernetes versions

Tracking issues/pull requests:
- https://github.com/kubernetes/dashboard/pull/7047

## Introduction

Kubernetes Dashboard is a general purpose, web-based UI for Kubernetes clusters. It allows users to manage applications running in the cluster and troubleshoot them, as well as manage the cluster itself.

![Dashboard UI workloads page](docs/images/dashboard-ui.png)

## Getting Started

**IMPORTANT:** Read the [Access Control](docs/user/access-control/README.md) guide before performing any further steps. The default Dashboard deployment contains a minimal set of RBAC privileges needed to run.

### Install

To deploy Dashboard, execute following command:

```shell
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.6.1/aio/deploy/recommended.yaml
```

Alternatively, you can install Dashboard using Helm as described at [`https://artifacthub.io/packages/helm/k8s-dashboard/kubernetes-dashboard`](https://artifacthub.io/packages/helm/k8s-dashboard/kubernetes-dashboard).

### Access

To access Dashboard from your local workstation you must create a secure channel to your Kubernetes cluster. Run the following command:

```shell
kubectl proxy
```
Now access Dashboard at:

[`http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/`](
http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/).

## Create An Authentication Token (RBAC)
To find out how to create sample user and log in follow [Creating sample user](docs/user/access-control/creating-sample-user.md) guide.

**NOTE:**
* Kubeconfig Authentication method does not support external identity providers or certificate-based authentication.
* [Metrics-Server](https://github.com/kubernetes-sigs/metrics-server) has to be running in the cluster for the metrics and graphs to be available. Read more about it in [Integrations](docs/user/integrations.md) guide.

## Documentation

Dashboard documentation can be found on [docs](docs/README.md) directory which contains:

* [Common](docs/common/README.md): Entry-level overview.
* [User Guide](docs/user/README.md): [Installation](docs/user/installation.md), [Accessing Dashboard](docs/user/accessing-dashboard/README.md) and more for users.
* [Developer Guide](docs/developer/README.md): [Getting Started](docs/developer/getting-started.md), [Dependency Management](docs/developer/dependency-management.md) and more for anyone interested in contributing.

## Community, discussion, contribution, and support

Learn how to engage with the Kubernetes community on the [community page](http://kubernetes.io/community/).

You can reach the maintainers of this project at:

* [**#sig-ui on Kubernetes Slack**](https://kubernetes.slack.com)
* [**kubernetes-sig-ui mailing list** ](https://groups.google.com/forum/#!forum/kubernetes-sig-ui)
* [**Issue tracker**](https://github.com/kubernetes/dashboard/issues)
* [**SIG info**](https://github.com/kubernetes/community/tree/master/sig-ui)
* [**Roles**](ROLES.md)

### Contribution

Learn how to start contribution on the [Contributing Guideline](CONTRIBUTING.md).

### Code of conduct

Participation in the Kubernetes community is governed by the [Kubernetes Code of Conduct](code-of-conduct.md).

## License

[Apache License 2.0](https://github.com/kubernetes/dashboard/blob/master/LICENSE)

----
_Copyright 2019 [The Kubernetes Dashboard Authors](https://github.com/kubernetes/dashboard/graphs/contributors)_
