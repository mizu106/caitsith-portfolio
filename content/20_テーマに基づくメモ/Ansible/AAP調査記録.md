---
publish: true
aliases:
  - AAP調査記録
  - Ansible製品選定確認記録
  - Ansible Automation Platform構成
title: Ansible Automation Platform 調査記録
created: 2026-12-03
modified: 2026-12-04
published: 2026-12-03T15:52:42.054Z
tags:
  - ansible
  - ansible-automation-platform
  - oracle-linux
  - infrastructure
  - design-review
  - automation
  - rhel
  - execution-environment
updated: 2026-12-04
draft: false
comments: false
summary: Red Hat Ansible Automation Platformの構成、認証、実行経路、対応OS、インストール方式、サブスクリプション、およびOracle Linux Automation製品との違いを整理する。調査の発端となったソフトウェア一覧のAAP記載は、最終的にサンプル転記による誤記と判明した。
---

# Ansible Automation Platform 調査記録

## 1分で読める要約

Red Hat Ansible Automation Platform（AAP）は、`ansible-core`によるPlaybook実行を、Web UI、RBAC、Credential、Inventory、Git連携、実行履歴、Execution Environment、Automation Hubなどで包んだ企業向け自動化基盤である。

運用担当者はPlatform Gatewayを通じてAAPへアクセスし、Automation Controllerに登録されたJob Templateを起動する。実際のPlaybookはExecution Node上のExecution Environmentで実行され、管理対象LinuxへSSH接続するか、OCIやAzureなどのAPIを呼び出す。

AAPの主要な構成要素は次のとおり。

- Platform Gateway：認証・認可と共通の入口
- Automation Controller：Inventory、Credential、Project、Job Template、実行履歴の管理
- Execution Node：自動化ジョブの実行
- Execution Environment：`ansible-core`、Python、Collection、依存ライブラリを含む実行用コンテナー
- Private Automation Hub：CollectionやExecution Environmentの管理・配布
- Automation Mesh：ControllerとExecution Nodeを結ぶ分散実行経路
- Event-Driven Ansible：イベントを契機とした自動実行

コンテナー方式のAAPをVMまたはベアメタルへ導入する場合、AAPサービス用コンテナーを動かすホストOSとしてRHELが必要になる。これはExecution Environment内部のベースOSとは別の要件である。また、本番利用にはRHELサブスクリプションとは別にAAPサブスクリプションが必要となる。

Oracle Linux Automation EngineはPlaybook実行エンジンのレイヤーであり、AAP全体とは直接対応しない。Oracle Linux Automation Managerなどを含めるとAAPに近い構成になるが、提供元、製品構成、契約、サポートは別である。

> [!note] 今回の案件での結論

> 調査の発端となったソフトウェア一覧は、設計完了物ではなくサンプルから転記された資料だった。AAPの記載も実際の採用製品ではなく、確認後に削除された。ただし、本ノートでは調査過程で確認したAAPの技術情報を再利用可能な形で残す。

---

## 調査の発端

ソフトウェア一覧にAAPが記載されていたため、まずAAPを実際に採用する前提で、運用イメージを確認した。

確認した主な論点は次のとおり。

- どこで、何に認証するのか
- Git、Inventory、Credential、Playbookなどの構成情報がどこからどこへ移動するのか
- ジョブがどこで実行され、管理対象へどう接続するのか
- SSHしか使用できない環境でも運用できるのか
- GUIが必要なのか
- Oracle Linux上でAAPを稼働させられるのか
- AAPをどのようにインストールするのか
- RHELとAAPのサブスクリプションはどう違うのか

---

## AAPの運用イメージとして確認した内容

AAPは単純な「GUI付きAnsible」ではなく、Ansibleの実行を組織的に管理するプラットフォームである。

```mermaid
flowchart LR
    User[運用担当者] -->|HTTPSで認証| Controller[Automation Controller]
    Git[Gitリポジトリ] -->|Project同期| Controller
    Controller -->|ジョブを割り当て| Exec[Execution Node]
    Registry[Automation Hub / Registry] -->|Execution Environment取得| Exec
    Exec -->|SSH認証| Linux[管理対象Linux]
    Exec -->|API認証| Cloud[OCI / Azureなど]
    Exec -->|実行結果| Controller
```

### AAPの主要コンポーネント

Ansible Automation Platform（AAP）は、一つのAnsible実行プログラムではなく、複数の管理・実行コンポーネントから構成される自動化基盤である。

| コンポーネント                         | 主な役割                            | 実行・保存するもの                                               |
| ------------------------------- | ------------------------------- | ------------------------------------------------------- |
| Platform Gateway                | AAP全体の共通入口                      | ユーザー認証、認可、共通UI、APIルーティング                                |
| Automation Controller           | 自動化ジョブの管理・制御                    | Inventory、Credential、Project、Job Template、Workflow、実行履歴 |
| Execution Node                  | 自動化ジョブの実行                       | Execution Environmentコンテナーを起動し、Playbookを実行              |
| Execution Environment           | Playbook実行環境                    | `ansible-core`、Python、Collection、Pythonライブラリ、OS依存パッケージ  |
| Private Automation Hub          | 自動化コンテンツの社内配布                   | Collection、Execution Environmentイメージ、承認済みコンテンツ          |
| Event-Driven Ansible Controller | イベントを契機とした自動実行                  | Rulebook、Event Source、条件判定、Automation Controllerのジョブ起動  |
| Automation Mesh                 | ControllerとExecution Node間の通信経路 | ジョブの配送、実行結果の返却、分散実行経路                                   |
| PostgreSQL                      | AAPの永続データ保存                     | 設定情報、Inventory、Credentialのメタデータ、ジョブ履歴など                 |
| Redis                           | 一時データとサービス間連携                   | キャッシュ、キュー、セッション、一時的な処理情報                                |

#### Platform Gateway

Platform Gatewayは、AAPの各サービスに対する共通の入口である。

運用担当者は、通常、ブラウザーまたはAPIクライアントからPlatform GatewayへHTTPS接続する。Gatewayはユーザー認証と認可を行い、Automation Controller、Private Automation Hub、Event-Driven Ansibleなどの機能へ接続する。

```text
運用担当者
    ↓ HTTPS
Platform Gateway
    ├─ Automation Controller
    ├─ Private Automation Hub
    └─ Event-Driven Ansible
```

Platform GatewayはPlaybookを直接実行するコンポーネントではない。

#### Automation Controller

Automation Controllerは、「誰が、何を、どの対象へ、どの認証情報を使って実行するか」を管理する中核コンポーネントである。

主に次の情報を管理する。

- Organization
- User、Team、Role
- Inventory、Host、Group
- Credential
- Project
- Job Template
- Workflow Job Template
- Schedule
- Survey
- Jobの実行履歴
- 通知設定
  Automation Controllerが直接すべてのPlaybook処理を行うのではなく、ジョブの実行をExecution Nodeへ割り当てる。

#### Execution Node

Execution Nodeは、Automation Controllerから割り当てられたジョブを実際に実行するノードである。
Execution Nodeは、指定されたExecution Environmentをコンテナーとして起動し、その中でPlaybookを実行する。

```text
Automation Controller
    ↓ ジョブ割り当て
Execution Node
    ↓ Execution Environmentを起動
ansible-playbook
    ├─ SSH → Linuxサーバー
    ├─ WinRM → Windowsサーバー
    └─ HTTPS API → OCI、Azure、AWSなど
```

管理対象へSSH接続するのは、原則としてジョブを担当するExecution Nodeである。そのため、対象サーバーへのネットワーク到達性はControllerだけでなくExecution Nodeを基準に設計する必要がある。

#### Execution Environment

Execution Environment（EE）は、Ansibleジョブを再現可能な環境で実行するためのコンテナーイメージである。

一般に次の要素を含む。

- `ansible-core`
- Python
- Ansible Content Collection
- Collectionが必要とするPythonライブラリ
- OSパッケージ
- CA証明書などの実行時依存物
  例として、OCIを操作するExecution Environmentには、次のような要素を含める。

```text
ansible-core
oracle.oci Collection
OCI Python SDK
必要なPythonライブラリ
必要なCA証明書
```

Execution EnvironmentはAAPそのものを動かすコンテナーではない。Automation ControllerなどのAAPサービス用コンテナーと、Playbookを実行するExecution Environmentは別レイヤーである。

#### Private Automation Hub

Private Automation Hubは、組織内で使用を承認したAnsibleコンテンツを管理・配布する。

主な管理対象は次のとおり。

- Ansible Content Collection
- Red Hat認定Collection
- 組織独自のCollection
- Execution Environmentイメージ
- コンテンツのバージョン
- 配布対象とアクセス権
  開発者やExecution Nodeがインターネット上から任意のCollectionを直接取得するのではなく、セキュリティ審査や動作確認を通過した版をPrivate Automation Hubから配布する運用を構成できる。

#### Event-Driven Ansible Controller

Event-Driven Ansible Controllerは、監視イベントや外部システムからの通知を受けて、自動化処理を開始するコンポーネントである。

例えば、次のようなイベントを契機にできる。

- 監視システムからのアラート
- Webhook
- Kafkaメッセージ
- クラウドイベント
- ファイルやURLの状態変化

Rulebookがイベントを受信して条件を評価し、条件に一致した場合にAutomation ControllerのJob Templateなどを起動する。

```text
監視イベント
    ↓
Event Source
    ↓
Rulebookによる条件判定
    ↓
Automation Controller
    ↓
Job Template実行
```

#### Automation Mesh

Automation Meshは、Automation ControllerとExecution Nodeを接続する分散実行ネットワークである。

次のような環境で使用する。

- 管理対象が複数のネットワークに分かれている
- データセンターとクラウドの両方に管理対象がある
- Controllerから対象へ直接SSH接続できない
- 拠点ごとにExecution Nodeを配置したい
- 実行処理を複数ノードへ分散したい

Automation Meshにより、Controllerをインターネットや管理対象ネットワークへ直接公開せず、到達可能なExecution Nodeへジョブを配送できる。

#### PostgreSQL

PostgreSQLは、AAPの設定情報や実行履歴を永続化するデータベースである。

代表的な保存内容は次のとおり。

- ユーザーや組織の情報
- InventoryやHostの情報
- ProjectやJob Templateの定義
- Credentialに関する情報
- Jobの状態と実行履歴
- WorkflowやScheduleの定義

PlaybookやRoleの正本は通常Gitに置くため、PostgreSQLだけをバックアップしても自動化コンテンツ全体を復元できるわけではない。Git、Credential、Execution Environment、AAP設定、データベースを含めたバックアップ設計が必要になる。

#### Redis

Redisは、AAP内部のキャッシュ、キュー、セッション、一時的なサービス間連携に使用される。

PostgreSQLが永続データを保存するのに対し、Redisは主に高速な一時処理を担当する。通常、運用担当者がRedisへ直接データを登録して使用するものではない。

### コンポーネント間の関係

```mermaid
flowchart LR
    User[運用担当者] -->|HTTPS| Gateway[Platform Gateway]
    Gateway --> Controller[Automation Controller]
    Gateway --> Hub[Private Automation Hub]
    Gateway --> EDA[Event-Driven Ansible Controller]
    Git[Gitリポジトリ] -->|Project同期| Controller
    EDA -->|条件成立時にジョブ起動| Controller
    Controller -->|ジョブを配送| Mesh[Automation Mesh]
    Mesh --> Exec[Execution Node]
    Hub -->|EEイメージ・Collection| Exec
    Exec -->|EEコンテナーを起動| EE[Execution Environment]
    EE -->|SSH| Linux[管理対象Linux]
    EE -->|API| Cloud[OCI・Azure・AWSなど]
    Controller --> DB[(PostgreSQL)]
    Controller --> Redis[(Redis)]
```

### 最小構成と拡張構成

すべてのコンポーネントを別々のサーバーへ配置する必要があるわけではない。検証環境や小規模構成では、複数サービスを同一RHELホスト上のコンテナーとして稼働させることができる。

```text
小規模・検証構成
RHELホスト
├─ Platform Gateway
├─ Automation Controller
├─ Execution Node
├─ PostgreSQL
└─ Redis
```

規模、可用性、ネットワーク分離、管理対象数が増える場合は、役割を分離する。

```text
拡張構成
├─ Platform Gatewayノード
├─ Automation Controllerノード
├─ Execution Node 1
├─ Execution Node 2
├─ Private Automation Hubノード
├─ Event-Driven Ansibleノード
└─ 外部PostgreSQL
```

実際に必要なコンポーネントとノード数は、AAPのバージョン、導入方式、管理対象数、同時実行数、可用性要件によって決定する。

### 認証の分離

AAPでは、認証先ごとにCredentialを分離して扱う。

| 認証主体           | 認証先         | 主な用途                     |
| -------------- | ----------- | ------------------------ |
| 運用担当者          | AAP         | GUI・APIの操作、RBAC          |
| AAPまたは実行ノード    | Git         | PlaybookやRoleの取得         |
| Execution Node | 管理対象Linux   | SSH接続                    |
| Execution Node | sudo/become | 管理者権限への昇格                |
| Execution Node | OCIなど       | クラウドAPI操作                |
| Execution Node | コンテナーレジストリ  | Execution Environmentの取得 |

### 構成情報の流れ

| 情報 | 正本・管理場所 | 実行時の流れ |
|---|---|---|
| Playbook、Role、Template | Git | Project同期後、Execution Nodeで利用 |
| 管理対象ホスト | AAP Inventory | 実行対象の決定に利用 |
| SSH鍵、API鍵 | AAP Credentialまたは外部Vault | ジョブ実行時だけ安全に注入 |
| ansible-core、Python、Collection | Execution Environmentイメージ | レジストリからExecution Nodeへ取得 |

---

## AAPとAnsible Coreの違い

| 観点 | Ansible Core | Ansible Automation Platform |
|---|---|---|
| 実行 | `ansible-playbook` | Job Template、API、スケジュール |
| Playbook | ローカルファイルでも可 | Git Projectとして管理する構成が基本 |
| Inventory | ファイル中心 | AAP上のInventoryまたは外部ソース |
| 秘密鍵 | `~/.ssh` など | Credentialとして集中管理 |
| 実行環境 | OS、venv、ローカル依存 | Execution Environmentコンテナー |
| 権限 | OS権限中心 | Organization、Team、RBAC |
| 履歴 | ターミナルや個別ログ | ジョブ履歴と監査ログを集中管理 |
| サポート | OSS | Red Hatの製品サポート |

AAPを採用する場合は、Playbook実行機能だけでなく、認証情報、実行環境、権限、監査、ライフサイクルまで製品として設計する必要がある。

---

## AAPの対応OSを確認した経緯

AAPのライフサイクル表にある「コンテナー化されたOS」という表記について、Execution Environment内部のベースOSを意味する可能性を検討した。

詳細な公式要件を確認すると、これはEE内部のOSではなく、**コンテナー方式のAAPを稼働させるホストOS**を指すことが分かった。

AAP 2.7のコンテナー方式では、公式要件として次が示されている。

- AAP用ホスト：RHEL 9.6以降、またはRHEL 10
- 有効なAAPサブスクリプション
- BaseOSおよびAppStream利用のための有効なRHELサブスクリプション
- Podman
- 最小構成の目安：4 CPU、16 GB RAM、60 GBのローカルディスク

一方、Execution EnvironmentのベースOSは別の表で管理され、`ee-minimal-rhel9` などとして定義される。

```mermaid
flowchart TD
    Host[RHELホストOS] --> Podman
    Podman --> Service[AAPサービス用コンテナー]
    Service --> EE[Execution Environment]
    EE --> Target[管理対象OS]
```

このため、次の4つは別レイヤーとして扱う必要がある。

| レイヤー | 意味 |
|---|---|
| AAPホストOS | AAPサービス用コンテナーを稼働させるOS |
| AAPサービス用コンテナー | Gateway、Controller、Hub、DBなど |
| EEベースOS | Playbookの実行環境となるコンテナー内部のOS |
| 管理対象OS | SSHやAPIで構成変更される対象 |

---

## AAPのインストールとサブスクリプション

AAPは `dnf install ansible` のような単一RPM導入ではなく、専用インストーラーとInventoryを用いて複数コンポーネントを展開する製品である。

主な導入方式として、次を確認した。

| 方式 | 概要 |
|---|---|
| RPM方式 | 専用インストーラーがRHELホストへ各コンポーネントを展開 |
| コンテナー方式 | RHEL上のPodmanでAAPサービスを稼働 |
| OpenShift Operator方式 | OpenShift Container Platform上へOperatorで展開 |

また、RHELとAAPの契約は別レイヤーである。

| 契約 | 対象 |
|---|---|
| RHELサブスクリプション | AAPを載せるOS、BaseOS、AppStream、OSサポート |
| AAPサブスクリプション | Controller、Execution Environment、Automation Hub、認定コンテンツ、AAPサポート |

AAPの60日トライアルでは、検証に必要なRHELおよびSatelliteのサブスクリプションが未導入の場合、それらも含まれる。ただし、トライアルは本番利用向けではない。

---

## Oracle Linux Automation Engineとの比較

途中で、ソフトウェア一覧のAAP記載がOracle Linux Automation Engineとの取り違えではないかを検討した。

### 製品レイヤー

| レイヤー | Oracle側 | Red Hat側 |
|---|---|---|
| Playbook実行エンジン | Oracle Linux Automation Engine | ansible-coreを含むExecution Environment |
| Web管理 | Oracle Linux Automation Manager | Automation Controller / Platform Gateway |
| 製品群 | OLAM＋OLAEなど | Ansible Automation Platform |
| サポート元 | Oracle | Red Hat |

Oracle Linux Automation Engine単体は、Playbookを実行するエンジンのレイヤーであり、AAP全体とは比較対象の粒度が異なる。

ただし、Oracle Linux Automation Managerまで含めると、Web UI、RBAC、Inventory、Credential、Project、Job Template、Execution Node、Execution Environment、Private Automation Hubなど、AAPに近い構成を持つ。

したがって、両者は無関係ではなく、同じAnsible／AWX系OSSを源流にする別ベンダー製品である。ただし、製品名、契約、サポート、ライフサイクルは別であり、AAPの記載をOLAEの別名として扱うことはできない。

---

## 調査結果

### AAPについて確認できたこと

- AAPは`ansible-core`単体ではなく、認証、権限、実行環境、コンテンツ配布、監査を含む企業向け自動化基盤である。
- PlaybookはExecution Node上のExecution Environmentで実行される。
- 管理対象LinuxがSSHのみの環境でも利用でき、対象側にAAP専用エージェントやGUIは不要である。
- AAPサービス用コンテナーのホストOSと、Execution Environment内部のベースOSは別レイヤーである。
- コンテナー方式のAAPホストには、公式要件に適合するRHELが必要である。
- 本番利用では、基盤OS用のRHELサブスクリプションとは別にAAPサブスクリプションが必要となる。
- Oracle Linux Automation Engine単体はAAPより下位の実行エンジン層にあり、直接の代替製品ではない。

### 今回の案件で判明したこと

- AAPは今回の環境では採用されない。
- ソフトウェア一覧のAAP記載は、サンプル転記による誤記だった。
- 元の一覧は設計完了項目ではなく、製品の採用を確定する資料ではなかった。
- したがって、AAP用RHEL基盤、AAPサブスクリプション、Controller、Execution Nodeなどを案件設計へ追加する必要はない。

---

## 参考資料リンク集

> [!note]
> 以下は会話中に確認した公式資料。製品仕様やサポート条件は更新されるため、実際の設計時には対象バージョンの最新版を確認する。

### Red Hat Ansible Automation Platform

- [AAP 2.7 コンテナー方式のシステム要件](https://docs.redhat.com/ja/documentation/red_hat_ansible_automation_platform/2.7/install-ref_cont_aap_system_requirements)
  - RHELホスト、サブスクリプション、CPU、メモリー、ディスク、PostgreSQLなどの要件。
- [Red Hat Ansible Automation Platformのライフサイクル](https://access.redhat.com/ja/support/policy/updates/ansible-automation-platform)
  - AAPバージョン別のサポート期間、インストール要件、EE、管理対象OS、Collectionのサポート範囲。
- [AAP 2.6 Subscription Types](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/plan-ref_controller_subscription_types)
  - AAPサブスクリプションの種類。
- [AAP 2.7 サブスクリプションの設定](https://docs.redhat.com/ja/documentation/red_hat_ansible_automation_platform/2.7/configure-proc_controller_configure_subscriptions)
  - AAPへサブスクリプションを設定する手順。
- [AAP 2.6 管理対象ホストのサブスクリプション準拠](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.6/install-con_controller_keep_subscription_in_compliance)
  - Automated hosts、Imported hosts、Remaining hostsなどの考え方。
- [AAP 2.5 マニフェストファイルによるライセンス認証](https://docs.redhat.com/ja/documentation/red_hat_ansible_automation_platform/2.5/html/configuring_automation_execution/proc-aap-activate-with-manifest)
  - サブスクリプションマニフェストの適用と準拠状態の確認。
- [AAPダウンロードページ](https://developers.redhat.com/products/ansible/download)
  - AAPのセットアップファイルとBundle。
- [AAP 60日製品トライアル](https://www.redhat.com/ja/technologies/management/ansible/trial)
  - セルフサポート型トライアルとRHELを含む試用条件。
- [開発者サンドボックス上のAAP](https://www.redhat.com/ja/technologies/management/ansible/dev-sandbox/trial)
  - Red Hat管理のOpenShift環境でAAPを試す方法。

### Oracle Linux Automation Manager / Engine

- [Oracle Linux Automation ManagerおよびOracle Linux Automation Engineについて](https://docs.oracle.com/cd/F61250_01/1.0/get-started/awx-AboutOracleLinuxAutomationManagerandOracleLinuxAutomationEngine.html)
  - OLAM、OLAE、Ansible、AWXの関係と基本機能。
- [Write a Playbook with Oracle Linux Automation Engine](https://docs.oracle.com/en/learn/olae-playbook/)
  - OLAEの導入、Inventory、アドホックコマンド、Playbook実行のチュートリアル。
- [Manage Oracle Linux Automation Manager Using the AWX Collection](https://docs.oracle.com/en/learn/olam-awx-collection/)
  - AWX CollectionによるOLAM管理。
- [Oracle Linux Automation Manager / Engine Datasheet](https://www.oracle.com/bz/a/ocom/docs/oracle-linux-automation-manager-ds.pdf)
  - Control Node、Execution Node、Execution Environment、Service Mesh、Private Automation Hubなどの製品構成。

---

## 関連ノート候補

- [[Ansible CoreとAnsible Automation Platformの違い]]
- [[Oracle Linux Automation ManagerとAAPの比較]]
- [[ソフトウェア一覧のステータス管理]]
- [[設計資料の確定度チェックリスト]]
