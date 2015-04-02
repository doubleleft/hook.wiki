hook uses Laravel's Eloquent under the hood, so the way to build queries is
the same. The only difference on hook is that you need a Collection reference
to start querying.

## Creating

Example of creating a Collection item:

```php
$stuff = App::collection('stuff')->create(["foo" => "bar"]);
```

## Reading

Example retrieving a Collection reference:

```php
$stuff = App::collection('stuff');
```

Example of query:

```php
App::collection('stuff')
  ->where('name', '=', 'John')
  ->orWhere(function($query)
  {
      $query->where('votes', '>', 100)
            ->where('title', '<>', 'Admin');
  })
  ->get();
```

## Updating

```php
// update all items matching a filter.
// in this example "$items_updated" will receive the number of entries that has been updated.
$items_updated = App::collection('stuff')->where("prop_count" => 1)->update(["foo" => "bar"]);

// or update by _id
$items_updated = App::collection('stuff')->find(1)->update(["foo" => "bar"]);
```

## Deleting

```php
// remove all items matching a filter
$items_removed = App::collection('stuff')->where("votes", '<', 100)->remove();

// remove item by _id.
// in this example, the "stuff" item with _id=42 will be removed from the database.
App::collection('stuff')->remove(42);
```

## Continue here...
Read more: [http://laravel.com/docs/queries](http://laravel.com/docs/queries)
(Generally you're good by replacing `DB::table` to `App::collection` on Query
Builder examples.)
