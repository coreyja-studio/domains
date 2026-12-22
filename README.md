# domains

A small admin app for Corey's domains. It syncs the domain list and
nameservers from Porkbun on a cron, shows them to admins at `/domains`, and
redirects vanity hosts (e.g. `coreyja.tv`, `coreyja.blog`, `coreyja.fm`) to
their targets before any other routing. The redirect table lives in
`host_redirection` in `src/main.rs`.

## Running locally

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | Postgres connection string (required). Migrations run on startup. |
| `PORKBUN_API_KEY`, `PORKBUN_SECRET_API_KEY` | Porkbun API credentials, read by the refresh jobs. |
| `CRON_DISABLED` | Set to `true` to skip the hourly domain / daily nameserver refresh cron. |
| `AUTH_PRIVATE_KEY` | RSA private key (PEM) used to sign the login handshake with the identity provider. |
| `COREYJA_IDP_URL` | Identity provider base URL; defaults to `https://coreyja.com`. |
| `COOKIE_KEY` | Base64 cookie signing key; generated per process if unset. |
| `PORT` | HTTP port; defaults to `3000`. |

```sh
SQLX_OFFLINE=1 cargo build
CRON_DISABLED=true PORKBUN_API_KEY=FAKE PORKBUN_SECRET_API_KEY=FAKE cargo run
hurl hurl/*.hurl   # in another shell; this is what CI runs
```

After changing a `sqlx::query!`, run `cargo sqlx prepare` and commit `.sqlx/`.

**Toolchain note:** `sqlx` 0.7.4 (`sqlx-postgres`) no longer compiles on Rust
1.100+. It still builds with Rust 1.99.x. Until sqlx is bumped to 0.8, build
with `cargo +1.99.1 ...`.

## User Stories

- I should be able to buy a domain on Porkbun. Then go to the manager app, see the new domain and be able to redirect it to one of my other domains, or any arbitrary one from the dashboard.

- I should be able to see all the domains, and what nameservers they are using and all the current DNS settings.
