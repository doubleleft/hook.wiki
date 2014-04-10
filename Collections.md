Collections are the only way to persist data into the database. There is no
limit of number of collections, or number of rows in collections. They are
created on-the-fly when you need to store data into it.

Data-types
---

Pending: [https://github.com/doubleleft/dl-api/issues/20](https://github.com/doubleleft/dl-api/issues/20)

How it works?
---

Under the hood, when you're using a SQL database, raw CREATE/ALTER tables will
run when it's necessary. For NoSQL databases, it's a built-in feature - it just
works.
