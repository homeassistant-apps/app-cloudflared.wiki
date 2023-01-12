To use this add-on, you need a domain name that is using Cloudflare for its
DNS entries.

## Domain name

If you do not already have a domain name, get one. You can get one at
[Freenom][freenom] following [this article][domainarticle].

## Cloudflare

Create a free Cloudflare account at [cloudflare.com][cloudflare] and follow
the tutorial [Getting started with Cloudflare][cloudflaretutorial].

### Securing access to your Cloudflare account

The add-on downloads after authentication a `cert.pem` file to authenticate
your instance of cloudflared against your Cloudflare account.
You can not revoke access to this file from your Cloudflare account!
The [issue](https://github.com/cloudflare/cloudflared/issues/93)
still persists.

Workaround:

1. Create a new Cloudflare account and invite it to your Cloudflare account
   that manages your domain:\
   `Cloudflare Dashboard -> Manage Account -> Members -> Invite Member`
1. Instead of using your primary account to authenticate the tunnel,
   use your secondary account.

If your `cert.pem` file is compromised, you can revoke your
secondary account from your primary account.