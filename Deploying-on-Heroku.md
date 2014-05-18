To deploy on Heroku, it's only necessary to upload `/api/` directory that's in
dl-api repository.

```bash
git clone git@github.com:doubleleft/dl-api.git ./dl-api-temp
mv ./dl-api-temp/api ./dl-api-heroku
rm -R ./dl-api-temp
cd dl-api-heroku
```

Create an heroku app using a custom buildpack. (Thanks to [@CHH](https://github.com/CHH))

```bash
heroku create myapp --buildpack https://github.com/CHH/heroku-buildpack-php
```

Configure git remote to heroku endpoint.

```bash
git remote add origin git@heroku.com:myapp.git
git push origin master
```

The buildpack will install nginx, php, php-fpm, and run `composer install`
automatically. When it finishes it's already possible to hack on using
http://myapp.herokuapp.com as your dl-api endpoint.

By default dl-api uses SQLite. You can pick any database add-on available on
Heroku to use, such as [cleardb](https://addons.heroku.com/cleardb) (MySQL).
Let's do this:

```bash
heroku addons:add cleardb
```

Run `heroku config` and check out the `CLEARDB_DATABASE_URL` variable. Let's
extract database variables from there and edit our `app/config/database.php`
file.

```php
<?php
// app/config/database.php
return array(
	'mysql' => array(
		'driver'   => 'mysql',
		'host'     => 'us-cdbr-east-04.cleardb.net',
		'username' => 'b2fe300440300f',
		'password' => 'a7440e49',
		'database' => 'heroku_b4270320d92f20f',
		'collation' => 'utf8_general_ci',
		'charset' => 'utf8'
	)
);
```

Push it again, and you are ready to go.

Live demo: [http://dl-api.herokuapp.com/](http://dl-api.herokuapp.com/)
