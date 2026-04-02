# rewards fraud guide

This guide explains how to configure and operate the Rewards Fraud system.

## recommended first-time setup

1. Enable Rewards first.
2. Open `Admin > Rewards Fraud`.
3. Confirm Cloudflare is configured correctly if you use Cloudflare.
4. Turn on `Require Verified Completion for Reward Credit`.
5. Leave `Auto-Clear Low-Risk Earnings` off at first.
6. Set a hold period such as `7 days`.
7. Keep thresholds conservative until you have real traffic data.

## core settings

### enable rewards fraud protection

- master switch for the review system

### require verified completion for reward credit

- makes reward credit depend on stronger proof

### auto-clear low-risk earnings

- allows very low-risk earnings to clear automatically
- keep this off until you trust the scoring

### hold period

- number of days earnings wait before clearance

### review and flag thresholds

- scores at or above these points should enter stronger review

## review workflow

1. Open the review queue.
2. Check the score and reasons.
3. Review uploader, downloader age, file, and network story.
4. Choose `Clear`, `Keep Held`, or `Reverse`.
5. Add a note that explains the decision.

## what to look for

- the same visitor cookie across many IPs
- premium-country traffic from proxy or hosting-style networks
- brand-new downloader accounts tied to one uploader
- repeated high-risk scores on the same uploader
- weak completion proof

## why a reward may not count

- the downloader did not meet the required completion threshold
- the same visitor already triggered a reward within the duplicate-protection window
- the file is below the reward-eligible size floor
- the downloader is the uploader or is otherwise excluded by self-reward rules
- the downloader came from a VPN, proxy, datacenter, or other disallowed network type
- the earning is being held for manual review instead of clearing immediately

## safe operating habits

- start with stricter settings and loosen them only after you have real traffic patterns
- keep auto-clear disabled until you trust the score distribution
- document why you clear, hold, or reverse each edge-case earning
- compare reward events with Cloudflare, package, and download logs when something feels off
