In this page you can find the most common problems users reported and respecting solutions for them.

# 400: Bad Request error

Home Assistant answers with _400: Bad Request_ if it does not trust the app as a reverse proxy.
Its log then shows one of these errors:

- `A request from a reverse proxy was received from 172.30.33.x, but your HTTP integration is not set-up for reverse proxies`: _Trust X-Forwarded-For_ is turned off.
- `Received X-Forwarded-For header from an untrusted proxy 172.30.33.x` (or `fd0c:ac1e:2100::x`): this address is missing from the trusted proxies.

To fix this, add the [trusted proxy setting][trusted-proxy-setting].
Since Home Assistant 2026.8, go to _Settings_ > _System_ > _Network_ and find the _HTTP server_ section. Under _Reverse proxy_:

1. Turn on _Trust X-Forwarded-For_.
2. Add `172.30.33.0/24` and `fd0c:ac1e:2100::/48` to _Trusted proxies_ as two separate entries.
3. Select _Save_, then _Save and restart_.

On older Home Assistant versions, add this to your `configuration.yaml` and restart Home Assistant:

```yaml
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 172.30.33.0/24
    - fd0c:ac1e:2100::/48
```

There is no need to adapt these networks.
They belong to the internal network of the Home Assistant Supervisor and are the same on every installation.
Since Supervisor 2026.04, this network uses IPv6 as well as IPv4.
Requests come from the app's IPv6 address if a service is reached over IPv6, for example a hostname in a remotely managed tunnel that only resolves to an IPv6 address.
That is why the IPv6 entry is needed.

If the address in the error is in neither network, for example with non-standard setups like Proxmox, add that address as well.

# 404: Not found

Check that the value of the apps's configuration property _External Home Assistant Hostname_ matches the fully qualified domain name (FQDN) registered in Cloudflare DNS for Home Assistant.

For example, if the app has registered the DNS CNAME record `homeassistant` in the zone `mydomain.tld`, than _External Home Assistant Hostname_ must be set to `homeassistant.mydomain.tld`. Otherwise the app won't be able to correctly forward requests to a Home Assistant and you'll get _HTTP 404: Not found_ when accessing `homeassistant.mydomain.tld`.

# Webhook failed with the status code 503 while updating location

Cloudflare use heuritstic-based rules to reject bots and web-site attacts.
Sometimes this results in false positives, rejects legitimate Companion App traffic breaking some app features.

In this particular case a fresh Cloudflare account without any configured firewall rules
(which means - allow all) has rejected some requests, while allowing most of them to pass through.
Cloudflare Security / Events section in that case is empty.

In _Companion App / Event Log_ following messages were observed:

```
Network Request: Webhook failed with the status code 503
```

Device tracking and automation rules like _iPhone left home zone_ were  disfunctional, because device updates were blocked by Cloudflare.

If you download logs over _Companion App / Debugging_ you will see the following failed requests:
```
2023-01-06 14:39:37.478 [Info] [main] [ClientEventStore.swift:8] ClientEventStore > networkRequest: Webhook failed with status code 503 [:]
2023-01-06 14:39:37.482 [Error] [main] [WebhookManager.swift:633] urlSession(_:task:didCompleteWithError:) > failed request to 6BEA5895-63A8-42B1-9FFC-5801A86BB1DB for WebhookResponseLocation: unacceptableStatusCode(503)
```

To mitigate this problem you can create an explicit firewall pass rule for traffic related to your HA sub-domain.
For that, navigate to _Cloudflare / Security / WAF / Create firewall rule_ and create the rule:

```
(http.host eq "ha.example.com")
```
There _ha.example.com_ is your domain where you expose your HA installation.
Set _action_ to this rule to _skip_ and check _All remaining custom rules_ under _WAF components to skip_.

Once you saved, the rule will be applied immediately. You can now force app updating location by clicking the link _Settings / Location / Update location_.

In _Settings / Debugging / Event Log_ you should see notifications about successful update:

```
Location Update: Location update triggered by user
```

To further troubleshoot error caused by Cloudflare blocking your traffic you can create a default _capture all_ rule e.g. with expression:

```
(ip.src in {0.0.0.0/0})
```

Place this rule as the last in your WAF ruleset.

You can check know _Security / Events_ log for possible rejections for traffic not matched by the first explicit _Allow_ rule and fine-tune it as needed to include all traffic direct to HA appliance from the app.

_Root cause_

The problem is apparently caused by Cloudflare falsely detect app location update traffic as a malicious bot attacking the web-site. The app may use unusual header, which are not typical for human browser-based behaviour.

You may noticed that after a while you can remove the rule and the traffic is still accepted. This is probably because Cloudflare algorithms learned that the traffic is legitimate.

_Other methods to try_

If you still see that some sporadic 503 errors here and there, when working over Cloudflare tunnel, you may try:

1. Disabling _Bot Fight Mode_ in Security / Bot.
2. Disabling _Browser Integrity Check_ in _Security Setting_.
3. Set _Security Level_ to _Low_ to reduce risk of showing Challenge page to the _Companion App_.

# Remove `additional_hosts` option

If you want to remove the option `additional_hosts` from your app configuration, you have to add an empty array, not simply remove it. So looking in YAML this would look like this:

`additional_hosts: []`

[trusted-proxy-setting]: https://github.com/homeassistant-apps/app-cloudflared/blob/main/cloudflared/DOCS.md#http-server

# Login from Companion App fails due to old refresh tokens

After activating _Cloudflare app_, the authentication can fail, if the _Companion App_ sends old refresh tokens to the new HomeAssistant URL.
To mitigate the issue you can remove old _Refresh Tokens_ by navigating to user _Profile_ page on `https://<homeassistant>/profile`.
Click on the trash bin icon to remove the old refresh token and re-login to HomeAssistant.

# Error 1004 NSURLErrorDomain

If you are having problems connecting to HA from different devices / browsers / the companion App and receive error 1004 "NSURLErrorDomain", it might be due to Cloudflare not detecting your encryption mode properly. To solve this, manually select the encryption mode "Full (Strict)" following [this documentation](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/#update-your-encryption-mode).

# Error SSL_ERROR_NO_CYPHER_OVERLAP

If you get this issue when connecting via https via Cloudflare, a potential solution is to force a redirect from HTTP to HTTPS. Go to your Cloudfare dashboard, then click on your domain, SSL/TLS -> Edge Certificates. In the new window, scroll down and check "always use HTTPS".

Another issue leading to this error might be that your SSL certificate is not issued yet. On that same screen (Edge Certificates) at the top you can see the Status of the certificate. If the status is `Pending` and not `Active`, you have to wait for up to 24h for it to be activated.

# Tunnel connection errors

Cloudflared connects to Cloudflare over QUIC by default, which uses outbound UDP port 7844.
If UDP is blocked or unreliable, try HTTP/2 over TCP port 7844 instead by adding this to `run_parameters`:

```yaml
run_parameters:
  - "--protocol=http2"
```

If connection errors appear limited to IPv6 edge connectivity, try forcing IPv4 with this `run_parameters` entry:

```yaml
run_parameters:
  - "--edge-ip-version=4"
```

If the logs show DNS lookup failures, check that the host's DNS resolver can resolve Cloudflare hostnames such as `region1.v2.argotunnel.com` and `api.cloudflare.com`.
The app waits for DNS during startup, but cannot connect until DNS is working.

# Error 1033

Cloudflare Error 1033 means Cloudflare cannot reach a connected tunnel connector.
Check that the app is running, review its logs for connection or DNS errors, and confirm the connector is healthy in the Cloudflare dashboard.

# Home Assistant loads incorrectly or shows missing resources

If the Home Assistant page loads but tiles, cards, or frontend files are missing, first compare local access with access through the tunnel.
If the problem only occurs through Cloudflare and the browser console shows stale or missing resources, purge the Cloudflare cache for the hostname.
Check that no Cache Rule or Page Rule is caching Home Assistant responses; if needed, add a rule to bypass cache for the Home Assistant hostname.

# Safari or the Companion App fails while desktop browsers work

Test with HTTP/3 disabled in the Cloudflare dashboard. The location of this setting can vary with dashboard updates.

If Cloudflare Access is enabled, review the Access policy and identity-provider compatibility with the mobile app.
Do not leave the hostname unprotected as a workaround; use an Access policy that supports the intended client.

# Large transfers fail through the tunnel

Cloudflare applies plan- and product-specific limits to proxied request and response sizes.
If a backup or other large transfer fails consistently at a particular size, compare it with the current Cloudflare limits and test the same transfer locally.
The app cannot increase Cloudflare's limits.
