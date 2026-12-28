# 記入例：アプリJWTの発行（認証API）

> 架空のシステムの記入例です。[WebAPIテンプレート](../../templates/webapi.md)から作っています。
> 【仮】は、サンプルを完成させるために仮に決めた内容です。

| 項目 | 内容 |
|---|---|
| チケット | 〈番号とリンク〉 |
| 全体の設計書 | [ログインとロールによるAPI制御（全体）](overview.md) |
| 対象 | sample-api（Jakarta EE）、DB |
| 作成者 / レビュアー | 〈氏名〉 / 〈氏名〉 |
| 状態 | 作成中 |
| 対象リリース | 初回リリース |

## 1. 背景と要件

### 1.1 要求（なぜ作るか）

- 開発チームは、利用者の種類が増えても、業務APIの認可の作りを変えずに済ませたい。Cognitoのトークンの違いを、このAPIで吸収する。

### 1.2 要件（何を作るか）

| ID | この設計書で受け持つ内容 |
|---|---|
| R2 | 2つのユーザープールのIDトークンを検証する |
| R3 | DBのユーザーとロールを調べ、アプリJWTに入れる |
| R4 | アプリJWTの期限を、IDトークンの期限と同じにする |
| R5 | プールの追加を、設定だけで済ませる |
| R9 | プールに許していない入口からの交換を拒否する |

### 1.3 やらないこと

| 項目 | 理由 |
|---|---|
| ユーザーとロールの登録、変更のAPI | 全体の対象外。DBのデータは運用で登録する |
| アプリJWTの個別の取り消し | 期限（最長60分）での反映を許容するため |

### 1.4 ユースケース

**前提**：SPAが、CognitoからIDトークンを受け取っている。

1. SPAがIDトークンを送る。
2. システムがIDトークンを検証し、ロール入りのアプリJWTを返す。
3. SPAが自分の情報を取得し、表示に使う。

**例外**：DBに登録がない、または停止中の利用者には、アプリJWTを発行しない。

## 2. 方式の検討

該当なし。トークンを交換する方式と、利用者を結び付けるIDは、複数の機能に関わるため、全体の設計書の[2.1](overview.md#21-ロールをapiに渡す方法)と[2.2](overview.md#22-dbのユーザーと結び付けるid)で決めている。

## 3. インタフェース仕様

### 3.1 エンドポイント

| API | メソッドとパス | 認証 | 冪等性 |
|---|---|---|---|
| アプリJWTの発行 | `POST /api/v1/auth/token` | 本文のIDトークンを検証する | あり。何度呼んでもデータは変わらない |
| 自分の情報の取得 | `GET /api/v1/me` | アプリJWT（ロール不問） | あり |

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

アプリJWTの中身は、[全体の設計書の4.2](overview.md#42-アプリjwtの中身)のとおり。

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
| 403 | USER_NOT_REGISTERED | DBに外部IDの登録がない | 「利用できません」と表示する |
| 403 | USER_DISABLED | DBで停止中 | 「利用できません」と表示する |
| 503 | AUTH_UNAVAILABLE | Cognitoの公開鍵を取得できず、手元にもない | 時間を空けて再送する |

ENTRY_NOT_ALLOWEDと、`GET /api/v1/me` が返すINVALID_TOKENは、[業務APIに共通するエラー](api-authorization.md#32-共通のエラー)と同じ。

## 4. 内部設計

### 4.1 処理の流れ

IDトークンを検証する順番：

1. 署名を検証する前に `iss` を読み、設定済みのプールの一覧と照合する。一覧になければ401を返す。
2. 一致したプールの公開鍵で署名を検証する。鍵のURLは設定から作り、トークンの値からは作らない。
3. `aud` がそのプールのアプリクライアントID、`token_use` が `id`、`exp` が期限内であることを確認する。
4. 一致したプールの入口のホスト名と、リクエストのHostヘッダーを比べる。違えば403（ENTRY_NOT_ALLOWED）を返す。
5. プール名と `custom:oid` の組でDBを検索する。`custom:oid` がない場合は、登録なしとして403を返す。
6. ユーザーが有効なら、ロールを取得してアプリJWTを発行する。

### 4.2 クラス構成

| クラス | 層 | 責務 | 区分 |
|---|---|---|---|
| AuthTokenResource | Resource | 入力の検証、HTTPとの変換 | 新規 |
| MeResource | Resource | 自分の情報を返す | 新規 |
| TokenExchangeService | Service | 検証、ユーザーの取得、発行の流れ | 新規 |
| IdTokenVerifier | Service（interface） | IDトークンを検証し、プール名と外部IDを返す | 新規 |
| CognitoIdTokenVerifier | Infrastructure | Cognito用の実装。公開鍵を保持する | 新規 |
| AppTokenIssuer | Service | アプリJWTを組み立て、RS256で署名する | 新規 |
| User | Domain | 有効かどうかを判断し、ロールを持つ | 新規 |
| UserRepository | Repository | 外部IDでユーザーとロールを取得する | 新規 |

### 4.3 データアクセス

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

### 4.4 WebAPIとして確認する項目

| 項目 | 設計内容 |
|---|---|
| トランザクション・排他制御 | 該当なし。読み取りだけのため |
| 外部連携 | Cognitoの公開鍵を取得する。タイムアウト3秒。取得した鍵は保持し、知らない `kid` が来たときだけ取り直す。取り直しは1分に1回まで |
| 性能 | 【仮】発行APIは毎秒20件の負荷で、95%を500ミリ秒以内に返す |
| 件数の上限 | 該当なし。1人分の処理のため |
| 署名鍵 | 秘密鍵はSecrets Managerに置く。切り替え方は、[全体の設計書の4.2](overview.md#42-アプリjwtの中身)のとおり |
| ログ | ユーザーID、プール名、結果、`jti` を記録する。トークンの本文、氏名、メールアドレスは記録しない |
| 後方互換性 | 初回のため影響なし |

## 5. 変更内容

```
sample-api/                                   # Jakarta EE（Open Liberty）
  openapi/sample-api.yaml                     # 新規
  src/main/java/com/example/sample/auth/
    AuthTokenResource.java                    # 新規
    MeResource.java                           # 新規
    TokenExchangeService.java                 # 新規
    IdTokenVerifier.java                      # 新規：発行元が変わる境界
    CognitoIdTokenVerifier.java               # 新規
    AppTokenIssuer.java                       # 新規
  src/main/java/com/example/sample/user/
    User.java                                 # 新規
    UserRepository.java                       # 新規
  src/main/resources/db/migration/
    V001__create_users_and_roles.sql          # 新規
  src/test/java/com/example/sample/auth/
    TokenExchangeServiceTest.java             # 新規
    AuthTokenApiTest.java                     # 新規
```

**リリース手順と戻し方**：DDLを先に適用し、その後にAPIを出す。戻すときはAPIを1つ前のイメージに戻す。APIは共用なので、両方の画面に影響する。

## 6. 影響範囲

| 対象 | 影響 | 対応 |
|---|---|---|
| APIの利用者 | SPAが、ログイン後と更新のたびに呼ぶ | [ログインとログアウトの4.2](login-logout.md#42-画面側の動き)に合わせる |
| 他のAPI、バッチ | 初回のため、なし | なし |
| DB | テーブルを4つ新しく作る | 利用者とロールのデータは、運用で登録する |
| ドキュメント | OpenAPI定義 | 今回作る |
| 既存テスト | 初回のため、なし | なし |

## 7. テスト設計

| No | 観点 | 条件 | 期待結果 | 要件 |
|---|---|---|---|---|
| 1 | 正常 | 登録済みで有効な利用者のIDトークンを送る | 200。poolとgroupsが正しく、expiresAtがIDトークンのexpと同じ | R2、R3、R4 |
| 2 | 自分の情報 | 発行されたアプリJWTで `GET /api/v1/me` を呼ぶ | 200。rolesがアプリJWTのgroupsと同じ | R3 |
| 3 | プールの取り違え | 同じoidを、別のプールのIDトークンで送る | 403 USER_NOT_REGISTERED | R2 |
| 4 | 知らない発行元 | 一覧にないユーザープールのIDトークン | 401。公開鍵を取りに行かない | R2 |
| 5 | トークンの種類違い | アクセストークンをidTokenとして送る | 401 INVALID_ID_TOKEN | R3 |
| 6 | 停止中の利用者 | DBで停止中の利用者のIDトークンを送る | 403 USER_DISABLED | R3 |
| 7 | 従業員のIDトークンと入口 | 従業員のIDトークンを、`app.example.com` の `/auth/token` に送る | 403 ENTRY_NOT_ALLOWED。アプリJWTを発行しない | R9 |
| 8 | 公開鍵の取得の失敗 | 鍵を保持していない状態で、Cognitoへの接続を止める | 503 AUTH_UNAVAILABLE | R2 |
| 9 | プールの追加 | 3つ目のプールを、環境変数とDBのデータだけで足す | ソースとテーブルを変えずに、アプリJWTを発行できる | R5 |

境界値：

| 項目 | 期限内 | 期限切れ |
|---|---|---|
| IDトークンの期限 | 期限の1秒前：200 | 期限の1秒後：401 |

時刻のずれをどこまで許すかは、[全体の設計書の8章](overview.md#8-未決事項)の4番で決める。決めた秒数の前後も、境界値に加える。

## 8. 未決事項

| No | 論点 | 担当 | 期限 | 結論 |
|---|---|---|---|---|
| 1 | 発行APIの性能目標（4.4） | 〈氏名〉 | 〈日付〉 | 【仮】毎秒20件で、95%を500ミリ秒以内 |

## 更新履歴

| 日付 | チケット | 変更の概要 |
|---|---|---|
| 〈日付〉 | 〈番号とリンク〉 | 新規作成 |

## 参考

確認日：2026年12月28日

- [Cognito：JWTの検証](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html)
- [Entra：IDトークンのクレーム](https://learn.microsoft.com/en-us/entra/identity-platform/id-token-claims-reference)
