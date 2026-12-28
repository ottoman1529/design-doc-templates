# 記入例：配信経路と実行環境

> 架空のシステムの記入例です。インフラの設計なので、[WebAPIテンプレート](../../templates/webapi.md)の8章の並びを使い、3章と4章の中の節を置き換えています。
> 【仮】は、サンプルを完成させるために仮に決めた内容です。

| 項目 | 内容 |
|---|---|
| チケット | 〈番号とリンク〉 |
| 全体の設計書 | [ログインとロールによるAPI制御（全体）](overview.md) |
| 対象 | AWS環境（CloudFront、ALB、ECS、Aurora）、コンテナイメージ3つ |
| 作成者 / レビュアー | 〈氏名〉 / 〈氏名〉 |
| 状態 | 作成中 |
| 対象リリース | 初回リリース |

## 1. 背景と要件

### 1.1 要求（なぜ作るか）

- カスタマーはインターネットから、従業員は社内から、それぞれの画面を使いたい。
- 運用の担当者は、従業員用の画面とAPIをインターネットに出したくない。

### 1.2 要件（何を作るか）

| ID | この設計書で受け持つ内容 |
|---|---|
| R6 | SPAのイメージを2つに分け、接続先を環境変数で切り替える |
| R7 | APIのイメージとECSサービスを1つにし、2つの入口から使う |
| R9 | カスタマーと従業員の入口を分ける。従業員の入口には、イントラネットからだけ接続できるようにする |

### 1.3 やらないこと

| 項目 | 理由 |
|---|---|
| トークンによる入口の検査 | [ロールと入口によるAPI制御](api-authorization.md)で行う。ここでは、Hostヘッダーを正しく渡すところまでを受け持つ |
| Amplify Hostingの利用 | SPAはコンテナから配る（R6）。AmplifyはSPAに組み込むライブラリだけを使う |

### 1.4 ユースケース

1. カスタマーが `https://app.example.com/` を開くと、CloudFrontを通ってカスタマー用の画面が表示される。
2. 従業員がイントラネットから `https://staff.example.com/` を開くと、従業員用の画面が表示される。

**例外**：従業員用のURLは、インターネットからは接続できない。

## 2. 方式の検討

### 2.1 SPAのイメージの分け方

| 案 | 概要 | 判断と理由 |
|---|---|---|
| A | ソースは1つ。ビルド時に種類を指定して2つのイメージを作り、接続先は起動時の環境変数で渡す | 採用。従業員用の画面のコードが、カスタマーに配られない。開発、検証、本番で同じイメージを使える |
| B | イメージは1つ。環境変数だけで2種類として動かす | 不採用。R6に合わない。従業員用のコードもカスタマーのブラウザに届く |
| C | ソースから2つに分ける | 不採用。ログインや更新の処理を二重に直すことになる |

### 2.2 入口の分け方

| 案 | 概要 | 判断と理由 |
|---|---|---|
| A | ALBを2つに分ける。カスタマー用も内部ALBにし、CloudFrontのVPCオリジンでつなぐ | 【仮】採用。どちらのALBもインターネットに公開しない。カスタマーの入口から従業員用の画面に届かない |
| B | ALBを2つに分け、カスタマー用はインターネット向けにする | 不採用。CloudFrontを通らない接続を、独自ヘッダーやセキュリティグループで防ぐ設定が増える |
| C | 1つのALBを共用する | 不採用。ホスト名の振り分けの設定を誤ると、従業員用の画面がインターネットに出る |

## 3. インタフェース仕様

### 3.1 URLと振り分け先

| URL | 入口 | 振り分け先 |
|---|---|---|
| `https://app.example.com/` | CloudFront → カスタマー用のALB | SPA customer |
| `https://staff.example.com/` | イントラネット → 従業員用の内部ALB | SPA employee |
| 上の2つのドメインの `/api/*` | それぞれの入口 | API（同じコンテナ） |

APIのコンテナは1つのECSサービスとし、2つのALBのターゲットグループに登録する。

### 3.2 SPAの環境変数とconfig.json

SPAはブラウザで動くため、コンテナの環境変数を直接は読めない。nginxの起動時に環境変数から `/config.json` を作り、SPAがそれを読む。

SPAの環境変数（2イメージで名前は同じ、値が違う）：

| 名前 | 内容 | customerの例 | employeeの例 |
|---|---|---|---|
| COGNITO_USER_POOL_ID | ユーザープールのID | `ap-northeast-1_AAAA` | `ap-northeast-1_BBBB` |
| COGNITO_CLIENT_ID | アプリクライアントのID | `1aaa...` | `2bbb...` |
| COGNITO_DOMAIN | Cognitoのドメイン | `login.example.com` | `staff-login.example.com` |
| COGNITO_IDP_NAME | 連携先の名前 | `EntraExternalID` | `EntraID` |
| APP_BASE_URL | 自分のURL。戻り先に使う | `https://app.example.com` | `https://staff.example.com` |
| ENTRA_LOGOUT_URL | Entraのログアウト用URL。External IDのOpenID構成にある `end_session_endpoint` の値を使う | `https://〈External IDのドメイン〉/...` | 指定しない |

### 3.3 APIの環境変数

| 名前 | 内容 | 例 |
|---|---|---|
| AUTH_POOLS | 受け付けるプールの名前 | `customer,employee` |
| AUTH_POOL_CUSTOMER_ISSUER | customerプールの発行元 | `https://cognito-idp.ap-northeast-1.amazonaws.com/ap-northeast-1_AAAA` |
| AUTH_POOL_CUSTOMER_CLIENT_ID | customerのクライアントID | `1aaa...` |
| AUTH_POOL_CUSTOMER_ENTRY_HOST | customerプールの利用者を受け付ける入口のホスト名 | `app.example.com` |
| AUTH_POOL_EMPLOYEE_ISSUER | employeeプールの発行元 | `https://cognito-idp.ap-northeast-1.amazonaws.com/ap-northeast-1_BBBB` |
| AUTH_POOL_EMPLOYEE_CLIENT_ID | employeeのクライアントID | `2bbb...` |
| AUTH_POOL_EMPLOYEE_ENTRY_HOST | employeeプールの利用者を受け付ける入口のホスト名 | `staff.example.com` |
| DB_URL、DB_USER、DB_PASSWORD | DBの接続先 | Secrets Managerから渡す |
| APP_JWT_PRIVATE_KEY | アプリJWTの秘密鍵 | Secrets Managerから渡す |

- 必須の環境変数が1つでも欠けていれば、コンテナは起動を失敗させる。誤った設定のまま動き続けるのを防ぐ。ENTRA_LOGOUT_URLは、customerイメージだけ必須にする。
- `/config.json` は誰でも読める。SPAの環境変数に秘密の値を入れない。`Cache-Control: no-store` も付ける。

## 4. 内部設計

### 4.1 構成

全体の構成図は、[全体の設計書の3.1](overview.md#31-構成図)のとおり。3つのコンテナはECS Fargateで動かす。DBはAurora PostgreSQLにする。

### 4.2 コンテナイメージ

| イメージ | 中身 | 作り方 |
|---|---|---|
| sample-spa-customer | nginxとカスタマー用の画面 | `docker build --build-arg APP_TYPE=customer` |
| sample-spa-employee | nginxと従業員用の画面 | `docker build --build-arg APP_TYPE=employee` |
| sample-api | Open LibertyとAPI | `docker build`。公式イメージ（`icr.io/appcafe/open-liberty` のkernel-slim）に、`features.sh` で必要な機能だけを足す |

### 4.3 配信と接続で確認する項目

| 項目 | 設計内容 |
|---|---|
| CloudFrontのキャッシュ | `/api/*`、`/config.json`、`index.html` はキャッシュしない（CachingDisabled）。最短のキャッシュ時間が0より長いポリシーでは、`no-store` を付けてもキャッシュされるため。`/api/*` は、Authorizationヘッダーを含むすべてのヘッダーをALBに渡す（AllViewer） |
| CloudFrontとALBの接続 | 【仮】VPCオリジンを使う。東京リージョンでは、アベイラビリティーゾーン `apne1-az3` が使えないため、サブネットの配置で避ける |
| 従業員の通信経路 | 画面とAPIはイントラネットだけで届く。ただしCognitoとEntra IDのログイン画面はインターネットにあるため、社内からの接続を許可しておく |
| CORS | 許可しない。画面とAPIが同じドメインのため不要 |
| Hostヘッダーを信頼できる理由 | 2つのALBは、自分のホスト名だけをAPIとSPAに振り分け、それ以外は既定のルールで403を返す。CloudFrontからHostヘッダーを偽っても、従業員用のホスト名ではAPIに届かない。ALBの `routing.http.preserve_host_header.enabled`（既定はfalse）を `true` にし、Hostヘッダーを変えずにAPIへ渡す |
| XSS対策 | nginxでContent-Security-Policyを設定する。理由は、[ログインとログアウトの4.5](login-logout.md#45-画面とcognitoの設定で確認する項目)に書く |
| 秘密の値 | DBの接続先とアプリJWTの秘密鍵は、Secrets Managerから渡す |
| 後方互換性 | 初回のため影響なし |

トランザクション、排他制御、件数の上限は、該当なし。インフラの設定だけのため。

## 5. 変更内容

```
sample-spa/                                   # Angular
  Dockerfile                                  # 新規：APP_TYPEで2つのイメージを作り分ける
  docker/
    40-write-config.sh                        # 新規：起動時に環境変数から設定を作る
    nginx.conf.template                       # 新規：画面の配信、CSP、キャッシュの設定
  angular.json                                # 新規：customerとemployeeのビルド設定
sample-api/                                   # Jakarta EE（Open Liberty）
  Dockerfile                                  # 新規：共用のAPIイメージ
infra/                                        # AWSの構成定義
  containers.*                                # 新規：SPA 2つとAPI 1つ
  network.*                                   # 新規：CloudFront、ALB 2つと振り分け
  data.*                                      # 新規：DB、署名鍵
```

**リリース手順と戻し方**：順番と戻し方は、[全体の設計書の5章](overview.md#5-機能ごとの設計書)のとおり。問題があれば、2つのALBの振り分けを止める。

## 6. 影響範囲

| 対象 | 影響 | 対応 |
|---|---|---|
| 社内ネットワークの管理者 | イントラネットから内部ALBへの経路と、名前解決が必要になる | [全体の設計書の6章](overview.md#6-影響範囲)でまとめて依頼する |
| 運用 | 環境変数と秘密の値を、環境ごとに用意する | 3.2と3.3の一覧をもとに登録する |
| 他のAPI、バッチ | 初回のため、なし | なし |
| 既存テスト | 初回のため、なし | なし |

## 7. テスト設計

| No | 観点 | 条件 | 期待結果 | 要件 |
|---|---|---|---|---|
| 1 | イメージの分離 | customerイメージのファイルを調べる | 従業員用の画面のコードと、employeeプールの設定が入っていない | R6 |
| 2 | 環境変数の切り替え | 同じイメージを、検証環境と本番環境の値で起動する | それぞれのCognitoにつながる | R6 |
| 3 | 環境変数の不足 | COGNITO_CLIENT_IDを渡さずに起動する | 起動に失敗し、足りない名前がログに出る | R6 |
| 4 | カスタマーの入口 | インターネットから、ALBに直接接続する | 接続できない。CloudFront経由なら接続できる | R9 |
| 5 | 従業員の入口 | インターネットから、従業員用のURLを開く | 接続できない。イントラネットからなら接続できる | R9 |
| 6 | Hostヘッダーの偽装 | カスタマー用のALBに、Hostを `staff.example.com` にして送る | ALBが403を返し、APIに届かない | R9 |
| 7 | CloudFrontのキャッシュ | 2人のカスタマーが、続けて `GET /api/v1/me` を呼ぶ | それぞれ自分の情報が返る | R9 |

境界値：該当なし。数値の範囲を持つ入力がないため。

## 8. 未決事項

| No | 論点 | 担当 | 期限 | 結論 |
|---|---|---|---|---|
| 1 | CloudFrontとカスタマー用ALBのつなぎ方（2.2） | 〈氏名〉 | 〈日付〉 | 【仮】VPCオリジンと内部ALB |

## 更新履歴

| 日付 | チケット | 変更の概要 |
|---|---|---|
| 〈日付〉 | 〈番号とリンク〉 | 新規作成 |

## 参考

確認日：2026年12月28日

- [CloudFront：VPCオリジン](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html)
- [CloudFront：ALBへの直接接続の制限](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html)
- [CloudFront：管理キャッシュポリシー](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html)
- [CloudFront：管理オリジンリクエストポリシー](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-origin-request-policies.html)
- [ECS：サービスの負荷分散](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-load-balancing.html)
- [Open Liberty：コンテナイメージ](https://github.com/OpenLiberty/ci.docker)
- [ALB：ロードバランサーの属性（Hostヘッダーの保持）](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html)
- [ALB：リスナールール](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-update-rules.html)
