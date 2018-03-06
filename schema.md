Users
- username
- password_digest
- session_token
- current_total_balance

Friends Join Table
- user1_id
- user2_id

Groups
- group_owner_id

Group Join Table
- group_id
- group_member id

Bills
- total_bill_amount
- amount_originally_owed
- owed_by_user_id (which user owes money)

Payments
- bill_id
- paying_user_id
- payment_amount