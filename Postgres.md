## Order

### Nulls first/Nulls Last

[https://www.postgresql.org/docs/9.6/queries-order.html](https://www.postgresql.org/docs/9.6/queries-order.html)

The NULLS FIRST and NULLS LAST options can be used to determine whether nulls appear before or after non-null values in the sort ordering. By default, null values sort as if larger than any non-null value; that is, NULLS FIRST is the default for DESC order, and NULLS LAST otherwise.

```sql
# Sort so null values come last
entry_vote_caches.score IS NULL, entry_vote_caches.score DESC
```