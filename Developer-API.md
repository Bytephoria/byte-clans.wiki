# Developer API

ByteClans exposes a stable public API that allows developers to build addons and interact with the clan system.  
The API is designed to be simple, consistent and backwards-compatible across versions.

---

## Getting the API
```java
final ByteClans api = ByteClans.getAPI();
```

---

## Lookups

Lookups allow you to retrieve clan and member objects from the cache.  
They return `null` or empty `Optional` if the player is not in a clan or the clan is not loaded.
```java
final ByteClans api = ByteClans.getAPI();

// by UUID
final Clan clan = api.getClanOrNull(clanUUID);
final Optional<Clan> clan = api.getClan(clanUUID);

// by name
final Clan clan = api.getClanByNameOrNull("warriors");
final Optional<Clan> clan = api.getClanByName("warriors");

// member
final ClanMember member = api.getClanMemberOrNull(playerUUID);
final Optional<ClanMember> member = api.getClanMember(playerUUID);
```

> **Note:** Lookups only return data for clans that are currently loaded in memory.  
> A clan is loaded when at least one of its members is online.

---

## Managers

Managers allow you to perform operations on clans and members.
```java
final ByteClans api = ByteClans.getAPI();

// clan operations
api.clanManager().createClan(clanPlayer, "warriors");
api.clanManager().disbandClan(clanMember);

// member operations
api.clanMemberManager().kick(executorMember, targetMember);
api.clanMemberManager().leave(clanMember);
api.clanMemberManager().transferOwner(executorMember, targetMember);
api.clanMemberManager().promote(executorMember, targetMember);
api.clanMemberManager().demote(executorMember, targetMember);

// invite operations
api.clanInviteManager().send(executorMember, targetClanPlayer);
api.clanInviteManager().accept(clanPlayer);
api.clanInviteManager().decline(clanPlayer);
```

All manager methods return a `ResponseContext` with a result enum that describes the outcome:
```java
final ResponseContext<Clan, ClanDisbandResult> response = api.clanManager().disbandClan(member);
switch (response.result()) {
    case SUCCESS -> // clan disbanded
    case NOT_IN_CLAN -> // player is not in a clan
    case INSUFFICIENT_ROLE -> // player does not have permission
    case CANCELLED -> // cancelled by an external plugin via event
}
```

---

## Events

ByteClans fires events before and after every operation.  
Pre events are cancellable — post events are informational.

All events are located in the `team.bytephoria.byteclans.bukkitapi.events` package.

### Clan

| Event | Cancellable | Description |
|-------|-------------|-------------|
| `ClanPreCreateAsyncEvent` | ✅ | Fired before a clan is created |
| `ClanPostCreateAsyncEvent` | ❌ | Fired after a clan is created |
| `ClanDisbandEvent` | ✅ | Fired when a clan is disbanded |
| `ClanRenameDisplayEvent` | ✅ | Fired when a clan display name is changed |
| `ClanInviteStatusChangeEvent` | ✅ | Fired when the invite state is changed |
| `ClanPvPModeChangeEvent` | ✅ | Fired when the PvP mode is changed |

### Member

| Event | Cancellable | Description |
|-------|-------------|-------------|
| `ClanMemberJoinEvent` | ✅ | Fired when a player joins a clan |
| `ClanMemberLeaveEvent` | ✅ | Fired when a player leaves a clan |
| `ClanMemberKickEvent` | ✅ | Fired when a player is kicked from a clan |
| `ClanMemberDamageEvent` | ✅ | Fired when a clan member damages another |
| `ClanMemberRoleChangeEvent` | ✅ | Fired when a member's role is changed |
| `ClanPromoteEvent` | ✅ | Fired when a member is promoted |
| `ClanDemoteEvent` | ✅ | Fired when a member is demoted |
| `ClanTransferOwnerEvent` | ✅ | Fired when clan ownership is transferred |

### Invite

| Event | Cancellable | Description |
|-------|-------------|-------------|
| `ClanInviteSendEvent` | ✅ | Fired when an invite is sent |
| `ClanPreInviteAcceptEvent` | ✅ | Fired before an invite is accepted |
| `ClanPostInviteAcceptEvent` | ❌ | Fired after an invite is accepted |
| `ClanInviteDeclineEvent` | ✅ | Fired when an invite is declined |

### Example
```java
@EventHandler
public void onClanCreate(final ClanPostCreateAsyncEvent event) {
    final Clan clan = event.clan();
    final ClanPlayer creator = event.clanPlayer();
}

@EventHandler
public void onClanDisband(final ClanDisbandEvent event) {
    if (someCondition) {
        event.setCancelled(true);
    }
}

@EventHandler
public void onMemberKick(final ClanMemberKickEvent event) {
    final ClanMember executor = event.executor();
    final ClanMember target = event.target();
}
```

---

## Validators

Validators allow you to check if a clan name or display name is valid before performing any operation.
```java
final ByteClans api = ByteClans.getAPI();

// validate clan name
final ClanNameValidationResult result = api.clanNameValidator().validate("my clan!");

switch (result) {
    case VALID -> // name is valid
    case TOO_SHORT -> // name is too short
    case TOO_LONG -> // name is too long
    case INVALID_CHARACTERS -> // name contains invalid characters
    case NAME_TAKEN -> // name is already taken
}

// validate display name
final ClanDisplayNameValidationResult result = api.clanDisplayNameValidator().validate("warriors", "<red>Warriors");

switch (result) {
    case VALID -> // display name is valid
    case INVALID_CONTENT -> // text does not match the original clan name
    case INVALID_CHARACTERS -> // contains invalid characters
}
```

---

> If you need help, feel free to join our [Discord](https://discord.com/invite/3K9yrZQRmS).