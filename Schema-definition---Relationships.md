## Syntax

**relation-type: string**

```yaml
books:
  relationships:
    belongs_to: author
```

**relation-type: array**

```yaml
books:
  relationships:
    belongs_to: 
      - author
      - publisher
```

## Examples

```yaml
authors:
  relationships:
    has_many:
      - posts

posts:
  relationships:
    belongs_to: authors

books:
  belongs_to: 
    - auths
    - author:
        collection: auth  # defaults to 'authors' collection
        foreign_key: # defaults to {related}_id (author_id)
        primary_key: # defaults to '_id'
        required: true # defaults to false, since our priority is to be as free as possible
        on_delete: restrict # 'restrict', 'cascade' or 'none' (defaults to 'none')
        on_update: cascade  # 'restrict', 'cascade' or 'none' (defaults to 'none')
```