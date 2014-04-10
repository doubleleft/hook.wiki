Seeding is the easiest way to populate your default application's data.

To generate a collection seed file, run `generate:seed {collection_name}` from
commandline.

```bash
dl-api generate:seed awesome_collection
```

It will create a seed template at `dl-ext/seeds/awesome_collection.yml`. You may
customize it for your particular setup.

The seed file consists on two different keys:
- `truncate` - Boolean - delete all your previous data if true. (optional)
- `data` - Array - list of keys and values to be inserted into the database.

```yaml
#
# Seed for awesome_collection
#
truncate: true
data:
  - name: one
  - name: two
```

See the [YAML reference](http://www.yaml.org/start.html) if you are not familiar
with the syntax.

Let's really seed it into our database:

```bash
$ dl-api db:seed
...
Truncating 'awesome_collection'...
Seeding 'awesome_collection': 100%
Done.
```

You can open up the console from commandline to check the collection's data:

```bash
$ dl-api console
dl-api: javascript> dl.collection('awesome_collection').then()
┌─────┬───────┐
│ _id │ name  │
├─────┼───────┤
│ '1' │ 'one' │
├─────┼───────┤
│ '2' │ 'two' │
└─────┴───────┘
```
