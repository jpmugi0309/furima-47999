# テーブル設計

## users

| Column             | Type    | Options                   |
|--------------------|---------|---------------------------|
| nickname           | string  | null: false               |
| email              | string  | null: false, unique: true |
| encrypted_password | string  | null: false               |
| last_name          | string  | null: false               |
| first_name         | string  | null: false               |
| last_name_kana     | string  | null: false               |
| first_name_kana    | string  | null: false               |
| date_of_birth      | date    | null: false               |

### association

 - has_many :items
 - has_many :orders

## items

| Column            | Type       | Options     |
|-------------------|------------|-------------|
| title             | string     | null: false |
| explanation       | text       | null: false |
| price             | integer    | null: false |
| category_id       | integer    | null: false |
| condition_id      | integer    | null: false |
| shipping_payer_id | integer    | null: false |
| prefecture_id     | integer    | null: false |
| shipping_day_id   | integer    | null: false |
| user_id           | references | null: false |

### association

 - has_one :order
 - extend ActiveHash::Associations::ActiveRecordExtensions
 - belongs_to_active_hash :category
 - belongs_to_active_hash :condition
 - belongs_to_active_hash :shipping_payer
 - belongs_to_active_hash :prefecture
 - belongs_to_active_hash :shipping_day
 - belongs_to :user
 - has_one_attached :image

## orders

| Column              | Type       | Options                   |
|---------------------|------------|---------------------------|
| user_id             | references | null: false               |
| item_id             | references | null: false, unique: true |

### association

 - has_one :shipping_address
 - belongs_to :user
 - belongs_to :item

## shipping_addresses

| Column         | Type       | Options                   |
|----------------|------------|---------------------------|
| post_code      | string     | null: false               |
| municipalities | string     | null: false               |
| street_address | string     | null: false               |
| building_name  | string     |                           |
| phone_number   | string     | null: false               |
| prefecture_id  | integer    | null: false               |
| order_id       | references | null: false, unique: true |

### association

 - extend ActiveHash::Associations::ActiveRecordExtensions
 - belongs_to_active_hash :prefecture
 - belongs_to :order
