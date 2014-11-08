Remember to deploy your application with the following command to apply any
change.

```
hook deploy
```

**Supported drivers:**

- `mail`
- `sendmail`
- `smtp`
- `sendgrid` ([preset](https://github.com/doubleleft/hook/tree/master/src/Mailer/presets/sendgrid.php))
- `gmail` ([preset](https://github.com/doubleleft/hook/tree/master/src/Mailer/presets/gmail.php))
- `amazon_ses` ([preset](https://github.com/doubleleft/hook/tree/master/src/Mailer/presets/amazon_ses.php))

**Example:**

    hook config:set mail.driver=sendgrid
    hook config:set mail.username=user@domain.com
    hook config:set mail.password=password123

This will generate a YAML file with the following configurations:

```yaml
mail:
  driver: sendgrid
  userame: user@domain.com
  password: password123
```