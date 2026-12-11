# ACL do Tailscale como codigo

- `policy.hujson`: a politica do tailnet. Edite aqui, abra um PR, e o merge na `main` aplica.
- `.github/workflows/tailscale.yml`, job `acl` (o mesmo arquivo tem o job `deploy`, do CD): no merge na `main`, o `tailscale/gitops-acl-action@v1` valida, roda a secao `tests` e so entao aplica. Nao ha teste em PR (o environment `production` so aceita a `main`).
- A secao `tests` garante que o runner do CD (`tag:github`) so alcanca o Gateway `192.168.1.254` nas portas `443` (HTTPRoutes) e `6379` (TCPRoute do Redis). O repositorio e publico; o IP e da LAN domestica.

## Configuracao (uma vez, no console do Tailscale)

Uma credencial so, a mesma do CD: **Settings, Trust credentials**, abra a credencial OIDC (Issuer GitHub, Subject
`repo:guilhermelinosp@121059870/templates@1214325533:environment:production`) e garanta os escopos **`auth_keys`** (tag `tag:github`)
e **`policy_file`**. Cadastre a variable `TS_TAILNET` (`-` usa o tailnet da propria credencial) neste repositorio; `TS_CLIENT_ID` e
`TS_AUDIENCE` ja existem. Opcional: **Policy file management**, ative **Prevent edits in the admin console**.

Troca consciente: a credencial unica pode entrar na rede e editar a ACL; o que protege e a regra de branch da `main` e o environment.

## Testar Redis ou Alloy a partir da esteira
O runner (`tag:github`, via OIDC do ambiente `production` do repositorio `templates`) alcanca o Gateway `192.168.1.254`:
- **HTTPRoute (ex.: Alloy, OTLP/HTTP):** aponte o hostname para o VIP e use HTTPS normal.
  ```yaml
  - run: echo "192.168.1.254 alloy.hellnet.com.br" | sudo tee -a /etc/hosts
  - run: curl -fsS -X POST -H "Content-Type: application/x-protobuf" https://alloy.hellnet.com.br/v1/metrics   # 200 = recebeu
  ```
- **TCPRoute (Redis):** conecte direto no VIP, porta 6379, com a senha do secret `redis-auth` (guarde-a como secret do GitHub; nunca no log).
  ```yaml
  - run: redis-cli -h 192.168.1.254 -p 6379 -a "$REDIS_PASSWORD" --no-auth-warning ping   # PONG
    env: { REDIS_PASSWORD: ${{ secrets.REDIS_PASSWORD }} }
  ```
Outras portas TCP (Postgres, MinIO, Kafka etc.) continuam bloqueadas; para liberar uma, acrescente a porta em `ip` no grant do `tag:github` e um `accept` em `tests`.
