# Regras de WAF da zona `lucasgms.dev`

Cópia versionada das regras aplicadas na zona Cloudflare (plano Free). Valem
para a zona inteira, incluindo `entrenos.lucasgms.dev`.

- `waf-custom-rules.json`: fase `http_request_firewall_custom` (5/5 regras
  do plano Free). Bloqueia sondagens de segredos (`.env`, `.git`, `.aws`...),
  PHP/WordPress, user agents de scanners, portas fora de 80/443 e aplica
  managed challenge a navegadores headless e ASNs de cloud (bots verificados
  passam).
- `rate-limit-rules.json`: fase `http_ratelimit` (1/1). 60 req/10s por IP,
  sem contar `/_next/static/`, com bloqueio de 10s.

Bot Fight Mode também está ligado (Security → Bots).

## Aplicar

Requer um token com `Zone WAF: Edit` restrito à zona. O `PUT` substitui todas
as regras da fase, então edite o JSON aqui antes, não no painel.

```sh
API=https://api.cloudflare.com/client/v4
ZONE_ID=$(curl -s -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  "$API/zones?name=lucasgms.dev" | jq -r '.result[0].id')

curl -s -X PUT -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  -H 'Content-Type: application/json' \
  "$API/zones/$ZONE_ID/rulesets/phases/http_request_firewall_custom/entrypoint" \
  -d @infra/cloudflare/waf-custom-rules.json

curl -s -X PUT -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  -H 'Content-Type: application/json' \
  "$API/zones/$ZONE_ID/rulesets/phases/http_ratelimit/entrypoint" \
  -d @infra/cloudflare/rate-limit-rules.json
```
