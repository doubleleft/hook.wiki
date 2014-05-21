### Basic API Key Auth

Basic dl-api authentication requires an App ID and an App Key.

Most dl-api SDKs use HTTP-Headers **X-App-Id** and **X-App-Key**, however, it is possible to send authentication info as URL variables:

`https://dl-api.ddll.co/collection/users?X-App-Id=...&X-App-Key=...`