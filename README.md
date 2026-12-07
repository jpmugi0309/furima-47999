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
 - has_many :shipping_addresses
 - has_many :orders

## items

| Column             | Type       | Options     |
|--------------------|------------|-------------|
| title              | string     | null: false |
| explanation        | text       | null: false |
| price              | integer    | null: false |
| category_id        | integer    | null: false |
| condition_id       | integer    | null: false |
| shipping_payer_id  | integer    | null: false |
| shipping_origin_id | integer    | null: false |
| shipping_day_id    | integer    | null: false |
| user_id            | references | null: false |

### association

 - has_one :order
 - has_one :shipping_address
 - extend ActiveHash::Associations::ActiveRecordExtensions
 - belongs_to_active_hash :category
 - belongs_to_active_hash :condition
 - belongs_to_active_hash :shipping_payer
 - belongs_to_active_hash :shipping_origin
 - belongs_to_active_hash :shipping_day
 - belongs_to :user
 - has_one_attached :image

## shipping_addresses

| Column         | Type       | Options                   |
|----------------|------------|---------------------------|
| post_code      | string     | null: false               |
| municipalities | string     | null: false               |
| street_address | string     | null: false               |
| building_name  | string     |                           |
| phone_number   | string     | null: false               |
| prefecture_id  | integer    | null: false               |
| user_id        | references | null: false               |
| item_id        | references | null: false, unique: true |

### association

 - belongs_to :user
 - belongs_to :item
 - extend ActiveHash::Associations::ActiveRecordExtensions
 - belongs_to_active_hash :prefecture
 - has_one :order

## orders

| Column              | Type       | Options                   |
|---------------------|------------|---------------------------|
| user_id             | references | null: false               |
| item_id             | references | null: false, unique: true |
| shipping_address_id | references | null: false, unique: true |

### association

 - belongs_to :user
 - belongs_to :item
 - belongs_to :shipping_address