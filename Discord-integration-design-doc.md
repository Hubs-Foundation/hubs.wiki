## OAuth integration

Logging in via an OAuth provider will create an account for that user if that browser is not cookied. Account can now be in one of three states:

A. Authenticatable via email
B. Authenticatable via one or more OAuth providers (eg Discord or Slack)
C. Authenticatable via both email and one or more OAuth providers

A room can now have an optional OAuth provider. For example, if a room is marked as requiring a Discord identity then you will have to hop through OAuth for discord before the page will load. When in a room bound to a specific OAuth identity provider, the user will be disallowed from changing their display name in that room -- they will be forced to use the display name from the OAuth provider. (They can however skin their avatar etc however they want.)

Pinning will be disallowed unless you have an email address associated with the account. So now if you come in from Discord you won't be able to pin unless you add your email address to your account. This is so we have a fallback way to let the user log in if they lose their Discord account, etc.

## Room binding semantics

At any time, a user in Discord can run two commands:

`/room [on]`

or

`/room off`

What this will do is turn on or off room binding for the current channel. To start this can be done by anyone but eventually we probably want to only allow users who have "Manage Channels" permission to run these commands.

