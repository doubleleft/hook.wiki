Remember to deploy your application with the following command to apply any
change.

```
hook deploy
```

**Available storage providers:**

- Filesystem (default, for single instance deploy)
- [Windows Azure](#windows-azure)
- [Amazon AWS](#amazon-aws)
- [Dropbox](#dropbox)

### Windows Azure

Windows Azure Blob Storage config:

```yaml
storage:
  provider: windows_azure
  account: account_name
  key: secret_key_here
  container: uploads # optional
```

Add to your `hook-ext/packages.yaml`:

```yaml
microsoft/windowsazure: 0.4.0
pear-pear.php.net/mail_mime: "*"
pear-pear.php.net/http_request2: "*"
pear-pear.php.net/mail_mimedecode: "*"
```

### Amazon AWS

Amazon Web Services - Simple Storage Service config:

```yaml
storage:
  provider: amazon_aws
  key: YOUR_AWS_KEY
  secret: YOUR_AWS_SECRET
  bucket: uploads
```

Add to your `hook-ext/packages.yaml`:

```yaml
aws/aws-php-sdk: 2.7.*
```

### Dropbox

1. Create an [Dropbox API App](https://www.dropbox.com/developers/apps/create), with "Files and Datastores".
2. Generate your OAuth 2 access token.

```yaml
storage:
  provider: dropbox
  access_token: YOUR_ACCESS_TOKEN
```

Add to your `hook-ext/packages.yaml`:

```yaml
dropbox/dropbox-sdk: 1.1.*
```
