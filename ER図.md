# 編集日 : 2023/09/11

```mermaid
erDiagram
companies ||--|{ employees : "has many"
companies ||--|{ orders : "has many"
flower_shops ||--|{ companies : "has many"
flower_shops ||--|{ menus : "has many"
flower_shops ||--|{ orders : "has many"
employees ||--|| managers : "has one"
employees ||--|{ order_details : "has many"
menus ||--|{ order_details : "has many"
orders ||--|{ order_details : "has many"

companies {
bigint id
string email
string encrypted_password
string reset_password_token
datetime reset_password_sent_at
datetime remember_created_at
string confirmation_token
datetime confirmed_at
datetime confirmation_sent_at
string unconfirmed_email
string name
string address
datetime created_at
datetime updated_at
bigint flower_shop_id
}

employees {
bigint id
string name
string sex
string address
string phone_number
text message
bigint company_id
datetime created_at
datetime updated_at
date joined_at
date birthday
datetime discarded_at
}

flower_shops {
bigint id
string name
string email
datetime created_at
datetime updated_at
}

managers {
bigint id
bigint employee_id
string email
boolean is_president
datetime created_at
datetime updated_at
}

menus {
bigint id
string name
integer price
bigint flower_shop_id
datetime created_at
datetime updated_at
integer season
}

order_details {
bigint id
bigint order_id
bigint employee_id
integer deliver_to
bigint menu_id
datetime created_at
datetime updated_at
datetime discarded_at
}

orders {
bigint id
bigint company_id
bigint flower_shop_id
integer total_amount
datetime ordered_at
datetime created_at
datetime updated_at
}
```