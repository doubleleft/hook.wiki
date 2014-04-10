When extending back-end code, it's possible to use any of the core dependencies.
Read the [API documentation](http://doubleleft.github.io/dl-api/) for details.

***

Events
---

Observers can listen to collection item events, such as `creating`, `created`,
`updating`, `updated`, `saving`, `saved`, `deleting` and `deleted`.

You may cancel any `*ing` event by returning false, or throwing an exception.

To demonstrate with a real-world example, let's customize our
[auth](Authentication) Collection to allow only specific domain members to
register in.

```bash
$ dl-api generate:observer auth
Observer created at 'dl-ext/observers/auth.php'.
```

```php
<?php
/**
 * Custom observer for: auth
 */

class Auth {
	public function creating($model) {
		if (strpos($model->email, '@doubleleft.com') === false) {
			throw new Exception("Only doubleleft.com members can register here.");
		}
	}
}
```

Let's upload the module and test what happens.

```bash
$ dl-api module:upload
Uploading: 'dl-ext/observers/auth.php'
```

```
$ dl-api console
dl-api: javascript> dl.auth.authenticate('email', {email: "endel.dreyer@gmail.com", password: "123"})
Error: Only doubleleft.com members can register here.

dl-api: javascript> dl.auth.authenticate('email', {email: "edreyer@doubleleft.com", password: "123"})
{ email: 'edreyer@doubleleft.com',
  updated_at: 1397149349,
  created_at: 1397149349,
  }
```

Custom collection item's response
---

It's possible to change the default JSON response of each collection item by
overriding the observer `toArray` method. Example:

```bash
$ dl-api generate:observer posts
Observer created at 'dl-ext/observers/posts.php'.
```

```php
<?php
/**
 * Custom observer for: posts
 */

class Posts {
	public function toArray($model, $array) {
		if ($model->expired) {
			return array('name' => "This item was expired.");
		} else {
			return $array;
		}
	}
}
```

Let's upload the module and test what happens.

```bash
$ dl-api module:upload
Uploading: 'dl-ext/observers/posts.php'
```

```
$ dl-api console

dl-api: javascript> dl.collection('posts').create({title: "Hello", expired: false})
{ title: 'Hello',
  expired: false,
  app_id: '36',
  updated_at: 1397150195,
  created_at: 1397150195,
  _id: 1380 }

dl-api: javascript> dl.collection('posts').create({title: "World", expired: true})
{ name: 'This item was expired.' }

dl-api: javascript> dl.collection('posts').then()
┌──────────────────────────┬─────────┬─────────┐
│ _id                      │ title   │ expired │
├──────────────────────────┼─────────┼─────────┤
│ '1380'                   │ 'Hello' │ '0'     │
├──────────────────────────┼─────────┼─────────┤
│ 'This item was expired.'
└──────────────────────────┴─────────┴─────────┘
```

Note that every time the JSON should be retrieved, the toArray method is called.
Even when you're creating the record.
