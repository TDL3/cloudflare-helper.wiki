Full `config.yml` file

```yaml
cloudflare:
  bearer_token:        # This is the token cloudflare given you
  zone_id:             # You can find this on your domain's overview page
  dns_id:              # Optional, you can put one here
  domain_name:         # Domain name which you want to update IP for

# Optional
log:
  level: "debug"       # debug, info, warn, error
  encoding: "console"  # console or json
```