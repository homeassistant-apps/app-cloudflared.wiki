Please find below the most important How-Tos regarding accessing HomeAssistant via your Cloudflare tunnel.

# Get a Domain name

If you do not already have a domain name, you get one from [Cloudflare Registrar][cloudflare-registrar],
[Namecheap][namecheap], [GoDaddy][godaddy] or any other registrar.

**Note**: _Please be aware that domains from **Freenom** do not work anymore, so you have to chose / migrate to another registrar._

# Cloudflare

For general and latest information on Cloudflared, please revise the [official Cloudflare documentation][cloudflare-docs].

![Cloudflare Docs Picture][cloudflare-docs-picture]

## Creation of Account

Create a free Cloudflare account at [cloudflare.com][cloudflare] and follow
the tutorial [Getting started with Cloudflare][cloudflaretutorial].

## Securing access to your Cloudflare account

The add-on downloads after authentication a `cert.pem` file to authenticate
your instance of cloudflared against your Cloudflare account.
You can not revoke access to this file from your Cloudflare account!
The [issue][cloudflare-issue] still persists.

Workaround:

1. Create a new Cloudflare account and invite it to your Cloudflare account
   that manages your domain:\
   `Cloudflare Dashboard -> Manage Account -> Members -> Invite Member`
1. Instead of using your primary account to authenticate the tunnel,
   use your secondary account.

If your `cert.pem` file is compromised, you can revoke your
secondary account from your primary account.

## Securing access to Home Assistant

After your tunnel is setup and working, you may wish to add additional security
measures.

For example you could add a [WAF rule][waf-rule] in Cloudflare which blocks requests
outside your country.

You can also use Cloudflare Access to present an authentication page before users
are able to access Home Assistant, see the
[self-hosted applications][self-hosted-applications] docs.

## Local vs. remote managed tunnels

Check the following information if you are unsure which tunnel type to use
with this add-on.

In general you can use both tunnel types (remote or local) with this add-on.

If you like to configure your tunnel from within the add-on configuration page
and are happy with the given options, the local tunnel is what you are looking
for. Take a look at the [add-on docs][add-on-docs], to see what
options can be used.

If you want to set up a more sophisticated tunnel with full flexibility and
maintain it from the Cloudflare Zero Trust Dashboard, you should go for the
remote managed tunnel. Have a look at this [how-to](#how-to-configure-remote-tunnels).

Keep in mind, when using remote tunnels, you will need to configure all hosts
(including Home Assistant) by yourself.

## How to configure remote tunnels

Follow the next steps to create a Cloudflare Tunnel with the
Cloudflare Zero Trust Dashboard and connect the Cloudflared Home Assistant add-on
to use this tunnel.

1. Open the [Cloudflare Zero Trust Dashboard][cloudflare-zero-trust-dashboard]
   and login.
1. Search for the `Tunnels` section in the `Access` menu and create a new tunnel.
   ![Step 1][step-1]
1. Name the tunnel (choose whatever you like) and hit save.
   ![Step 2][step-2]
1. The tunnel will be created and a code snippet will be displayed. Extract the
   token out of the code and copy it somewhere safe. (Depending on your OS the
   picture will vary)
   ![Step 3][step-3]
1. Add your first `Public Hostname` to proxy through the tunnel.
1. The pictures below shows how to configure Home Assistant with default HA config.
   (HTTP = SSL disabled, default port 8123)
1. The corresponding DNS entry will be automatically added to your Cloudflare DNS
   Zone. If the entry is already exists, you will
   see a corresponding error message.
   ![Step 4][step-4]
1. The dashboard will show your newly created tunnel.
1. You can `Configure` more hosts (e.g. your NAS, Code Studio add-on, ...)
   or continue with the next step.
   ![Step 5][step-5]
1. Open your Home Assistant instance and open the Cloudflared add-on configuration
   page. Search for the `tunnel_token` field, named Cloudflare Tunnel Token.
   ![Step 6][step-6]
1. Copy in your token from step 4 of this guide.
1. **All other configuration options will be ignored.**
   ![Step 7][step-7]
1. Start the add-on and check the logs.
1. If everything went well, you should be connected to your tunnel.
   ![Step 8][step-8]
1. Check the Cloudflare Zero Trust Dashboard again to see that your tunnel is
   connected.
1. You may add additional hosts from there. (Changes will be replicated to your
   tunnel without the need to restart the tunnel/add-on)
   ![Step 9][step-9]
1. Make sure to adapt your Home Assistant [configuration.yaml][configuration.yaml]
   to allow proxying traffic from this add-on.

[add-on-docs]: https://github.com/brenner-tobias/addon-cloudflared/blob/main/cloudflared/DOCS.md
[cloudflare]: https://www.cloudflare.com/
[cloudflare-docs]: https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/configuration/
[cloudflare-docs-picture]: https://github.com/brenner-tobias/addon-cloudflared/blob/main/docs/images/10.png
[cloudflare-issue]: https://github.com/cloudflare/cloudflared/issues/93
[cloudflare-registrar]: https://www.cloudflare.com/en-gb/products/registrar/
[cloudflare-zero-trust-dashboard]: https://one.dash.cloudflare.com/
[cloudflaretutorial]: https://support.cloudflare.com/hc/en-us/articles/360027989951-Getting-Started-with-Cloudflare
[configuration.yaml]: https://github.com/brenner-tobias/addon-cloudflared/blob/main/cloudflared/DOCS.md#configurationyaml
[domainarticle]: https://www.linkedin.com/pulse/what-do-domain-name-how-get-one-free-tobias-brenner?trk=public_post-content_share-article
[godaddy]: https://www.godaddy.com/
[namecheap]: https://www.namecheap.com/
[self-hosted-applications]: https://developers.cloudflare.com/cloudflare-one/applications/configure-apps/self-hosted-apps/
[step-1]: https://github.com/brenner-tobias/addon-cloudflared/blob/main/docs/images/1.png
[step-2]: https://github.com/brenner-tobias/addon-cloudflared/blob/main/docs/images/2.png
[step-3]: https://github.com/brenner-tobias/addon-cloudflared/blob/main/docs/images/3.png
[step-4]: https://github.com/brenner-tobias/addon-cloudflared/blob/main/docs/images/4.png
[step-5]: https://github.com/brenner-tobias/addon-cloudflared/blob/main/docs/images/5.png
[step-6]: https://github.com/brenner-tobias/addon-cloudflared/blob/main/docs/images/6.png
[step-7]: https://github.com/brenner-tobias/addon-cloudflared/blob/main/docs/images/7.png
[step-8]: https://github.com/brenner-tobias/addon-cloudflared/blob/main/docs/images/8.png
[step-9]: https://github.com/brenner-tobias/addon-cloudflared/blob/main/docs/images/9.png
[waf-rule]: https://developers.cloudflare.com/waf/