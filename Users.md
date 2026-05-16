# Users

The Users area is the main account-management surface for fyuhls.

Use it when you need to:

- create or edit accounts
- review account status
- change roles
- manage staff permissions
- troubleshoot payout or rewards state
- understand why a user can or cannot access something

## What the Users area is for

The Users page is not just a member list. It is the control surface for:

- account lifecycle
- role and staff trust boundaries
- package assignment
- payout and rewards support
- account security recovery actions

If a support issue is clearly tied to one person, start here before diving into deeper global config.

## Common actions

Typical user-management work includes:

- creating a standard user
- creating a moderator or admin when you have the right permission
- assigning or changing a package
- banning or unbanning an account
- resetting a password
- reviewing rewards or payout details
- changing staff permissions
- disabling user 2FA when recovery policy allows it

## Roles and trust boundaries

fyuhls now treats staff roles more deliberately than older releases.

Important roles:

- `user`
- `moderator`
- `admin`

Do not treat those as cosmetic labels. Role changes can immediately affect:

- what the account can see
- what the account can edit
- which staff tools are available
- whether the account becomes part of the staff-activity audit trail

For deeper staff-permission guidance, use [Staff Permissions and Activity](Staff-Permissions-and-Activity).

## Staff permission editing

If the account is a moderator or admin, the edit page can also expose staff-permission controls.

That means a role change and a permission change are not the same thing:

- changing the role resets the account to that role's default permission set
- fine-tuning permissions is a separate follow-up action

Good operator habit:

1. set the right base role first
2. save it
3. only then adjust capability overrides if needed

## Rewards and payout context

The Users area is often where support staff confirm account-specific reward state before they move into the deeper rewards tools.

Useful things to verify:

- package assignment
- whether rewards are enabled for that account
- saved payout method and details
- whether the user is waiting on a payout
- whether manual credit is even available to your staff role

Manual credit is now intentionally guarded behind a dedicated capability. Rewards being enabled is not enough by itself.

## Security-sensitive actions

Some actions in the Users area now sit behind narrower trust boundaries.

Examples:

- manual credit
- disabling another user's 2FA
- creating or editing higher-trust staff accounts

If a button or section is missing for a staff member, check permissions before assuming the UI is broken.

## Deletion blockers

Deleting a user is intentionally stricter than it used to be.

The goal is to avoid quietly discarding important history tied to:

- rewards
- payouts
- support
- bonus-offer review
- other audit-sensitive records

If deletion is blocked, that is usually a sign that the account still has operational history worth preserving.

## Good support workflow

1. open the user record
2. confirm status, package, and role first
3. review payout or rewards state if the issue touches money
4. check staff permissions if the issue touches admin visibility
5. use the deeper workflow page only after you know what kind of problem you are looking at

## Related pages

- [Staff Permissions and Activity](Staff-Permissions-and-Activity)
- [Packages](Packages)
- [Rewards and Withdrawals](Rewards-and-Withdrawals)
- [Two-Factor Auth](Two-Factor-Auth)
