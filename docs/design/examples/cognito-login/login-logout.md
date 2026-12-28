# 記入例：ログインとログアウト

> 架空のシステムの記入例です。画面とCognitoの設計なので、[WebAPIテンプレート](../../templates/webapi.md)の8章の並びを使い、3章と4章の中の節を置き換えています。
> 【仮】は、サンプルを完成させるために仮に決めた内容です。

| 項目 | 内容 |
|---|---|
| チケット | 〈番号とリンク〉 |
| 全体の設計書 | [ログインとロールによるAPI制御（全体）](overview.md) |
| 対象 | sample-spa（Angular）、Cognito、Entraとの連携 |
| 作成者 / レビュアー | 〈氏名〉 / 〈氏名〉 |
| 状態 | 作成中 |
| 対象リリース | 初回リリース |

## 1. 背景と要件

### 1.1 要求（なぜ作るか）

- カスタマーと従業員は、それぞれが普段使っているアカウントでログインしたい。背景は[全体の設計書の1.1](overview.md#11-要求なぜ作るか)のとおり。

### 1.2 要件（何を作るか）

| ID | この設計書で受け持つ内容 |
|---|---|
| R1 | SPAのログイン画面と、Cognitoへの移動、ログイン後の戻り先を作る |
| R2 | ユーザープールを2つ作り、Entra External IDとEntra IDのそれぞれと連携する |
| R4 | SPAがトークンを定期的に更新し、ログインから1日で再ログインにする |
| R8 | カスタマーはEntraまで、従業員はCognitoまでログアウトさせる |

### 1.3 やらないこと

| 項目 | 理由 |
|---|---|
| カスタマーの会員登録、パスワードの再設定の画面 | 会員登録は全体の対象外。パスワードはEntraが管理する |
| APIの利用制限 | [ロールと入口によるAPI制御](api-authorization.md)で行う。画面の出し分けは見た目のため |

### 1.4 ユースケース

ログインの流れは、[全体の設計書の1.4](overview.md#14-ユースケース)のとおり。ログアウトの流れは次のとおり。

1. 利用者がログアウトボタンを押す。
2. システムが、カスタマーはCognitoとEntra External ID、従業員はCognitoからログアウトさせる。
3. SPAがログイン画面を表示する。

## 2. 方式の検討

ログアウトの範囲は、[全体の設計書の2.3](overview.md#23-ログアウトの範囲)で決めている。

### 2.1 Cognitoのログイン画面の出し方

| 案 | 概要 | 判断と理由 |
|---|---|---|
| A | IDプロバイダーを指定してCognitoを呼び、そのままEntraへ移す | 【仮】採用。連携先がプールごとに1つなので、選ぶだけの画面を省ける |
| B | Hosted UIを表示し、連携先のボタンを押してもらう | 不採用。押す回数が1回増える。連携先が2つ以上になれば、こちらに変える |

どちらの案でも、入口はCognitoのドメインで、SPAはパスワードを扱わない。

### 2.2 チェーンログアウトの順番

カスタマーを、CognitoとEntraの両方からログアウトさせる順番を決める。

| 案 | 概要 | 判断と理由 |
|---|---|---|
| A | Cognitoからログアウトし、SPAの中継用URL（`/auth/logout`）に戻ってから、Entraのログアウトへ移す | 【仮】採用。それぞれに登録する戻り先が、固定のURLだけで済む |
| B | Cognitoの戻り先（`logout_uri`）に、Entraのログアウト用URLを直接指定する | 不採用。戻り先はCognitoに登録したURLに限られる。Entraに渡すパラメーター付きのURLの扱いが、公式文書に書かれていない |

## 3. インタフェース仕様

### 3.1 画面のURL

| パス | 内容 | 未ログインで開けるか |
|---|---|---|
| `/` | ログイン画面。ログアウト後の戻り先 | 開ける |
| `/auth/callback` | Cognitoからのログイン後の戻り先 | 開ける |
| `/auth/logout` | Cognitoからのログアウト後の戻り先（customerだけ） | 開ける |

### 3.2 CognitoとEntraに登録する戻り先

- `/auth/logout` は、開いたらすぐにEntraのログアウトへ移すだけの画面にする。未ログインでも開けるようにする。
- 戻り先は事前に登録する。Cognitoには「許可するサインアウトURL」として `https://app.example.com/auth/logout` を、Entraにはアプリ登録のリダイレクトURIとして `https://app.example.com/` を登録する。
- `logout_hint` を渡さない場合、Entraがアカウントの選択画面を出すことがある（8章の3番）。

### 3.3 使うAPIと設定

| 使うもの | 仕様を書いた場所 |
|---|---|
| `POST /api/v1/auth/token`、`GET /api/v1/me` | [アプリJWTの発行の3章](app-token.md#3-インタフェース仕様) |
| 業務APIに共通するエラー | [ロールと入口によるAPI制御の3.2](api-authorization.md#32-共通のエラー) |
| `/config.json` と環境変数 | [配信経路と実行環境の3.2](delivery-runtime.md#32-spaの環境変数とconfigjson) |

## 4. 内部設計

### 4.1 処理の流れ

ログインの流れは、[全体の設計書の3.3](overview.md#33-全体の処理の流れ)のとおり。

### 4.2 画面側の動き

SPAごとに使うプールは1つに決まる。Amplifyの設定はアプリ全体で1つだけなので、この分け方と相性がよい。

| 場面 | 動き |
|---|---|
| 起動 | `/config.json` を読み、その値で `Amplify.configure` を呼んでから画面を始める。読めなければエラー画面を出す |
| ログイン | `signInWithRedirect` でCognitoへ移り、`/auth/callback` に戻る |
| API呼び出し | HttpInterceptorがアプリJWTを付ける。付ける相手は同じドメインの `/api` だけにする |
| 更新 | アプリJWTの残りが1分を切ったら、`fetchAuthSession({ forceRefresh: true })` でIDトークンを更新し、アプリJWTと交換し直す。同時に複数のAPIを呼んでも、更新は1回にまとめる |
| 画面の出し分け | `GET /me` のロールで表示を切り替える。これは見た目のためで、制限はAPIが行う |
| ログアウト（従業員） | メモリのアプリJWTを消し、Amplifyの `signOut` を呼ぶ。リフレッシュトークンが無効になり、Cognitoのログアウトを通ってログイン画面に戻る |
| ログアウト（カスタマー） | 従業員と同じ処理のあと、Entraからもログアウトさせる。順番は下のとおり |

### 4.3 カスタマーのチェーンログアウト

```mermaid
sequenceDiagram
  autonumber
  actor U as カスタマー
  participant S as SPA
  participant C as Cognito
  participant E as Entra External ID
  U->>S: ログアウトボタンを押す
  S->>S: アプリJWTを消す
  S->>C: リフレッシュトークンを無効にする（signOut）
  S->>C: /logout（logout_uri=/auth/logout）
  C-->>S: Cognitoのログインを消し、/auth/logout に戻す
  S->>E: ログアウト（post_logout_redirect_uri=/）
  E-->>S: Entraのログインを消し、ログイン画面に戻す
```

### 4.4 トークンの保管

期限は、[全体の設計書の4.3](overview.md#43-トークンの期限)のとおり。Cognitoのトークンは【仮】Amplifyの既定（localStorage）に置き、アプリJWTはメモリだけに置く。

### 4.5 画面とCognitoの設定で確認する項目

| 項目 | 設計内容 |
|---|---|
| Cognitoの設定 | 自己登録を無効にし、連携先はEntraだけにする。認可コードフローとPKCEを使い、クライアントシークレットは持たない |
| `custom:oid` の保護 | スコープは `openid email profile` だけを許可し、`aws.cognito.signin.user.admin` は許可しない。このスコープがなければ、利用者は自分の属性を更新できない |
| Entraの設定 | `oid` を受け取るため、CognitoからEntraへ要求するスコープに `profile` を含める |
| XSS対策 | リフレッシュトークンがlocalStorageに残るため、特に重要。Content-Security-Policyの設定は、[配信経路と実行環境の4.3](delivery-runtime.md#43-配信と接続で確認する項目)に書く |
| 後方互換性 | 初回のため影響なし |

トランザクション、排他制御、件数の上限は、該当なし。画面とCognitoの設定だけのため。

## 5. 変更内容

```
sample-spa/                                   # Angular
  src/main.ts                                 # 新規：config.jsonを読んでからAmplifyを設定する
  src/app/auth/
    app-config.ts                             # 新規：config.jsonの読み込みと検査
    auth.service.ts                           # 新規：ログイン、更新、ログアウト
    auth.interceptor.ts                       # 新規：アプリJWTの付与、401時の再取得
    auth.guard.ts                             # 新規：未ログイン、権限不足の画面遷移
  src/app/login/
    login.component.ts                        # 新規：ログイン画面
    callback.component.ts                     # 新規：Cognitoからの戻り先
    logout.component.ts                       # 新規：Cognitoから戻り、Entraのログアウトへ移す（customerだけ）
  src/app/routes.customer.ts                  # 新規：カスタマー用の画面の一覧
  src/app/routes.employee.ts                  # 新規：従業員用の画面の一覧
infra/                                        # AWSの構成定義
  cognito.*                                   # 新規：ユーザープール2つ、連携、クライアント
```

**リリース手順と戻し方**：Entraのアプリ登録、Cognito、SPAの順に出す。全体の順番は、[全体の設計書の5章](overview.md#5-機能ごとの設計書)のとおり。戻すときは、SPAを1つ前のイメージに戻す。

## 6. 影響範囲

| 対象 | 影響 | 対応 |
|---|---|---|
| Entra ID / External IDの管理者 | リダイレクトURIと必要なスコープの登録が必要になる | [全体の設計書の6章](overview.md#6-影響範囲)でまとめて依頼する。登録する値は3.2と4.5に書く |
| 認証API | IDトークンの `custom:oid` を使う | 属性マッピングを先に設定する |
| 既存の画面とテスト | 初回のため、なし | なし |

## 7. テスト設計

| No | 観点 | 条件 | 期待結果 | 要件 |
|---|---|---|---|---|
| 1 | ログインの画面遷移 | ログインボタンを押し、Entraでログインする | `/auth/callback` に戻り、ロールに合った画面が出る | R1、R2 |
| 2 | 同時の更新 | 期限切れ直前に、APIを5本同時に呼ぶ | 更新は1回だけ。5本とも成功する | R4 |
| 3 | 属性の書き換え | 自分のアクセストークンで `custom:oid` を更新する | Cognitoが拒否する | R2 |
| 4 | ログアウト | ログアウト後に、画面を再読み込みする | ログイン画面が出る。古いリフレッシュトークンは使えない | R1 |
| 5 | カスタマーのチェーンログアウト | ログアウト後に、もう一度ログインボタンを押す | Entra External IDが認証を求める | R8 |
| 6 | 従業員のログアウト | ログアウト後に、社内の別のシステムを開く | Entra IDのログインは残っている | R8 |
| 7 | 1日の期限 | カスタマーと従業員のそれぞれで、ログインから1日を過ぎて、トークンを更新する | 更新に失敗し、ログイン画面に戻る | R4 |

境界値：アプリJWTの残り時間が1分を切ったときに更新する。残り61秒では更新せず、残り59秒では更新する。

## 8. 未決事項

| No | 論点 | 担当 | 期限 | 結論 |
|---|---|---|---|---|
| 1 | Hosted UIのボタン画面を見せるか、飛ばすか（2.1） | 〈氏名〉 | 〈日付〉 | 【仮】飛ばす |
| 2 | Cognitoのトークンの保管場所（4.4） | 〈氏名〉 | 〈日付〉 | 【仮】localStorageのまま |
| 3 | チェーンログアウトの順番（2.2）と、Entraのアカウント選択画面を省くか。省くには `login_hint` クレームを `logout_hint` として渡す。External IDでも使えるかは確認が必要 | 〈氏名〉 | 〈日付〉 | 【仮】2.2の案A。選択画面は省かない |

## 更新履歴

| 日付 | チケット | 変更の概要 |
|---|---|---|
| 〈日付〉 | 〈番号とリンク〉 | 新規作成 |

## 参考

確認日：2026年12月28日

- [Cognito：認可エンドポイント](https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html)
- [Cognito：ログアウトエンドポイント](https://docs.aws.amazon.com/cognito/latest/developerguide/logout-endpoint.html)
- [Cognito：属性マッピング](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-specifying-attribute-mapping.html)
- [Cognito：ユーザー属性と権限](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-attributes.html)
- [Cognito：UpdateUserAttributes（必要なスコープ）](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_UpdateUserAttributes.html)
- [Entra：IDトークンのクレーム](https://learn.microsoft.com/en-us/entra/identity-platform/id-token-claims-reference)
- [Amplify：セッションの管理](https://docs.amplify.aws/ai/pages/frontend/auth/manage-user-sessions.md)
- [Cognito：リフレッシュトークン](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-refresh-token.html)
- [Entra：OpenID Connectのサインアウト](https://learn.microsoft.com/en-us/entra/identity-platform/v2-protocols-oidc)
- [Entra：アカウント選択画面を出さないサインアウト](https://learn.microsoft.com/en-us/troubleshoot/entra/entra-id/app-integration/sign-out-of-openid-connect-oauth2-applications-without-user-selection-prompt)
