# demo mode and demo admin guide

fyuhls supports a designated demo admin account for read-only demonstrations.

## how it works

- demo mode is a feature flag
- one admin account can be marked as the demo admin
- that account sees a redacted, read-only admin experience
- other admin accounts continue to work normally

## what the demo admin cannot do

The demo admin should not be able to:

- change config settings
- change security settings
- change storage server settings
- trigger sensitive infrastructure actions
- view unredacted secrets and sensitive data

## how to assign the demo admin

1. open `Admin > Users`
2. find the admin account you want to use for demos
3. set that account as the demo admin
4. log in as that account and confirm the restrictions are active
