# proxycheck.io setup guide

ProxyCheck is optional in fyuhls, but useful for VPN and proxy handling.

## choose the mode first

### enforcement mode

- blocks VPN and proxy traffic before it reaches normal app flows

### intelligence mode

- allows traffic in
- stores lookup results for fraud scoring and review

## setup steps

1. Obtain your ProxyCheck API key.
2. Open `Admin > Config Hub > Security > Identity & VPN`.
3. Paste the key into `ProxyCheck.io API Key`.
4. Select `Enforcement mode` or `Intelligence mode`.
5. Add trusted IPs or ranges to the whitelist if needed.
6. Save.

## operational advice

1. if you also use Cloudflare, keep both configured
2. Cloudflare helps with real-IP handling
3. ProxyCheck helps with network classification
4. together they produce better fraud and access intelligence

## troubleshooting

### key missing

- ProxyCheck-backed behavior will not work correctly

### too many good users blocked

1. switch from enforcement to intelligence
2. review whitelist entries
3. confirm real-IP handling is correct first
