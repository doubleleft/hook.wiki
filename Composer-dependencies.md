You're able to require any composer package into your project.

Edit `hook-ext/packages.yaml` and add the package name and version you need.
They'll be installed in the server after running `hook deploy`.

**Example: Captcha**

Add the external package into `hook-ext/packages.yaml`:

```yaml
# hook-ext/packages.yaml
gregwar/captcha: "dev-master"
```

Create a custom route to output captcha image::

```
$ hook generate:route catpcha
```

```php
<?php
// hook-ext/routes/get_catpcha.php
use Gregwar\Captcha\CaptchaBuilder;

/**
 * GET /captcha
 */
Router::get('/captcha', function() {
  $builder = new CaptchaBuilder;
  $builder->build();
  Response::header('Content-type', 'image/jpeg');
  return $builder->get(80);
});
```
