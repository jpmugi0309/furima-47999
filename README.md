# テーブル設計

## users

| Column             | Type   | Options                   |
|--------------------|--------|---------------------------|
| name               | string | null: false               |
| email              | string | null: false, unique: true |
| encrypted_password | string | null: false               |

### association

 - has_many :items
 - has_many :orders

## items

| Column   | Type       | Options     |
|----------|------------|-------------|
| title    | string     | null: false |
| text     | text       | null: false |
| price    | integer    | null: false |
| genre_id | integer    | null: false |
| user_id  | references | null: false |

### association

 - has_one :order
 extend ActiveHash::Associations::ActiveRecordExtensions
 - belongs_to_active_hash :genre
 - belongs_to :user
 - has_one_attached :image

## orders

| Column           | Type       | Options                   |
|------------------|------------|---------------------------|
| shipping_address | string     | null: false               |
| user_id          | references | null: false               |
| item_id          | references | null: false, unique: true |

### association

 - belongs_to :user
 - belongs_to :item