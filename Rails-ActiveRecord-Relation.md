## Eagerload with Limits

Can be achieved with a `merge` like so (works with Rails 5.0.x)

```ruby
# Item has_many :comments

query = Item.all.merge(Comment.limit(10)).includes(:comments)

# Produces
# SELECT  "items".* FROM "items" LIMIT ?  [["LIMIT", 10]]
# SELECT "comments".* FROM "comments" WHERE "comments"."item_id" IN (1, 2, 3, 4, 5, 6)

# will_paginate also works...

query = Item.all.merge(Comment.paginate(page: 1, per_page: 10)).includes(:comments)

# SELECT  "items".* FROM "items" LIMIT ? OFFSET ?  [["LIMIT", 10], ["OFFSET", 0]]
# SELECT "comments".* FROM "comments" WHERE "comments"."item_id" IN (1, 2, 3, 4, 5, 6)
```
