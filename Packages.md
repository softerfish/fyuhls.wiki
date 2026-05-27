# Packages

Packages define what a user is allowed to do and what limits shape their account experience.

They are one of the highest-impact admin controls in the product because they affect:

- uploads
- downloads
- monetization
- link behavior
- storage pressure
- upgrade paths

## What packages usually control

Typical package settings include:

- storage limits
- upload size limits
- concurrent upload and download limits
- daily bandwidth limits
- remote URL upload access
- private or public sharing behavior
- monetization permissions
- ads or premium upgrade visibility
- checkout availability
- billing options
- accepted file-type rules

## Why packages matter so much

If a user experience feels inconsistent, packages are often part of the reason.

A package can influence:

- whether uploads are allowed at all
- how large an upload can be
- how many uploads or downloads can be active at once
- whether the user can earn through Creator Rewards
- whether a file can be public
- what download rules apply
- whether the account sees premium upgrade prompts

## Good package design

Start with a clear mental model:

- what free users can do
- what paid users unlock
- what creator or earning-focused users need

Do not use packages as a dumping ground for one-off exceptions. If a rule belongs site-wide, keep it in Config Hub.

## Upload and storage controls

Package-level upload behavior can shape:

- max upload size
- total storage allocation
- whether remote URL import is allowed
- concurrent upload pressure
- how quickly a user hits quota
- what file types are accepted for that package

When testing a package, always try at least:

- one normal upload
- one large upload
- one quota edge case

## Download and sharing controls

Packages can also affect:

- daily bandwidth limits
- whether downloads require an account
- link and sharing behavior
- public vs private file expectations

If a download complaint only affects one group of users, compare their package first.

## Creator Rewards and monetization

Packages often gate whether a user can participate in Creator Rewards.

Depending on your rules, a package may influence:

- PPD, PPS, or Hybrid eligibility
- whether rewards are enabled for that account at all
- ad exposure
- premium upgrade prompts
- creator-side earning expectations

If a rewards dashboard feels empty for a user who should be earning, check the package before assuming the rewards engine failed.

## Accepted file types and restrictions

Package behavior interacts with site-wide upload rules.

That means a user may be limited by:

- package allowances
- accepted extension rules
- storage backend behavior
- security or abuse restrictions

Treat package limits and site-wide upload rules as a combined system.

## Billing and coupon impact

Packages now interact more directly with premium billing.

That means a package can affect:

- whether it appears as a paid checkout option
- which billing terms exist for that plan
- whether a coupon can target that package
- whether existing transactions or subscriptions still depend on it

If a package cannot be deleted cleanly, check for:

- assigned users
- active subscriptions
- historical transactions
- coupon targeting

## VPN and proxy behavior

Packages do not replace the site-wide VPN or proxy controls.

Those are still governed through Config Hub and Security settings.

Packages also do not replace broader monetization or protection switches like:

- AdBlock behavior
- VPN/proxy enforcement
- proxy intelligence mode
- site-wide download protection

If download access changes after a proxy policy update, check:

- the current protection mode
- the current enforcement scope
- the package's expected guest or member behavior

## Cloning and editing packages

Cloning is usually safer than editing a live package from scratch because it preserves a working baseline.

When changing a package:

1. clone from the nearest existing package when possible
2. change one logical group of limits at a time
3. test with a real account on that package
4. verify uploads, downloads, and rewards behavior together

## Protected system packages

Not every package should be treated like a disposable marketing plan.

Important operating note:

- guest and admin packages are protected system plans
- they should be edited more carefully than ordinary free or paid plans

The point is to avoid breaking baseline access assumptions for the whole install.

## Assigned-user caution

Be careful when editing a package that already has active users assigned.

A small package change can immediately affect:

- upload success
- quota visibility
- reward participation
- link and sharing behavior
- support volume

If you are making a risky change, test on a non-critical package first.

## Related pages

- [Config Hub Reference](Config-Hub-Reference)
- [Uploads and Downloads](Uploads-and-Downloads)
- [Downloads, CDN, and Delivery Methods](Downloads,-CDN,-and-Delivery-Methods)
- [Creator Rewards](Creator-Rewards)
- [Bonus Offers](Bonus-Offers)
- [Coupons](Coupons)
