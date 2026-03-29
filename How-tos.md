Please find below the most important How-Tos regarding accessing HomeAssistant via your Cloudflare tunnel.

# Get a Domain name

If you do not already have a domain name, you get one from [Cloudflare Registrar][cloudflare-registrar],
[Namecheap][namecheap], [GoDaddy][godaddy] or any other registrar.
Depending on the provider and top level domain, costs may vary, so it is worth comparing prices.

**Note**: _Please be aware that domains from **Freenom** do not work anymore, so you have to chose / migrate to another registrar._

# Cloudflare

For general and latest information on Cloudflared, please revise the [official Cloudflare documentation][cloudflare-docs].

![Cloudflare Docs Picture][cloudflare-docs-picture]

## Creation of Account

Create a free Cloudflare account at [cloudflare.com][cloudflare] and follow
the tutorial [Getting started with Cloudflare][cloudflaretutorial].

Add your domain to Cloudflare and configure your registrar to use Cloudflare DNS Nameservers [(documentation)][cloudflare-connect].

## Securing access to Home Assistant

After your tunnel is setup and working, you may wish to add additional security
measures.

For example you could add a [WAF rule][waf-rule] in Cloudflare which blocks requests
outside your country.

You can also use Cloudflare Access to present an authentication page before users
are able to access Home Assistant, see the
[self-hosted applications][self-hosted-applications] docs.

**Note**: _Please be aware that mobile Home Assistant (companion) apps are not able to work with this setup._


# Local vs. remote managed tunnels

Check the following information if you are unsure which tunnel type to use
with this app (add-on).

In general you can use both tunnel types (remote or local) with this app (add-on).

If you like to configure your tunnel from within the app (add-on configuration page
and are happy with the given options, the local tunnel is what you are looking
for. Take a look at the [app (add-on) docs][add-on-docs], to see what
options can be used.

If you want to set up a more sophisticated tunnel with full flexibility and
maintain it from the Cloudflare Zero Trust Dashboard, you should go for the
remote managed tunnel. Have a look at this [how-to](#how-to-configure-remote-tunnels).

Keep in mind, when using remote tunnels, you will need to configure all hosts
(including Home Assistant) by yourself.

# How-To: Configure Remote Tunnel

Follow the next steps to create a Cloudflare Tunnel with the
Cloudflare Zero Trust Dashboard and connect the Cloudflared Home Assistant app (add-on)
to use this tunnel.

1. Open the [Cloudflare Dashboard][cloudflare-dashboard] and login. Navigare to `Protect & Connect - Zero Trust`
   ![Cloudflare Dashboard][screenshot_Cloudflare-Dash-Menu]
1. Navigate to `Connectors` in the `Networks` section menu and click `Create a tunnel`.
   ![Cloudflare Connectors][screenshot_Cloudflare-Dash-Connectors]
1. Select `Cloudflared` as tunnel type and name the tunnel (choose whatever you like) and hit save.
   ![Cloudflare Create a tunnel][screenshot_Cloudflare-Dash-Create_a_tunnel-1]
   ![Cloudflare Create a tunnel 2][screenshot_Cloudflare-Dash-Create_a_tunnel-2]
1. The tunnel will be created and a code snippet will be displayed. Extract the
   token out of the code and copy it somewhere safe, hit next. (Depending on your OS the
   picture will vary, also make sure to copy the whole token, not only the displayed stub)
   ![Cloudflare Configure][screenshot_Cloudflare-Dash-Configure]
1. Add your first `Published Application` to proxy through the tunnel.
1. The pictures below shows how to configure Home Assistant with default HA config.
   (HTTP = SSL disabled, default port 8123)
1. The corresponding DNS entry will be automatically added to your Cloudflare DNS
   Zone. If the entry already exists, you will see a corresponding error message.
   ![Cloudflare Route Traffic][screenshot_Cloudflare-Dash-Route-traffic]
1. The dashboard will show your newly created tunnel.
1. You can `Configure` more hosts (e.g. your NAS, Code Studio app (add-on), ...)
   or continue with the next step.
1. Open your Home Assistant instance and open the Cloudflared app (add-on) configuration
   page. Search for the `tunnel_token` field, named Cloudflare Tunnel Token.
1. Copy in your token from step 4 of this guide.
1. **All other configuration options will be ignored.**
   ![HA App Token Configuration][screenshot_HA-App-Token-Configuration]
1. Start the app (add-on) and check the logs.
1. If everything went well, you should be connected to your tunnel.
   ![HA App Logs][screenshot_HA-App-Logs]
1. Check the Cloudflare Zero Trust Dashboard again to see that your tunnel is
   connected.
1. You may add additional hosts from there. (Changes will be replicated to your
   tunnel without the need to restart the tunnel/app (add-on))
1. Make sure to adapt your Home Assistant [configuration.yaml][configuration.yaml]
   to allow proxying traffic from this app (add-on).

[add-on-docs]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/cloudflared/DOCS.md
[cloudflare]: https://www.cloudflare.com/
[cloudflare-connect]: https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/#update-your-nameservers
[cloudflare-docs]: https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/
[cloudflare-docs-picture]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/docs/images/10.png
[cloudflare-registrar]: https://www.cloudflare.com/en-us/products/registrar/
[cloudflare-dashboard]: https://dash.cloudflare.com/
[cloudflaretutorial]: https://support.cloudflare.com/hc/en-us/articles/360027989951-Getting-Started-with-Cloudflare
[configuration.yaml]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/cloudflared/DOCS.md#configurationyaml
[godaddy]: https://www.godaddy.com/
[namecheap]: https://www.namecheap.com/
[screenshot_Cloudflare-Dash-Configure]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/docs/images/Cloudflare-Dash-Configure.png
[screenshot_Cloudflare-Dash-Connectors]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/docs/images/Cloudflare-Dash-Connectors.png
[screenshot_Cloudflare-Dash-Create_a_tunnel-1]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/docs/images/Cloudflare-Dash-Create_a_tunnel-1.png
[screenshot_Cloudflare-Dash-Create_a_tunnel-2]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/docs/images/Cloudflare-Dash-Create_a_tunnel-2.png
[screenshot_Cloudflare-Dash-Menu]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/docs/images/Cloudflare-Dash-Menu.png
[screenshot_Cloudflare-Dash-Route-traffic]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/docs/images/Cloudflare-Dash-Route-traffic.png
[screenshot_HA-App-Logs]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/docs/images/8.png
[screenshot_HA-App-Token-Configuration]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/docs/images/7.png
[self-hosted-applications]: https://developers.cloudflare.com/cloudflare-one/applications/configure-apps/self-hosted-apps/
[step-1]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/docs/images/1.png
[step-2]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/docs/images/2.png
[step-3]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/docs/images/3.png
[step-4]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/docs/images/4.png
[step-5]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/docs/images/5.png
[step-6]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/docs/images/6.png
[waf-rule]: https://developers.cloudflare.com/waf/