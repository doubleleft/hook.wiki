### Basic API Key Auth

Basic Hook authentication requires an App ID and an App Key.

Most Hook SDKs use HTTP-Headers **X-App-Id** and **X-App-Key**, however, it is possible to send authentication info as URL variables:

`https://hook.ddll.co/collection/users?X-App-Id=...&X-App-Key=...`