**Drivers suportados:**

- `mail`
- `sendmail`
- `smtp`
- `sendgrid` (preset)
- `gmail` (preset)
- `amazon_ses` (preset)

Existem alguns [presets](https://github.com/doubleleft/dl-api/tree/master/api/app/core/mailer/presets) de configuração para SMTP, fazendo necessário somente a configuração de username/password dos serviços.


**Enviando emails**

```php
Mail::send(array(
  'body' => Module::template("Olá {{name}}")->compile(array("name" => "Joãozinho")),
  'subject' => "Assunto do email",
  'to' => "para@dominio.com",
  'from' => "de@dominio.com"
));
```

**SMTP de testes**

```bash
$ dl-api config:set mail.driver=gmail mail.username=dl.tools.sendmail@gmail.com mail.password=VU7SOy3ne0hz
```

**Configurando a aplicação via commandline**

    dl-api config:set mail.driver=sendgrid
    dl-api config:set mail.username=user@domain.com
    dl-api config:set mail.password=password123
