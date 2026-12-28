# 記入例：ログインとロールによるAPI制御（WebAPI＋SPA）

> 架空のシステムの記入例です。[WebAPIテンプレート](../templates/webapi.md)に「2.1 決めた構成」「4.2 画面側の動き」「4.3 コンテナと環境変数」を足しています。
> 【仮】は、サンプルを完成させるために仮に決めた内容です。

| 項目 | 内容 |
|---|---|
| チケット | 〈番号とリンク〉 |
| 対象 | sample-spa（Angular、2イメージ）、sample-api（Jakarta EE、1イメージ）、AWS環境 |
| 作成者 / レビュアー | 〈氏名〉 / 〈氏名〉 |
| 状態 | 作成中 |
| 対象リリース | 初回リリース |

## 1. 背景と要件

### 1.1 要求（なぜ作るか）

- カスタマーは、インターネットから普段のアカウントでログインし、自分に許された機能だけを使いたい。
- 従業員は、このシステム専用のパスワードを増やさず、社内アカウントでログインしたい。
- 開発チームは、利用者の種類が増えても、業務APIの認可の作りを変えずに済ませたい。

### 1.2 要件（何を作るか）

| ID | 要件 |
|---|---|
| R1 | SPAにログイン画面を作る。パスワードの入力はCognitoのログイン画面（Hosted UI）と、その先のIDプロバイダーに任せる |
| R2 | ユーザープールを2つに分ける。カスタマーはEntra External ID、従業員はEntra IDと連携する |
| R3 | ユーザーとロールはDBで管理し、ロールに応じてAPIの利用を制限する |
| R4 | すべてのトークンに期限を設け、定期的に更新する。IDトークンとアクセストークンは既定の期限を使い、アプリのJWTもそれに合わせる。カスタマーも従業員も、ログインから1日で再ログインにする |
| R5 | ユーザープールが増えても、業務APIとテーブル構成を変えずに対応できる |
| R6 | SPAのコンテナイメージは、カスタマー用と従業員用の2つに分ける。接続先は環境変数で切り替える |
| R7 | APIのコンテナイメージは1つにし、カスタマーと従業員で共用する |
| R8 | カスタマーがログアウトしたら、CognitoとEntra External IDの両方からログアウトさせる（チェーンログアウト）。従業員は、Entra IDからはログアウトさせない |
| R9 | カスタマーはCloudFront経由、従業員はイントラネットから内部ALB経由で接続する。従業員のトークンは、カスタマーの入口では受け付けない |

### 1.3 やらないこと

| 項目 | 理由 |
|---|---|
| カスタマーの会員登録 | 今回の対象外。External IDとDBの両方に、利用者が登録済みである前提とする |
| ユーザーとロールの管理画面 | 今回の対象外。DBのデータは運用で登録する |
| ロール変更の即時反映 | トークンの期限（最長60分）での反映を許容するため |

### 1.4 ユースケース

**前提**：利用者がIDプロバイダーとDBの両方に登録されている。

1. カスタマーはカスタマー用、従業員は従業員用のURLを開く。
2. SPAがログイン画面を表示する。
3. 利用者がログインボタンを押す。
4. システムが、対応するCognitoを経由してEntraのログイン画面へ移す。
5. 利用者がEntraでログインする。
6. SPAが、利用者のロールで使える機能を表示する。

**例外**

- DBに登録がない、または停止中の利用者には「利用できません」と表示し、機能を表示しない。
- リフレッシュトークンの期限（1日）が切れたら、SPAはログイン画面に戻す。

## 2. 方式の検討

### 2.1 決めた構成

Cognitoのトークンを、ロール入りの「アプリJWT」に交換する。業務APIが受け付けるのはアプリJWTだけにする。

```mermaid
flowchart TB
  CU[カスタマー] -->|インターネット| CF[CloudFront]
  EU[従業員] -->|イントラネット| ALBE["従業員用の内部ALB"]
  CF --> ALBC["カスタマー用のALB"]
  ALBC --> SC
  ALBC -->|"/api/*"| API
  ALBE --> SE
  ALBE -->|"/api/*"| API
  subgraph ecs[コンテナ]
    SC["SPAイメージ<br/>customer"]
    SE["SPAイメージ<br/>employee"]
    API["共用APIイメージ<br/>Open Liberty"]
  end
  subgraph cognito[Cognito]
    CP["customerプール"]
    EP["employeeプール"]
  end
  subgraph entra[Microsoft Entra]
    EXT["External ID"]
    EID["Entra ID"]
  end
  DB[("DB<br/>ユーザー・ロール")]
  SC -->|ログイン| CP
  SE -->|ログイン| EP
  CP -->|OIDC連携| EXT
  EP -->|OIDC連携| EID
  SC -->|"IDトークンを交換し<br/>アプリJWTで呼ぶ"| API
  SE -->|"IDトークンを交換し<br/>アプリJWTで呼ぶ"| API
  API -->|ロールを取得| DB
```

図のSPAからの矢印は、ブラウザで動くSPAからの通信を表す。APIへの通信も、実際には図の入口（CloudFront、ALB）を通る。SPAのコンテナは、画面のファイルと設定を配るだけである。

| 部品 | 役割 | 持たない役割 |
|---|---|---|
| Entra ID / External ID | 本人確認 | このシステムのロール |
| Cognito（2プール） | IDプロバイダーとの連携、トークンの発行と更新 | ロールの管理 |
| 認証API | IDトークンの検証、ロールの取得、アプリJWTの発行 | パスワードの扱い |
| 入口の検査（APIの共通処理） | プールと入口のホスト名の組が正しいかの確認 | ロールの判断 |
| 業務API | アプリJWTの検証、ロールによる制限 | ユーザープールの違いの判断 |
| DB | ユーザー、ロール、外部IDとの対応 | パスワードの保存 |
| SPA（2イメージ） | 自分のプールでのログイン、トークンの更新、画面の出し分け | 権限の最終判断、もう一方のプールの情報 |

APIは、Jakarta EEの実行環境としてOpen Libertyで動かす。

3つのコンテナはECS Fargateで動かす。DBはAurora PostgreSQLにする。

| URL | 入口 | 振り分け先 |
|---|---|---|
| `https://app.example.com/` | CloudFront → カスタマー用のALB | SPA customer |
| `https://staff.example.com/` | イントラネット → 従業員用の内部ALB | SPA employee |
| 上の2つのドメインの `/api/*` | それぞれの入口 | API（同じコンテナ） |

APIのコンテナは1つのECSサービスとし、2つのALBのターゲットグループに登録する。

画面とAPIが同じドメインになるため、CORSの設定は要らない。AmplifyはSPAに組み込むライブラリだけを使い、Amplify Hostingは使わない。

### 2.2 ロールをAPIに渡す方法

| 案 | 概要 | 良い点 | 懸念 | 判断と理由 |
|---|---|---|---|---|
| A | Cognitoのトークンを、ロール入りのアプリJWTに交換する | 業務APIが検証する発行元が1つになる。プールが増えても認証APIの設定だけで済む | 署名鍵の管理と、交換処理が必要 | 採用。R3、R4、R5を満たす |
| B | 業務APIがCognitoのトークンを直接受け取り、毎回DBのロールを見る | ロール変更がすぐ反映される | 業務APIが複数の発行元を扱う。毎回DBを読む | 不採用。R5に合わない。即時反映が必要になれば再検討する |
| C | Cognitoのトークン生成時に、LambdaでロールをDBから取って埋め込む | アプリでの交換が不要 | 各プールにLambdaとDB接続が必要。業務APIは複数の発行元を扱うまま | 不採用。DBの障害がログイン全体の障害になる |

### 2.3 DBのユーザーと結び付けるID

| 案 | 概要 | 判断と理由 |
|---|---|---|
| A | Entraの `oid` をCognitoの `custom:oid` に写し、DBの外部IDと照合する | 採用。`oid` は変わらず、Entra側でログイン前に調べて登録できる |
| B | Cognitoの `sub` で照合する | 不採用。初回ログインまで値が決まらず、事前に登録できない |
| C | メールアドレスで照合する | 不採用。変更や再利用があり、別人と結び付くおそれがある |

案Aでは、`custom:oid` にアプリクライアントの書き込み権限が必要になる。利用者自身に書き換えられると他人になりすませるため、4.6の対策とあわせて採用する。

### 2.4 Cognitoのログイン画面の出し方

| 案 | 概要 | 判断と理由 |
|---|---|---|
| A | IDプロバイダーを指定してCognitoを呼び、そのままEntraへ移す | 【仮】採用。連携先がプールごとに1つなので、選ぶだけの画面を省ける |
| B | Hosted UIを表示し、連携先のボタンを押してもらう | 不採用。押す回数が1回増える。連携先が2つ以上になれば、こちらに変える |

どちらの案でも、入口はCognitoのドメインで、SPAはパスワードを扱わない。

### 2.5 SPAのイメージの分け方

| 案 | 概要 | 判断と理由 |
|---|---|---|
| A | ソースは1つ。ビルド時に種類を指定して2つのイメージを作り、接続先は起動時の環境変数で渡す | 採用。従業員用の画面のコードが、カスタマーに配られない。開発、検証、本番で同じイメージを使える |
| B | イメージは1つ。環境変数だけで2種類として動かす | 不採用。R6に合わない。従業員用のコードもカスタマーのブラウザに届く |
| C | ソースから2つに分ける | 不採用。ログインや更新の処理を二重に直すことになる |

### 2.6 ログアウトの範囲と順番

CognitoのログアウトだけではEntraのログインが残る（OIDC連携のため）。R8に合わせ、カスタマーはEntraまで続けてログアウトさせる。

| 案 | 概要 | 判断と理由 |
|---|---|---|
| A | Cognitoからログアウトし、SPAの中継用URL（`/auth/logout`）に戻ってから、Entraのログアウトへ移す | 【仮】カスタマーに採用。それぞれに登録する戻り先が、固定のURLだけで済む |
| B | Cognitoの戻り先（`logout_uri`）に、Entraのログアウト用URLを直接指定する | 不採用。戻り先はCognitoに登録したURLに限られる。Entraに渡すパラメーター付きのURLの扱いが、公式文書に書かれていない |
| C | Cognitoからだけログアウトする | 従業員に採用。社内の他のシステムのログインに影響させない。カスタマーには、R8を満たさないため不採用 |

従業員は、ログアウト後にログインボタンを押すと、Entra IDのログインが残っていればパスワードなしで再びログインできる。

### 2.7 入口の分け方

| 案 | 概要 | 判断と理由 |
|---|---|---|
| A | ALBを2つに分ける。カスタマー用も内部ALBにし、CloudFrontのVPCオリジンでつなぐ | 【仮】採用。どちらのALBもインターネットに公開しない。カスタマーの入口から従業員用の画面に届かない |
| B | ALBを2つに分け、カスタマー用はインターネット向けにする | 不採用。CloudFrontを通らない接続を、独自ヘッダーやセキュリティグループで防ぐ設定が増える |
| C | 1つのALBを共用する | 不採用。ホスト名の振り分けの設定を誤ると、従業員用の画面がインターネットに出る |

## 3. インタフェース仕様

### 3.1 エンドポイント

| API | メソッドとパス | 認証 | 冪等性 |
|---|---|---|---|
| アプリJWTの発行 | `POST /api/v1/auth/token` | 本文のIDトークンを検証する | あり。何度呼んでもデータは変わらない |
| 自分の情報の取得 | `GET /api/v1/me` | アプリJWT（ロール不問） | あり |
| 業務API | 各設計書で決める | アプリJWTと、APIごとに決めたロール | 各設計書で決める |

### 3.2 アプリJWTの発行：リクエスト

| 項目 | 場所 | 型 | 必須 | 制約 | 説明 |
|---|---|---|---|---|---|
| idToken | ボディ | string | ○ | JWT形式、8192文字以内 | CognitoのIDトークン |

IDトークンを使うのは、`custom:oid` がIDトークンに入るため。Authorizationヘッダーに入れないのは、アプリJWTとして検証されるのを避けるため。

```json
{
  "idToken": "eyJraWQiOi..."
}
```

### 3.3 アプリJWTの発行：レスポンス（成功）

ステータスコード：200（`Cache-Control: no-store` を付ける）

| 項目 | 型 | null | 説明 |
|---|---|---|---|
| accessToken | string | なし | アプリJWT |
| tokenType | string | なし | Bearer 固定 |
| expiresAt | string（date-time） | なし | アプリJWTの期限。IDトークンの期限と同じ |

```json
{
  "accessToken": "eyJhbGciOiJSUzI1NiIs...",
  "tokenType": "Bearer",
  "expiresAt": "2027-01-15T11:30:00+09:00"
}
```

アプリJWTの中身：

| クレーム | 内容 | 例 |
|---|---|---|
| iss | 発行者 | `urn:example:sample-api` |
| aud | 利用先 | `sample-api` |
| sub | DBのユーザーID | `7b1e...`（UUID） |
| groups | DBのロール | `["ORDER_VIEWER"]` |
| pool | ログインしたプール | `customer` / `employee` |
| iat / exp | 発行時刻 / 期限 | expはIDトークンのexpと同じ値 |
| jti | JWTごとのID | UUID |

氏名やメールアドレスは入れない。必要な画面は `GET /api/v1/me` で取得する。

### 3.4 自分の情報の取得：レスポンス（成功）

```json
{
  "userId": "7b1e0c52-3f0a-4a53-9a43-2f1f5f0d9c11",
  "displayName": "練馬 花子",
  "pool": "employee",
  "roles": ["ORDER_VIEWER", "ORDER_APPROVER"]
}
```

`roles` はDBの現在値ではなく、アプリJWTの値を返す。画面の表示と、APIの判定をそろえるため。

### 3.5 エラー

| ステータス | エラーコード | 発生条件 | 呼び出し側の対応 |
|---|---|---|---|
| 400 | VALIDATION_ERROR | idTokenがない、形式が違う | 不具合として直す |
| 401 | INVALID_ID_TOKEN | IDトークンの署名、発行元、宛先、種類、期限のどれかが不正 | Cognitoのトークンを1回更新する。それでも失敗ならログイン画面へ |
| 401 | INVALID_TOKEN | アプリJWTがない、不正、期限切れ | アプリJWTを1回取り直す。それでも失敗ならログイン画面へ |
| 403 | USER_NOT_REGISTERED | DBに外部IDの登録がない | 「利用できません」と表示する |
| 403 | USER_DISABLED | DBで停止中 | 「利用できません」と表示する |
| 403 | ENTRY_NOT_ALLOWED | そのプールの利用者に許していない入口から呼んだ | 正しいURLを開くよう案内する。再送しない |
| 403 | FORBIDDEN | ロールが足りない | 権限がないと表示する。再送しない |
| 503 | AUTH_UNAVAILABLE | Cognitoの公開鍵を取得できず、手元にもない | 時間を空けて再送する |

## 4. 内部設計

### 4.1 処理の流れ

```mermaid
sequenceDiagram
  autonumber
  actor U as 利用者
  participant S as SPA
  participant C as Cognito
  participant E as Entra
  participant A as API（Open Liberty）
  participant D as DB
  U->>S: ログインボタンを押す
  S->>C: 認可リクエスト（PKCE）
  C->>E: OIDCでログインを依頼
  U->>E: ログイン
  E-->>C: 認可コード
  C-->>S: 認可コード
  S->>C: 認可コードをトークンに交換
  C-->>S: ID、アクセス、リフレッシュ
  S->>A: POST /auth/token（IDトークン）
  A->>A: IDトークンを検証
  A->>D: 外部IDでユーザーとロールを取得
  D-->>A: ユーザー、ロール
  A-->>S: アプリJWT
  S->>A: 業務API（アプリJWT）
  A->>A: アプリJWTとロールを検証
  A-->>S: 結果
```

認証APIがIDトークンを検証する順番：

1. 署名を検証する前に `iss` を読み、設定済みのプールの一覧と照合する。一覧になければ401を返す。
2. 一致したプールの公開鍵で署名を検証する。鍵のURLは設定から作り、トークンの値からは作らない。
3. `aud` がそのプールのアプリクライアントID、`token_use` が `id`、`exp` が期限内であることを確認する。
4. 一致したプールの入口のホスト名と、リクエストのHostヘッダーを比べる。違えば403（ENTRY_NOT_ALLOWED）を返す。
5. プール名と `custom:oid` の組でDBを検索する。`custom:oid` がない場合は、登録なしとして403を返す。
6. ユーザーが有効なら、ロールを取得してアプリJWTを発行する。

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

カスタマーのチェーンログアウト：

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

- `/auth/logout` は、開いたらすぐにEntraのログアウトへ移すだけの画面にする。未ログインでも開けるようにする。
- 戻り先は事前に登録する。Cognitoには「許可するサインアウトURL」として `https://app.example.com/auth/logout` を、Entraにはアプリ登録のリダイレクトURIとして `https://app.example.com/` を登録する。
- `logout_hint` を渡さない場合、Entraがアカウントの選択画面を出すことがある（未決事項の8番）。

### 4.3 コンテナと環境変数

| イメージ | 中身 | 作り方 |
|---|---|---|
| sample-spa-customer | nginxとカスタマー用の画面 | `docker build --build-arg APP_TYPE=customer` |
| sample-spa-employee | nginxと従業員用の画面 | `docker build --build-arg APP_TYPE=employee` |
| sample-api | Open LibertyとAPI | `docker build`。公式イメージ（`icr.io/appcafe/open-liberty` のkernel-slim）に、`features.sh` で必要な機能だけを足す |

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

APIの環境変数：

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

### 4.4 トークンの期限

| トークン | 期限 | 保管場所 | 更新方法 |
|---|---|---|---|
| Cognito IDトークン | 60分（既定） | Amplifyの既定（localStorage） | リフレッシュトークンで更新 |
| Cognito アクセストークン | 60分（既定） | 同上 | 同上 |
| Cognito リフレッシュトークン | 1日（既定の30日から変更） | 同上 | 切れたら再ログイン |
| アプリJWT | IDトークンのexpと同じ（最長60分） | メモリだけ | IDトークンの更新後に交換し直す |

- リフレッシュトークンの1日は、最後の操作からではなく、ログインした時刻から数える。IDトークンを更新しても延びない。
- 1日で切れるのは、このシステムのログインである。Entraのログインが残っていれば、パスワードなしで再びログインできることがある（未決事項の9番）。
- 期限切れの直前に更新したトークンは、IDトークンの期限まで使える。そのため、実際に使えなくなるのはログインから最長で約25時間後になる。
- ロールの変更と利用停止は、最長60分でAPIに反映される。
- Entraでアカウントを止めても、Cognitoのリフレッシュトークンはそれだけでは無効にならない。最長1日は更新できてしまうため、**利用停止はDBの `users.status` でも行う**。

### 4.5 クラスとテーブル

| クラス | 層 | 責務 | 区分 |
|---|---|---|---|
| AuthTokenResource | Resource | 入力の検証、HTTPとの変換 | 新規 |
| MeResource | Resource | 自分の情報を返す | 新規 |
| TokenExchangeService | Service | 検証、ユーザーの取得、発行の流れ | 新規 |
| IdTokenVerifier | Service（interface） | IDトークンを検証し、プール名と外部IDを返す | 新規 |
| CognitoIdTokenVerifier | Infrastructure | Cognito用の実装。公開鍵を保持する | 新規 |
| EntryHostFilter | Resource（共通処理） | アプリJWTの `pool` と、Hostヘッダーの組を確認する。JWTの検証後、すべての業務APIの前に動く | 新規 |
| AppTokenIssuer | Service | アプリJWTを組み立て、RS256で署名する | 新規 |
| User | Domain | 有効かどうかを判断し、ロールを持つ | 新規 |
| UserRepository | Repository | 外部IDでユーザーとロールを取得する | 新規 |

業務APIは `@RolesAllowed` でロールを指定する。アプリJWTの検証は、Open LibertyのMicroProfile JWT（`mpJwt-2.1`）に任せる。

Open Libertyは、期限の判定で5分のずれを既定で許す。未決事項の5番の【仮】（ずれを許さない）に合わせるため、`server.xml` の `mpJwt` に `clockSkew="-1"` を指定し、MicroProfileの設定 `mp.jwt.verify.clock.skew`（既定は0秒）を有効にする。

```java
@GET
@RolesAllowed("ORDER_VIEWER")
public List<OrderSummary> list() { ... }
```

```mermaid
erDiagram
  users ||--|{ user_identities : "外部IDを持つ"
  users ||--o{ user_roles : "割り当て"
  roles ||--o{ user_roles : "割り当て"
  users {
    uuid user_id PK
    varchar display_name
    varchar status "ACTIVE / DISABLED"
  }
  user_identities {
    uuid identity_id PK
    uuid user_id FK
    varchar pool_key "customer / employee"
    varchar external_id "Entraのoid"
  }
  roles {
    varchar role_code PK
    varchar role_name
  }
  user_roles {
    uuid user_id PK, FK
    varchar role_code PK, FK
  }
```

| テーブル | 操作 | 条件 |
|---|---|---|
| user_identities、users | SELECT | pool_key と external_id が一致。この組は一意制約を付ける |
| user_roles | SELECT | user_id が一致 |

### 4.6 WebAPIとして確認する項目

| 項目 | 設計内容 |
|---|---|
| トランザクション・排他制御 | 該当なし。読み取りだけのため |
| 外部連携 | Cognitoの公開鍵を取得する。タイムアウト3秒。取得した鍵は保持し、知らない `kid` が来たときだけ取り直す。取り直しは1分に1回まで |
| 性能 | 【仮】発行APIは毎秒20件の負荷で、95%を500ミリ秒以内に返す |
| 件数の上限 | 該当なし。1人分の処理のため |
| Cognitoの設定 | 自己登録を無効にし、連携先はEntraだけにする。認可コードフローとPKCEを使い、クライアントシークレットは持たない |
| `custom:oid` の保護 | スコープは `openid email profile` だけを許可し、`aws.cognito.signin.user.admin` は許可しない。このスコープがなければ、利用者は自分の属性を更新できない |
| Entraの設定 | `oid` を受け取るため、CognitoからEntraへ要求するスコープに `profile` を含める |
| 署名鍵 | 秘密鍵はSecrets Managerに置く。`kid` を付け、新旧2つの公開鍵を並べて切り替えられるようにする |
| CloudFrontのキャッシュ | `/api/*`、`/config.json`、`index.html` はキャッシュしない（CachingDisabled）。最短のキャッシュ時間が0より長いポリシーでは、`no-store` を付けてもキャッシュされるため。`/api/*` は、Authorizationヘッダーを含むすべてのヘッダーをALBに渡す（AllViewer） |
| CloudFrontとALBの接続 | 【仮】VPCオリジンを使う。東京リージョンでは、アベイラビリティーゾーン `apne1-az3` が使えないため、サブネットの配置で避ける |
| 従業員の通信経路 | 画面とAPIはイントラネットだけで届く。ただしCognitoとEntra IDのログイン画面はインターネットにあるため、社内からの接続を許可しておく |
| CORS | 許可しない。画面とAPIが同じドメインのため不要 |
| 入口の違いの扱い | プールごとに決めた入口のホスト名と、Hostヘッダーが違うリクエストを403で拒否する。IDトークンの交換と業務APIの両方で確認する。入口はURLを選べば変えられるため、権限を与える根拠には使わない。ロールの判定は、アプリJWTだけで行う |
| Hostヘッダーを信頼できる理由 | 2つのALBは、自分のホスト名だけをAPIとSPAに振り分け、それ以外は既定のルールで403を返す。CloudFrontからHostヘッダーを偽っても、従業員用のホスト名ではAPIに届かない。ALBの `routing.http.preserve_host_header.enabled`（既定はfalse）を `true` にし、Hostヘッダーを変えずにAPIへ渡す |
| XSS対策 | nginxでContent-Security-Policyを設定する。リフレッシュトークンがlocalStorageに残るため、特に重要 |
| ログ | ユーザーID、プール名、結果、`jti` を記録する。トークンの本文、氏名、メールアドレスは記録しない |
| 後方互換性 | 初回のため影響なし。ロールの名前はAPIの契約になるので、後から変えない |

### 4.7 ユーザープールを増やすとき（R5）

1. Cognitoにユーザープールと連携先を作る。
2. APIの環境変数に、プール名、発行元、クライアントID、入口のホスト名を1組足す。
3. SPAのイメージを1つ足す。既存の画面と同じでよければ、既存のイメージを別の環境変数で動かす。
4. DBに利用者とロールを登録する。

業務APIとテーブル構成は変わらない。

## 5. 変更内容

```
sample-spa/                                   # Angular
  Dockerfile                                  # 新規：APP_TYPEで2つのイメージを作り分ける
  docker/
    40-write-config.sh                        # 新規：起動時に環境変数から設定を作る
    nginx.conf.template                       # 新規：画面の配信、CSP、キャッシュの設定
  angular.json                                # 新規：customerとemployeeのビルド設定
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
sample-api/                                   # Jakarta EE（Open Liberty）
  Dockerfile                                  # 新規：共用のAPIイメージ
  openapi/sample-api.yaml                     # 新規
  src/main/liberty/config/server.xml          # 新規：使う機能、mpJwtの設定
  src/main/java/com/example/sample/auth/
    AuthTokenResource.java                    # 新規
    MeResource.java                           # 新規
    TokenExchangeService.java                 # 新規
    IdTokenVerifier.java                      # 新規：発行元が変わる境界
    CognitoIdTokenVerifier.java               # 新規
    EntryHostFilter.java                      # 新規：プールと入口の組の確認
    AppTokenIssuer.java                       # 新規
  src/main/java/com/example/sample/user/
    User.java                                 # 新規
    UserRepository.java                       # 新規
  src/main/resources/META-INF/
    microprofile-config.properties            # 新規：アプリJWTの発行者、利用先、公開鍵
  src/main/resources/db/migration/
    V001__create_users_and_roles.sql          # 新規
  src/test/java/com/example/sample/auth/
    TokenExchangeServiceTest.java             # 新規
    AuthTokenApiTest.java                     # 新規
infra/                                        # AWSの構成定義
  cognito.*                                   # 新規：ユーザープール2つ、連携、クライアント
  containers.*                                # 新規：SPA 2つとAPI 1つ
  network.*                                   # 新規：CloudFront、ALB 2つと振り分け
  data.*                                      # 新規：DB、署名鍵
```

**リリース手順と戻し方**：Entraのアプリ登録とCognito、DB、API、SPAの順に出す。初回リリースなので、問題があれば2つのALBの振り分けを止める。2回目以降は、1つ前のイメージに戻す。APIは共用なので、戻すと両方の画面に影響する。

## 6. 影響範囲

| 対象 | 影響 | 対応 |
|---|---|---|
| Entra ID / External IDの管理者 | Cognitoを連携先として登録する必要がある | リダイレクトURIと必要なスコープを伝え、登録を依頼する。External IDには、ログアウト後の戻り先も登録する |
| 社内ネットワークの管理者 | イントラネットから内部ALBへの経路と、名前解決が必要になる | 従業員用のURLの登録と、CognitoとEntra IDへの接続の許可を依頼する |
| 運用 | 利用者とロールの登録、停止の作業が発生する | 手順書を作る。退職時はEntraとDBの両方を止める |
| 業務APIの開発者 | APIごとに必要なロールを決める必要がある | 各設計書の3章に書く |
| 他のAPI・バッチ | 初回のため、なし | なし |
| ドキュメント | OpenAPI定義、ロールの一覧 | 今回作る |

## 7. テスト設計

| No | 観点 | 条件 | 期待結果 | 要件 |
|---|---|---|---|---|
| 1 | カスタマーのログイン | External IDでログインする | アプリJWTのpoolがcustomer。DBのロールが入る | R1、R2、R3 |
| 2 | 従業員のログイン | Entra IDでログインする | アプリJWTのpoolがemployee。DBのロールが入る | R1、R2、R3 |
| 3 | プールの取り違え | 同じoidを、別のプールのIDトークンで送る | 403 USER_NOT_REGISTERED | R2 |
| 4 | 知らない発行元 | 一覧にないユーザープールのIDトークン | 401。公開鍵を取りに行かない | R2 |
| 5 | トークンの種類違い | アクセストークンをidTokenとして送る | 401 INVALID_ID_TOKEN | R3 |
| 6 | Cognitoのトークンで業務APIを呼ぶ | IDトークンをAuthorizationヘッダーに付ける | 401 INVALID_TOKEN | R3 |
| 7 | ロール不足 | 必要なロールがない利用者 | 403 FORBIDDEN | R3 |
| 8 | ロールの変更 | ログイン中にDBのロールを外し、更新を待つ | 次のアプリJWTから反映される | R3、R4 |
| 9 | 利用停止 | ログイン中にDBで停止し、更新を待つ | 403 USER_DISABLED。画面が使えなくなる | R4 |
| 10 | 同時の更新 | 期限切れ直前に、APIを5本同時に呼ぶ | 更新は1回だけ。5本とも成功する | R4 |
| 11 | 属性の書き換え | 自分のアクセストークンで `custom:oid` を更新する | Cognitoが拒否する | R2 |
| 12 | イメージの分離 | customerイメージのファイルを調べる | 従業員用の画面のコードと、employeeプールの設定が入っていない | R6 |
| 13 | 環境変数の切り替え | 同じイメージを、検証環境と本番環境の値で起動する | それぞれのCognitoにつながる | R6 |
| 14 | 環境変数の不足 | COGNITO_CLIENT_IDを渡さずに起動する | 起動に失敗し、足りない名前がログに出る | R6 |
| 15 | APIの共用 | 1つのAPIに、両方のアプリJWTで同時にアクセスする | それぞれ自分のロールで判定される | R7 |
| 16 | ログアウト | ログアウト後に、画面を再読み込みする | ログイン画面が出る。古いリフレッシュトークンは使えない | R1 |
| 17 | カスタマーのチェーンログアウト | ログアウト後に、もう一度ログインボタンを押す | Entra External IDが認証を求める | R8 |
| 18 | 従業員のログアウト | ログアウト後に、社内の別のシステムを開く | Entra IDのログインは残っている | R8 |
| 19 | 1日の期限 | カスタマーと従業員のそれぞれで、ログインから1日を過ぎて、トークンを更新する | 更新に失敗し、ログイン画面に戻る | R4 |
| 20 | カスタマーの入口 | インターネットから、ALBに直接接続する | 接続できない。CloudFront経由なら接続できる | R9 |
| 21 | 従業員の入口 | インターネットから、従業員用のURLを開く | 接続できない。イントラネットからなら接続できる | R9 |
| 22 | 従業員のアプリJWTと入口 | 従業員のアプリJWTで、`app.example.com` の業務APIを呼ぶ | 403 ENTRY_NOT_ALLOWED。`staff.example.com` なら成功する | R9 |
| 23 | 従業員のIDトークンと入口 | 従業員のIDトークンを、`app.example.com` の `/auth/token` に送る | 403 ENTRY_NOT_ALLOWED。アプリJWTを発行しない | R9 |
| 24 | Hostヘッダーの偽装 | カスタマー用のALBに、Hostを `staff.example.com` にして送る | ALBが403を返し、APIに届かない | R9 |
| 25 | CloudFrontのキャッシュ | 2人のカスタマーが、続けて `GET /api/v1/me` を呼ぶ | それぞれ自分の情報が返る | R9 |

境界値：

| 項目 | 期限内 | 期限切れ |
|---|---|---|
| IDトークンの期限 | 期限の1秒前：200 | 期限の1秒後：401 |
| アプリJWTの期限 | 期限の1秒前：200 | 期限の1秒後：401 |

サーバー間の時刻のずれをどこまで許すかは、未決事項の5番で決める。決めた秒数の前後も、境界値に加える。

## 8. 未決事項

| No | 論点 | 担当 | 期限 | 結論 |
|---|---|---|---|---|
| 1 | Hosted UIのボタン画面を見せるか、飛ばすか（2.4） | 〈氏名〉 | 〈日付〉 | 【仮】飛ばす |
| 2 | ログアウト時に、Entraからもログアウトさせるか（2.6） | 〈氏名〉 | 2026年12月28日 | カスタマーはさせる（チェーンログアウト）。従業員はさせない |
| 3 | リフレッシュトークンの期限と保管場所（4.4） | 〈氏名〉 | 2026年12月28日 | カスタマーも従業員も1日にする。保管場所は【仮】localStorageのまま |
| 4 | 従業員用のURLを、社内ネットワークや管理端末に限るか（2.1） | 〈氏名〉 | 2026年12月28日 | イントラネットから内部ALB経由に限る。カスタマーはCloudFront経由にする |
| 5 | 期限の判定で許す、サーバー間の時刻のずれ | 〈氏名〉 | 〈日付〉 | 【仮】なし |
| 6 | 3つ目以降のユーザープールの利用者と連携先 | 〈氏名〉 | 〈日付〉 | |
| 7 | コンテナの実行環境、Jakarta EEの実行環境、DBの製品（2.1） | 〈氏名〉 | 2026年12月28日 | ECS Fargate、Open Liberty、Aurora PostgreSQLにする |
| 8 | チェーンログアウトの順番（2.6）と、Entraのアカウント選択画面を省くか。省くには `login_hint` クレームを `logout_hint` として渡す。External IDでも使えるかは確認が必要 | 〈氏名〉 | 〈日付〉 | 【仮】2.6の案A。選択画面は省かない |
| 9 | カスタマーの1日の期限が切れたときに、Entraからもログアウトさせるか。させないと、パスワードなしで再びログインできることがある | 〈氏名〉 | 2026年12月28日 | させない |
| 10 | 従業員のアプリJWTを、CloudFront側の `/api` で拒否するか。拒否しないと、発行済みのJWTがあればイントラネットの外からもAPIを呼べる | 〈氏名〉 | 2026年12月28日 | 拒否する（4.6）。確認の方法は【仮】Hostヘッダーで見分け、カスタマーのトークンも従業員の入口では拒否する |
| 11 | CloudFrontとカスタマー用ALBのつなぎ方（2.7） | 〈氏名〉 | 〈日付〉 | 【仮】VPCオリジンと内部ALB |
| 12 | 発行APIの性能目標（4.6） | 〈氏名〉 | 〈日付〉 | 【仮】毎秒20件で、95%を500ミリ秒以内 |

## 参考

確認日：2026年12月28日

- [Cognito：アプリクライアントの作成（トークンの既定期限）](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_CreateUserPoolClient.html)
- [Cognito：JWTの検証](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html)
- [Cognito：認可エンドポイント](https://docs.aws.amazon.com/cognito/latest/developerguide/authorization-endpoint.html)
- [Cognito：ログアウトエンドポイント](https://docs.aws.amazon.com/cognito/latest/developerguide/logout-endpoint.html)
- [Cognito：属性マッピング](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-specifying-attribute-mapping.html)
- [Cognito：ユーザー属性と権限](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-attributes.html)
- [Cognito：UpdateUserAttributes（必要なスコープ）](https://docs.aws.amazon.com/cognito-user-identity-pools/latest/APIReference/API_UpdateUserAttributes.html)
- [Entra：IDトークンのクレーム](https://learn.microsoft.com/en-us/entra/identity-platform/id-token-claims-reference)
- [Amplify：セッションの管理](https://docs.amplify.aws/ai/pages/frontend/auth/manage-user-sessions.md)
- [MicroProfile JWT 2.1](https://download.eclipse.org/microprofile/microprofile-jwt-auth-2.1/microprofile-jwt-auth-spec-2.1.pdf)
- [Cognito：リフレッシュトークン](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-refresh-token.html)
- [Entra：OpenID Connectのサインアウト](https://learn.microsoft.com/en-us/entra/identity-platform/v2-protocols-oidc)
- [Entra：アカウント選択画面を出さないサインアウト](https://learn.microsoft.com/en-us/troubleshoot/entra/entra-id/app-integration/sign-out-of-openid-connect-oauth2-applications-without-user-selection-prompt)
- [CloudFront：VPCオリジン](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html)
- [CloudFront：ALBへの直接接続の制限](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/restrict-access-to-load-balancer.html)
- [CloudFront：管理キャッシュポリシー](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html)
- [CloudFront：管理オリジンリクエストポリシー](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-origin-request-policies.html)
- [ECS：サービスの負荷分散](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-load-balancing.html)
- [Open Liberty：MicroProfile JWT 2.1の時刻のずれの設定](https://openliberty.io/blog/2022/10/27/22.0.0.12-beta.html)
- [Open Liberty：コンテナイメージ](https://github.com/OpenLiberty/ci.docker)
- [ALB：ロードバランサーの属性（Hostヘッダーの保持）](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html)
- [ALB：リスナールール](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/listener-update-rules.html)
