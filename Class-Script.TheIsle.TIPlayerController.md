## GetChatMessage

Called when a player sends a chat message.

### Params

- `NewText` Message being sent.
- `ChatPlayerController` Sender’s controller.
- `ChatMode` Chat in which the message is sent.

## SteamId

[Steam ID](https://steamid.io/) of the player.

## GetIsAdminCred

Gets whether the player is a server admin.

### Returns

`true` if an admin, `false` otherwise.

## ClientShowNotification

Shows a notification toast that is visible for a few seconds above the player’s chat.

### Params

- `Message` Text in the notification toast.

## PrepareSafeLogout

Starts a safe logout.
