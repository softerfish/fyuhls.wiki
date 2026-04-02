# packages guide

Packages define what users can do, how much they can store, how they experience uploads and downloads, and how monetization rules apply to them.

## what packages control

Packages typically control:

- storage quota
- upload size limits
- concurrent uploads
- concurrent downloads
- wait time and ad behavior
- download throttling
- daily download allowance
- direct-link behavior
- remote-upload access
- expiry or premium-term behavior

## recommended starting package layout

For a new site, keep it simple:

1. one free package
2. one standard paid package
3. one premium package only if it is clearly different

Avoid too many small plan differences.

## creating or editing a package

1. Open `Admin > Packages`.
2. Create a new package or edit an existing one.
3. Review each limit with the real user flow in mind.
4. Save.
5. Test with an account on that package.

## important package settings

### storage quota

- Controls how much total storage the user can consume.
- Use conservative caps on free plans and clear step-ups on paid plans.

### max upload size

- Controls the largest file size the package is allowed to upload.
- This still has to fit inside your broader server and storage environment.

### concurrent uploads

- Controls how many uploads the user can run at once.
- Higher values feel faster but use more resources.

### concurrent downloads

- Controls how many tracked downloads the user can have active at one time.
- If you save a value above `0`, active download tracking becomes important for enforcement.

### download speed

- Controls whether package-level speed throttling should apply.
- If a package has a speed cap, fyuhls may force a more controlled delivery path so the cap can actually be honored.

### daily download allowance

- Controls how much download allowance the package has per day when this feature is used.
- Good for separating free and paid plans more clearly.

### wait time and ad behavior

- Usually stricter on free plans and lighter on paid tiers.

### remote upload access

- Controls whether users on the package can use remote URL upload features.
- Remote uploads also depend on cron and queue health.

### direct-link behavior

- Controls whether the package allows a more direct download experience or a stricter gated flow.
- Review this together with your monetization model.

### expiry and fallback behavior

- Paid packages often have a term and then expire back to a lower tier.
- Be explicit about what happens after expiry.

## testing checklist for a package

Whenever you create or change a package, test:

1. one small upload
2. one upload near the package limit
3. multiple uploads if concurrent uploads are limited
4. multiple downloads if concurrent downloads are limited
5. the visible wait or ad experience
6. daily download behavior if capped
7. storage quota updates

## common mistakes

1. making too many plans
2. setting package limits higher than the environment supports
3. forgetting to test speed caps
4. changing a live package without considering all attached users
