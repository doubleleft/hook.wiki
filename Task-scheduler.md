Task scheduler
===

1 - Crie a rota customizada para a tarefa:

```bash
dl-api generate:route get update_channels
```

Exemplo de rota customizada:
```php
/**
 * GET /update_channels
 */
$app->get('/update_channels', function() use ($app) {
	App::collection('posts')->whereIn('channel', array('facebook', 'instragram', 'twitter'))->orWhere('type', 'hashtags')->get()->each(function($channel) {
		$channel->touch();
	});
	$app->content = array('success' => true);
});
```

2 - Defina um `schedule` manualmente ou gere utilizando `dl-api generate:schedule`.

```yaml
# dl-ext/schedule.yaml
schedule:
  - task: update_channels
    schedule: hourly
```

3 - Faça o upload do schedule.

```bash
dl-api schedule:upload
```
