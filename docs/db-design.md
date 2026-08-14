# レシピストッカー DB設計（Supabase / PostgreSQL）

`docs/requirements.md` で確定した内容をもとにしたテーブル設計案です。
実装（マイグレーション適用）はまだ行っていません。要件定義完了の確認後に着手します。

## ER概要

```
auth.users (Supabase Auth管理)
    │ 1:1
    ▼
profiles
    │ 1:N                      │ 1:N
    ▼                          ▼
invite_codes              recipes ──N:M── tags
(created_by / used_by)         │              (recipe_tagsテーブル経由)
                                │ 1:N
                                ▼
                           ingredients
```

## テーブル定義

### profiles
Supabase Authの`auth.users`を拡張するアプリ用プロフィール。

| カラム | 型 | 説明 |
|---|---|---|
| id | uuid PK | `auth.users.id` を参照 |
| default_servings | int, default 2 | 一覧・詳細のデフォルト表示人数 |
| created_at | timestamptz | |

### invite_codes
パートワーの招待コード管理用。

| カラム | 型 | 説明 |
|---|---|---|
| id | uuid PK | |
| code | text, UNIQUE | 招待コード文字列 |
| created_by | uuid FK → profiles.id | 発行者 |
| used_by | uuid FK → profiles.id, nullable | 使用者（未使用ならnull） |
| expires_at | timestamptz, nullable | 有効期限（要否は未確定） |
| used_at | timestamptz, nullable | |
| created_at | timestamptz | |

### recipes

| カラム | 型 | 説明 |
|---|---|---|
| id | uuid PK | |
| source_url | text, UNIQUE | 元レシピのURL（重複登録防止） |
| title | text | 料理名 |
| image_url | text, nullable | 元サイトの画像URL |
| duration_minutes | int, nullable | 所要時間（分）。AI抽出、失敗時はnull |
| base_servings | int, nullable | 元レシピの基準人数。AI抽出、失敗時はnull |
| is_favorite | boolean, default false | お気に入り（レシピ単位・2人で共有） |
| extraction_status | text | `'success'` \| `'partial'` \| `'failed'` |
| registered_by | uuid FK → profiles.id | 登録者（表示は任意） |
| created_at | timestamptz | |
| updated_at | timestamptz | |

※ 作り方（手順）は保持しません。元サイトへのリンクから確認する前提です。

### ingredients

| カラム | 型 | 説明 |
|---|---|---|
| id | uuid PK | |
| recipe_id | uuid FK → recipes.id, ON DELETE CASCADE | |
| name | text | 材料名（検索対象） |
| quantity_text | text | 元の分量表記そのまま（例: "大さじ1", "少々"） |
| quantity_value | numeric, nullable | スケーリング計算用の数値部分（数値化できた場合のみ） |
| unit | text, nullable | 単位（"g", "個", "大さじ" など） |
| sort_order | int | 表示順 |

### tags

| カラム | 型 | 説明 |
|---|---|---|
| id | uuid PK | |
| name | text, UNIQUE | ジャンル名（"和食", "中華" など） |

### recipe_tags（中間テーブル、多対多）

| カラム | 型 | 説明 |
|---|---|---|
| recipe_id | uuid FK → recipes.id, ON DELETE CASCADE | |
| tag_id | uuid FK → tags.id, ON DELETE CASCADE | |

主キー: (recipe_id, tag_id)

## 未確定・今後詰める点
- `duration_minutes` の数値化ルール（幅表記「20〜30分」の扱い）
- `quantity_value` が算出できない材料（「少々」「お好みで」等）のスケーリング時の表示ルール
- `extraction_status` が `'partial'`/`'failed'` の場合のUI・再解析フロー
- `invite_codes.expires_at` の要否
- Row Level Security (RLS) ポリシーの具体設計（2アカウントのみが全件参照・更新可能にする方針）

---
本ドキュメントの内容が確定するまで実装（マイグレーション適用）には着手しません。
