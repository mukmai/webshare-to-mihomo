# Routing

How `/config.yaml` decides what goes through Webshare, and how to change it.

## Default rules

The profile proxies AI services (including Cursor) and Unity's global hosts. China Unity hosts are
rejected. Everything else goes direct:

```yaml
rules:
  # Reject Claude UDP before proxy rules; Webshare HTTP nodes support only TCP.
  - AND,((NETWORK,UDP),(GEOSITE,anthropic)),REJECT
  # ...one UDP guard per Claude extra (below)
  - GEOSITE,openai,Proxy
  - GEOSITE,anthropic,Anthropic
  # ...Claude extras (below)
  - GEOSITE,google-gemini,Proxy
  # ...Cursor rules (below)
  # ...Apple Intelligence rules, if enabled
  - DOMAIN-SUFFIX,unity.cn,REJECT
  - DOMAIN-SUFFIX,unitychina.cn,REJECT
  - DOMAIN-SUFFIX,u3d.cn,REJECT
  - DOMAIN-SUFFIX,cdn-china.unity.com,REJECT
  - DOMAIN-KEYWORD,unity-assetstore,Proxy
  - DOMAIN-SUFFIX,storage.googleapis.com,Proxy
  - DOMAIN-SUFFIX,coveo.com,Proxy
  - DOMAIN-SUFFIX,amplitude.com,Proxy
  - DOMAIN-SUFFIX,clarity.ms,Proxy
  - DOMAIN-SUFFIX,unity.com,Proxy
  - DOMAIN-SUFFIX,unity3d.com,Proxy
  - DOMAIN-SUFFIX,unity3dusercontent.com,Proxy
  - DOMAIN-SUFFIX,plasticscm.com,Proxy
  - MATCH,DIRECT
```

### With `hk=1`

The [China trip option](optional-features.md#china-trip-home-route) keeps every
rule above in place and replaces `MATCH,DIRECT` with:

```yaml
  - DOMAIN,<this Worker's host>,HK
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,169.254.0.0/16,DIRECT,no-resolve
  - IP-CIDR6,fc00::/7,DIRECT,no-resolve
  - IP-CIDR6,fe80::/10,DIRECT,no-resolve
  - GEOSITE,cn,DIRECT
  - GEOIP,CN,DIRECT,no-resolve
  - MATCH,HK
```

`Proxy` and `Anthropic` still pick the Webshare node. The provider file then
dials each node through `HK Home`.

## Groups

```yaml
proxy-groups:
  - name: Proxy
    type: select
    use:
      - webshare-provider
  - name: Anthropic
    type: select
    proxies:
      - Proxy
    use:
      - webshare-provider
```

Both are manual `select` groups. There are no `url-test`, `fallback` or
per-country groups, and nothing switches servers behind your back.

### Pinning Claude (`Anthropic` group)

`Anthropic` starts on `Proxy`, so Claude uses whichever node `Proxy` uses. Pick a
specific node in `Anthropic` to pin Claude to that exit IP. You can then switch
`Proxy` for ChatGPT, Gemini, Cursor, or Unity without moving Claude.

A fixed exit matters most on datacenter proxies, where frequent IP changes look
unusual. Node names contain the IP, so a pinned node keeps the same IP across
provider refreshes. Older positional names like `SG-1` used to move to another
IP whenever Webshare replaced a proxy.

## Claude extras

`GEOSITE,anthropic` covers Anthropic's own domains (anthropic.com, claude.ai,
claude.com, clau.de, and the MCP and user-content domains). The profile adds
these rules right after it, also routed to `Anthropic`:

```yaml
  - DOMAIN,anthropic.com.cdn.cloudflare.net,Anthropic
  - DOMAIN,anthropic.auth0.com,Anthropic
  - DOMAIN,anthropic-com.ghost.io,Anthropic
  - DOMAIN-KEYWORD,datadog,Anthropic
  - DOMAIN-KEYWORD,sentry,Anthropic
  - DOMAIN-SUFFIX,statsigapi.net,Anthropic
  - DOMAIN-KEYWORD,sift,Anthropic
  - DOMAIN-SUFFIX,intercom.io,Anthropic
  - DOMAIN-SUFFIX,intercomcdn.com,Anthropic
  - DOMAIN,cdn.usefathom.com,Anthropic
  - IP-CIDR,160.79.104.0/21,Anthropic,no-resolve
  - IP-CIDR6,2607:6bc0::/32,Anthropic,no-resolve
```

- The domain rules keep the CDN, login, fraud-check and telemetry services that
  claude.ai loads on the same exit as Claude itself.
- The `datadog` keyword covers `browser-intake-us5-datadoghq.com` (not a
  `datadoghq.com` subdomain) and future regional endpoints.
- The keywords are broad. They also send other apps' Datadog, Sentry and Sift
  traffic, including those services' own dashboards, through the `Anthropic`
  node. Remove a keyword if that costs you too much bandwidth.
- The IP ranges belong to Anthropic (AS399358) and catch connections made by IP
  instead of hostname. They contain every prefix that AS announces, so an
  `IP-ASN` rule (which needs an extra ASN database) would add nothing.

The list lives in `ANTHROPIC_EXTRA_RULES` in `src/converter.js`.

## Claude UDP and DNS

Webshare nodes are `type: http` and cannot carry UDP. In TUN mode a browser may
try QUIC/HTTP/3 over UDP/443. Mihomo **skips** a matched proxy that can't do UDP
and continues down the rules. The connection would then reach `MATCH,DIRECT` and
expose your real IP, even while TCP uses the proxy. See
[Mihomo rule priority](https://wiki.metacubex.one/en/config/rules/#priority).

The profile therefore **rejects** UDP to every Claude matcher before its proxy
rule, and browsers retry over TCP through `Anthropic`. The guards cover IPv4 and
IPv6 and leave unrelated UDP alone. They apply in **rule** mode only; global mode
bypasses them. After changing the profile, close existing Claude connections and
open the login page again, rather than reloading an error page.

DNS for Claude's geosite domains and named extras goes through the `Anthropic`
group (`nameserver-policy` with `#Anthropic`). `proxy-server-nameserver` stays
direct, so the proxy hostnames resolve without a DNS-through-proxy loop.
Keyword-only matches have no fixed DNS zone and use the default policy. HTTP
CONNECT still passes their hostname to Webshare, which resolves it remotely.
See [Mihomo DNS configuration](https://wiki.metacubex.one/en/config/dns/) and
[custom DNS](optional-features.md#custom-dns-eg-nextdns).

### Sniffer

```yaml
sniffer:
  enable: true
  parse-pure-ip: true
  override-destination: true
```

When something other than Mihomo answers DNS first (a VPN, Tailscale DNS,
browser "secure DNS"), apps connect by real IP and domain rules can't match.
The sniffer reads the hostname from the TLS/HTTP/QUIC handshake, so `GEOSITE`
rules still match, and Webshare receives a hostname rather than an IPv6 address
it can't reach.

### Things that don't help

- `fingerprint: chrome` and similar options from generic guides don't change the
  browser's TLS handshake inside a plain HTTP CONNECT tunnel.
- Proxying NTP doesn't change your timezone. NTP is UDP, which these nodes can't
  carry, and it syncs UTC, not the system timezone. If an app reports a timezone
  you don't want, launch it with `TZ` set, e.g. `TZ=Asia/Singapore claude`.

## Cursor

Cursor's editor, AI backend, CDN and cloud agents go through `Proxy`:

```yaml
  - DOMAIN-SUFFIX,cursor.com,Proxy
  - DOMAIN-SUFFIX,cursor.sh,Proxy
  - DOMAIN-SUFFIX,cursorapi.com,Proxy
  - DOMAIN-SUFFIX,cursor-cdn.com,Proxy
  - DOMAIN-SUFFIX,cursorvm.com,Proxy
```

The list matches the `cursor` geosite list. It is written out as suffix rules
so an older `geosite.dat` without that list still loads. UDP to these suffixes
is rejected above the rules, and their DNS goes through `Proxy`
(`nameserver-policy` with `#Proxy`). The list lives in `CURSOR_PROXY_DOMAINS`
in `src/converter.js`.

The Cursor app may ignore the system proxy for some requests. Use **Tun Mode**
if its connections still show `DIRECT`.

## Unity from Hong Kong

Hong Kong, Macau, and mainland addresses are treated as Greater China. A
connection to `download.unity3d.com` from one of those addresses is answered
with a redirect to `download.unitychina.cn`, and `unity.com` is sent to
`unity.cn`. Hub then downloads a China (`c1`) build, or validation fails
because that CDN does not have the global file.

The global Asset Store page is `assetstore.unity.com`, which `unity.com`
already covers, along with `kharma.unity3d.com`, `assetstore.unity3d.com`, and
the image CDNs `assetstorev1-prd-cdn.unity3d.com` and
`assetstorev2-prd-cdn.unity3d.com`. The store also loads files from Google Cloud. A bucket hostname such as
`unity-assetstorev2-prd.storage.googleapis.com` contains `unity-assetstore`.
A package click instead requests `https://storage.googleapis.com/<bucket>/...`,
so the hostname is only `storage.googleapis.com` and the keyword never matches.
That host is sent to `Proxy`. Other Google domains stay direct. The China store
is `assetstore.u3d.cn`.

There is no `GEOSITE,unity`. The global hosts are:

| Rule | What it covers |
| --- | --- |
| `DOMAIN-SUFFIX,unity.com` | Website, `assetstore.unity.com`, Unity ID, package registry and package CDN |
| `DOMAIN-SUFFIX,unity3d.com` | Editor downloads, Hub, license, `kharma.unity3d.com`, Asset Store CDNs |
| `DOMAIN-SUFFIX,unity3dusercontent.com` | Asset Store file downloads |
| `DOMAIN-SUFFIX,plasticscm.com` | Unity Version Control |
| `DOMAIN-KEYWORD,unity-assetstore` | Bucket hostnames that contain `unity-assetstore` |
| `DOMAIN-SUFFIX,storage.googleapis.com` | Package clicks, where the bucket is only in the URL path |
| `DOMAIN-SUFFIX,coveo.com` | Asset Store search. A click calls `unitytechnologiesproductionmkahteav.org.coveo.com` |
| `DOMAIN-SUFFIX,amplitude.com` | `api2.amplitude.com` and `cdn.amplitude.com`, loaded on that click |
| `DOMAIN-SUFFIX,clarity.ms` | `www.clarity.ms`, loaded with the same click |

`unity.cn`, `unitychina.cn` (including `download.unitychina.cn`), `u3d.cn`
(including `assetstore.u3d.cn`), and `cdn-china.unity.com` (including
`assetstore-cdn-china.unity.com`) are `REJECT`. Those rules sit above the
Unity proxy rules, which matters for the China CDN name because it is also
inside `unity.com`. `unityedu.cn` and `multiplay.cn` are left alone.

These HTTP nodes cannot carry QUIC. A `DOMAIN-SUFFIX,unity.com,Proxy` rule is
skipped for UDP, and the Asset Store connection would otherwise leave from
your real address. UDP to the Unity suffixes and to `unity-assetstore` is
rejected, and the browser retries over TCP through `Proxy`. The same reject
covers `storage.googleapis.com`, because that click shows up as UDP and would
otherwise match `DIRECT`.

`google.com`, `microsoft.com`, `aka.ms`, and the other shared hosts in Unity's
own proxy-exception list are not proxied. A `DOMAIN-KEYWORD,unity` rule would
also match unrelated names.

The redirect is chosen from the TCP source IP. Pick a `Proxy` node outside
Hong Kong, Macau, and mainland China. A Hong Kong Webshare address still gets
the redirect. Lookups for the four suffixes go through that same group
(`nameserver-policy` with `#Proxy`).

Use **Tun Mode** for Unity Hub and the Editor. They often ignore the system
proxy, so System Proxy alone still lets Hub download as your Hong Kong address.
The website follows System Proxy.

Editor installers are about 2 GB and count against the Webshare quota. UDP to
the Unity suffixes above is rejected. Unity Relay or voice on those same names
cannot fall back to TCP the way a browser does.

A proxy does not change an organization whose dashboard region is already
Greater China. Opening the global store does not depend on that. Purchases
from that organization can still be limited.

After you redeploy, update the profile. In **Connections**, `download.unity3d.com`
and `assetstore.unity.com` should show the `Proxy` node, and
`download.unitychina.cn` should show `REJECT`.

## Changing the rules

All rules are generated in `buildConfigYaml` in `src/converter.js`.

- **Proxy another service:** add a `GEOSITE,<name>,Proxy` line above `MATCH`.
  The names come from the
  [MetaCubeX geosite list](https://github.com/MetaCubeX/meta-rules-dat).
- **Proxy everything:** change the last rule to `MATCH,Proxy`. This uses much
  more Webshare bandwidth.
- **Hand-edit instead:** use `config-example.yaml` as a static local profile.

Run `npm test` after changing the rules. The tests check, among other things,
that every `Anthropic` route has its UDP guard above it.
