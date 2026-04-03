FROM arm64v8/caddy:2.11-builder AS builder

RUN xcaddy build \
    --with github.com/mholt/caddy-ratelimit \
    --with github.com/caddyserver/cache-handler \
    --with github.com/darkweak/storages/redis/caddy \
    --with github.com/hslatman/caddy-crowdsec-bouncer \
    --with github.com/caddy-dns/cloudflare

FROM arm64v8/caddy:2-alpine

COPY --from=builder /usr/bin/caddy /usr/bin/caddy
