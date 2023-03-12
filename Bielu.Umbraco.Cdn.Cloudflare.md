This package is integration for cdn refresher for Umbraco, cdn settings are as following:
```
  "bielu": {
    "cdn": {
      "cloudflare": {
        "enabled": true,
        "token": "token"
      }
    }
  },
```
to enable integration please add this code 
```
.AddBieluUmbracoCdnForCloudflare()
```
to your startup.cs after .AddComposers()