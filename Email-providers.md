You can change your email service provider at any time be editing your `hook-ext/config.yaml`'s `mail` section.

**Supported drivers:**

- `mail` (default)
- `sendmail`
- `smtp`
- `sendgrid` ([preset](https://github.com/doubleleft/hook/tree/master/src/Mailer/presets/sendgrid.php))
- `gmail` ([preset](https://github.com/doubleleft/hook/tree/master/src/Mailer/presets/gmail.php))
- `amazon_ses` ([preset](https://github.com/doubleleft/hook/tree/master/src/Mailer/presets/amazon_ses.php))

**Example with SMTP:**

```yaml
# hook-ext/config.yaml

mail:
  driver: 'smtp'
  host: 'smtp.gmail.com'
  port: 465
  encryption: 'ssl'
  username: 'your-email@gmail.com'
  password: 'your-password'
```

**Example with `amazon_ses` preset:**

```yaml
# hook-ext/config.yaml

mail:
  driver: amazon_ses
  userame: user@domain.com
  password: password123
```

Remember to deploy your application with the following command to apply any
change.

```
hook deploy
```

**Related content:**
- [Sending mails](https://github.com/doubleleft/hook/wiki/Sending-mails)