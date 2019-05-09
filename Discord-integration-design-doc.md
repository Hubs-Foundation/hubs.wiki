This design document has been updated and [moved to the Discord Bot repo](https://github.com/MozillaReality/hubs-discord-bot/wiki/Discord-Bot-Design-Document). It will be removed from this wiki on 5/31/2019.
***


## OAuth integration

Logging in via an OAuth provider will create an account for that user if that browser is not cookied. If cookied it will add the new identity to their existing account. Account can now be in one of three states:

1. Authenticatable via email
2. Authenticatable via one or more OAuth providers (eg Discord or Slack)
3. Authenticatable via both email and one or more OAuth providers

Pinning will be disallowed unless you have an email address associated with the account. So now if you come in from Discord you won't be able to pin unless you add your email address to your account. This is so we have a fallback way to let the user log in if they lose their Discord account, etc.

A room can now have an optional forced identity provider. For example, if a room is marked as requiring a Discord identity then you will have to be logged in with an account that has a Discord identity before loading the room page. When in a room bound to a specific OAuth identity provider, the user will be disallowed from changing their display name in that room -- they will be forced to use the display name from the OAuth provider. (They can however skin their avatar etc however they want.)

## Room ownership

A room will now have an optional owner account id. Rooms created with the Discord integration will (as described below) always have an owner. This concept is needed for security enforcement.

## Room binding semantics

At any time, a user in Discord can run two commands:

`/room [on]`

or

`/room off`

What this will do is turn on or off room binding for the current channel. To start this can be done by anyone but eventually we probably want to only allow users who have "Manage Channels" permission to run these commands.

When the `/room` command is run on a new channel:

* The bot first checks if the user has a Hubs account. If not, the user is DM'ed by the bot a link to an OAuth flow they can use to create their Hubs account. This is necessary because we want the room created to be owned by that user.

Once the Hubs account is available for the user, upon the next run of `/room`:

* The bot creates a new room with the default scene (see below)
* The bot stores internal state in reticulum associating the room with the channel
* The bot maintains a contract that the room URL is in the topic. If the topic changes, the bot always appends ` | Room: <Hub URL>` to the topic name until `/room off` is run.

If someone changes the topic the bot should message them saying something like "Hi, I added the room URL back to the topic. If you want to unbind the room for this channel just run `/room off`"

When `/room off` is run the bot removes the room from the topic, but the room doesn't get closed. (for now)

## Scene selection

Since the room is created via the bot command, we need a way to let the user choose a scene. There are some new mechanisms needed:

- **Default scene**: There will be a global (and perhaps eventually, Hub-specific) default scene choice for new rooms.
- **Scene selection on room load**: When the owner loads the room, if the default scene is selected, a one-time modal will pop up letting them choose a new scene.
- **Scene changing**: The room owner will always have the ability to change the scene of the room. When the scene is changed, for now we can just throw up a hard modal on everyone in the room that forces them to refresh.

## Permissions + Security

There are a three enforced permissions we need to implement for a v1:

- Kicking
- Muting
- Manage rooms (Change name, scene of a room, or close the room)

These permissions should be granted to the owner of the room and any discord user that has "Manage Channels" permission. We'll need to read the permissions data from Discord's API regularly (perhaps on room join) and apply the proper Hubs-level permissions to that users account. Permissions will be room-local for now. (No categories, etc.)

A permission stretch goal would be to implement the "Unpin any object" and "Remove any object" permissions, which we'd grant to the same users (and deny to others.) This would enable the pinning use case for channel rooms whereby a bad actor would not be able to unpin objects they did not create.
Note that these permissions do not require us build the component-filtering enforcement mechanism for now, but we will need the Janus kick facility and will need to lock down the room REST API.

## Hub abstraction

It seems likely that we will want to have a 1-1 internal "hub" abstraction to a guild to support these use cases and hang permissions off of, etc. But this hub abstraction will not be exposed to users.

## Engagement Features

It seems likely these features will potentially be very useful for the Discord community hangout/meetup case:

- Avatar skinning
- Content search (Sketchfab/Poly/YouTube/Giphy)
- Video and volume controls
- Sticky zones
- Basic FTUE tutorial/checklist

## Retention + Discovery Features

When a room is bound to a channel, we should have the bot message the channel when we trigger the web push notifications (a room goes from 0 to 1 members.)

When a user has chosen "Notify me when others are here" then we should ping them a DM on Discord not send them a Web Push notification.

Ideally when you install the bot, there should be a default channel it creates with a perma-room (perhaps the admin chooses to opt out or change the name -- default that comes to mind is `#hangout`), so users can discover that channel to learn about the /room command.