# Readeck for LazyCat MicroServer

Automated LazyCat LPK v2 packaging for [Readeck](https://codeberg.org/readeck/readeck) (`codeberg.org/readeck/readeck`).

- **Package ID**: `com.cursorzz.readeck`
- **Authentication**: Uses LazyCat runtime OIDC variables (`${LAZYCAT_APP_DOMAIN}`, `${LAZYCAT_BOX_DOMAIN}`, `${LAZYCAT_AUTH_OIDC_CLIENT_ID}`, `${LAZYCAT_AUTH_OIDC_CLIENT_SECRET}`) — no hardcoded personal domains or secrets.
- **Automation**: Daily scheduled check via [`ca-x/lazycat-github-action@v1`](https://github.com/ca-x/lazycat-github-action)
