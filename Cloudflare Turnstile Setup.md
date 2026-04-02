# cloudflare turnstile setup

Fyuhls supports Cloudflare Turnstile for public forms and download checkpoints. This page explains how to create the widget, which mode to use, where the keys go, and how each placement behaves in the app.

## what fyuhls supports

Fyuhls uses Cloudflare Turnstile as a standard embedded widget and verifies the returned token server-side before allowing the protected action to continue.

Current supported placements:

- user login
- admin login
- user registration
- guest download
- free-user download
- report file
- contact us
- DMCA form

## recommended widget mode

Recommended first choice:

- `Managed`

Why:

- Cloudflare decides whether the visitor gets a silent, light, or stronger check
- this is the safest fit for Fyuhls' current implementation
- it gives the best balance of protection and low friction

Second choice:

- `Non-interactive`

This usually works well if you want a more consistent experience with a visible verification state but without direct user interaction.

Use caution with:

- `Invisible`

Fyuhls uses the standard widget flow and server-side token verification. Invisible mode may still work, but it is the mode most likely to need extra testing across every protected form. If you choose it, test all enabled placements before relying on it on a live site.

Important practical note:

- with `Invisible` mode, very fast users can still click submit before the background token is fully ready
- when that happens, Fyuhls may reject the request with `Please complete the captcha.`
- this does not usually mean the keys are wrong; it often means the invisible token had not finished loading yet
- `Managed` mode is the safer default if you want fewer false starts on public forms

## create the widget in cloudflare

1. open your Cloudflare account
2. go to `Turnstile`
3. create a new widget for your site domain
4. choose your preferred widget mode
5. copy the:
   - site key
   - secret key

## add the keys in fyuhls

Open:

- `Admin > Config Hub > Security > Captcha`

Then:

1. paste the site key
2. paste the secret key
3. enable the placements you want
4. click `Save Captcha Rules`

Important:

- if the keys are blank, the placement toggles do nothing
- the secret key is treated as replacement-only in the admin UI

## what each placement does

### user login

- protects normal user sign-in
- use this when the site is public and you want to reduce brute-force noise

### admin login

- protects administrator sign-in separately from user login
- recommended on any public deployment

### user registration

- protects the public signup form
- useful when you allow open registrations

### guest download

- protects guest download attempts
- useful when public download abuse is high

### free-user download

- protects signed-in free users separately from guests
- gives you finer control when guest and account traffic behave differently

### report file

- protects the abuse-report form on file pages

### contact us

- protects the public contact form

### DMCA form

- protects the public DMCA or legal-request form

## best practical setup for most sites

If you want a sensible baseline:

1. choose `Managed`
2. enable:
   - admin login
   - user registration
   - contact us
   - DMCA form
3. add guest download only if download abuse becomes a problem
4. add user login only if login abuse becomes noticeable

## when to avoid overusing it

Turnstile is helpful, but you should still think about friction.

Be careful enabling too many placements at once if:

- you want very fast guest downloads
- your site depends on low-friction signups
- you are troubleshooting support or compliance forms

Start with the highest-risk forms first, then add more only if needed.

## how fyuhls verifies it

Fyuhls sends the returned token to Cloudflare's verification endpoint server-side before allowing the action to continue. That means:

- the form must successfully render the widget
- the token must be submitted with the request
- the secret key must be valid

If any of those fail, the protected action is rejected.

## testing checklist

After enabling Turnstile, test:

1. user login
2. admin login
3. registration
4. guest download
5. free-user download
6. report file
7. contact form
8. DMCA form

Only test the placements you actually enabled, but do test every enabled one at least once.

## common failure causes

### widget never appears

Usually means:

- wrong site key
- blocked Turnstile script
- CSP or browser-extension interference

### every request fails verification

Usually means:

- wrong secret key
- mismatched site and secret keys
- stale or incorrect domain settings in Cloudflare

### one placement works but another does not

Usually means:

- that placement is enabled in config but the matching form was not tested under the right audience or flow
- or the route has extra friction such as account state, download rules, or guest-only logic

## recommended mode summary

For Fyuhls today:

- best default: `Managed`
- good alternative: `Non-interactive`
- test carefully before using: `Invisible`

## related pages

- [Cloudflare Setup](Cloudflare-Setup)
- [Config Hub Reference](Config-Hub-Reference)
- [ProxyCheck Setup](ProxyCheck-Setup)
