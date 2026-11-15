# Deploying gaalpos.dev

The site is plain static files (`index.html`, `favicon.svg`, `icons/`, `CNAME`), served by GitHub Pages like prodify.gaalpos.dev and wasabi.gaalpos.dev.

## 1. GitHub

1. Create a public repo, e.g. `Gaalpos/gaalpos-dev`, and push this folder to `main`.
2. Repo → Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. Custom domain: `gaalpos.dev` (the `CNAME` file already says so).
4. Once the DNS check passes, tick **Enforce HTTPS**.

## 2. Porkbun DNS (gaalpos.dev → DNS records)

First delete Porkbun's default parking records if they're still there: the `ALIAS` on the root pointing to `pixie.porkbun.com` and the wildcard `CNAME *.gaalpos.dev`. Keep the existing `prodify` and `wasabi` CNAMEs.

| Type  | Host (leave blank = root) | Answer                 | TTL |
| ----- | ------------------------- | ---------------------- | --- |
| A     | *(blank)*                 | `185.199.108.153`      | 600 |
| A     | *(blank)*                 | `185.199.109.153`      | 600 |
| A     | *(blank)*                 | `185.199.110.153`      | 600 |
| A     | *(blank)*                 | `185.199.111.153`      | 600 |
| AAAA  | *(blank)*                 | `2606:50c0:8000::153`  | 600 |
| AAAA  | *(blank)*                 | `2606:50c0:8001::153`  | 600 |
| AAAA  | *(blank)*                 | `2606:50c0:8002::153`  | 600 |
| AAAA  | *(blank)*                 | `2606:50c0:8003::153`  | 600 |
| CNAME | `www`                     | `gaalpos.github.io`    | 600 |

Already in place (leave as they are):

| Type  | Host      | Answer              |
| ----- | --------- | ------------------- |
| CNAME | `prodify` | `gaalpos.github.io` |
| CNAME | `wasabi`  | `gaalpos.github.io` |

`.dev` is HTTPS-only (HSTS preloaded), so the site won't open until GitHub has issued the certificate — usually a few minutes to an hour after DNS resolves.

## 3. Check

```bash
dig +short gaalpos.dev A
```

Should list the four `185.199.x.153` addresses.
