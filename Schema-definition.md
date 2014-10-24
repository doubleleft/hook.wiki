```
hook generate:schema books
```

**Example:**

```yaml
books:
  attributes:
    - name: name
      type: string
      required: true
    - name: price
      type: string
      index: true
    - name: discount
      type: decimal
    - name: stock
      type: text
    - name: description
      type: text
    - name: category
      type: text
    - name: isbn
      type: string
      unique: true
    - name: tag
      type: enum
      allowed: ['technology', 'science', 'it']
      default: 'science'
    - name: test
      type: decimal
      total: 10
      places: 5
      unique: ['tag', 'name']
```


Table of supported data-types:

| Data-type | Allowed attributes |
|----------|-------------|
| boolean | _none_ |
| date | _none_ |
| date_time | _none_ |
| time | _none_ |
| timestamp | _none_ |
| binary | _none_ |
| text | _none_ |
| medium_text | _none_ |
| long_text | _none_ |
| enum | allowed |
| char | length |
| string | length |
| float | total, places |
| double | total, places |
| decimal | total, places |
| integer | auto_increment, unsigned |
| big_integer | auto_increment, unsigned |
| medium_integer | auto_increment, unsigned |
| tiny_integer | auto_increment, unsigned |
| small_integer | auto_increment, unsigned |

**Relationships**

```yaml
authors:
  relationships:
    has_many:
      - posts

posts:
  relationships:
    belongs_to: authors
```