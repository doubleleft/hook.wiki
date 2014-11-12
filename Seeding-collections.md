Seeding is the easiest way to populate your default application's data.

To generate a collection seed file, run `generate:seed {collection_name}` from
commandline.

```bash
hook generate:seed books
```

It will create a seed template at `hook-ext/seeds/books.yml`. You may
customize it for your particular setup.

The seed file consists on two different keys:
- `truncate` - Boolean - delete all your previous data if true. (optional)
- `data` - Array - list of keys and values to be inserted into the database.

```yaml
#
# Seed for books
#
truncate: true
data:
  - name: Programming PHP
    isbn: 1449392776
  - name: JavaScript: The Good Parts
    isbn: 0596517742
```

See the [YAML reference](http://www.yaml.org/start.html) if you are not familiar
with the syntax.

Let's really seed it into our database:

```bash
$ hook db:seed
...
Truncating 'books'...
Seeding 'books': 100%
Done.
```

You can open up the console from commandline to check the collection's data:

```bash
$ hook console
hook: javascript> hook.collection('books').then()
┌─────┬──────────────────────────────┬──────────────┐
│ _id │ name                         │ isbn         │
├─────┼──────────────────────────────┼──────────────┤
│ '1' │ 'Programming PHP'            │ '1449392776' │
├─────┼──────────────────────────────┼──────────────┤
│ '2' │ 'JavaScript: The Good Parts' │ '12230626'   │
└─────┴──────────────────────────────┴──────────────┘
```
