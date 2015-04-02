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
$stuff = App::collection('stuff')->where("_id" => 1)->update(["foo" => "bar"]);
```


### Continue here...
Read more: [http://laravel.com/docs/queries](http://laravel.com/docs/queries)
(Generally you're good by replacing `DB::table` to `App::collection` on Query
Builder examples.)
