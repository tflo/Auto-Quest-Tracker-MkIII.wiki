# Basic

The base command to call AQT is `/autoquesttracker` or, more convenient, `/aqt`. This command has to precede _every_ command that is listed on this page, separated by a space character. So, for example, when we say "use `e`" or "type `e`", than this actually means "use `/aqt e`".

## Enabling/Disabling AQT

All enabling and disabling happens on a per-char scope. If you disable AQT on char A, it will not affect AQT on char B.

### Enabling

Use `e` or `on` to enable AQT. This also doubles as a force-refresh of the quest tracker, if necessary (as if you had entered a new zone).

### Disabling

Temporarily disabling AQT can be useful for example if you have a bunch of quests that you want to keep focused as you move back and forth between adjacent zones. You could also just re-track the quests manually (AQT allows this and keeps them tracked), but this can get tedious.

It can also be useful if you simply have too many quests that technically belong to your zone, but you're not interested in at the moment.

What happens when you disable AQT is that the two main events become unregistered, i.e. this is close to unloading the addon, but without the need to reload.

#### Default (per session)

Use `d` or `off`. This will disable AQT for the current session. AQT will auto-enable itself when you start a new session.

A new session begins when you login after having been logged out for 20 minutes or more (not with an UI reload or a disconnect).

<details>
<summary>Why we define a session differently</summary>

Unlike other addons, a `/reload', a disconnect or a short logout does not mark the end of a session. While – technically – a UI reload or disconnect does start a new session, from the player's point of view it would make no sense to treat these events as new sessions: When the player reloads the UI, they are doing so precisely because they have not yet finished their session (otherwise they would just log out, right?). A disconnect also makes no sense as a session end marker, simply because it doesn't happen on purpose.

The purpose of the logout grace period (currently 20 minutes) is to allow you to switch to a different char (e.g. your AH char) without immediately killing your session on the previous char.

</details>

#### Current map instance

Use `di` or `offi` to disable AQT until you leave the map instance. Map instances are usually separated by a loading screen.

This can be used to disable AQT for example only in the current dungeon, or scenario, or continent. After the next loading screen (e.g. leaving the dungeon, or using a teleport/portal), AQT will auto-enable itself.

#### Permanently

Use `dp` or `offp` to disable AQT for good on the current char. With that, there is no auto-reenabling. You'll have to use `e` or `on` to enable AQT again.

This is pretty close to unloading AQT entirely, and was the default disabling method in older versions of AQT.

<details>
<summary>Why do we have so many different disabling methods?</summary>

If you are new to AQT, you may wonder why there is a *Disable per Session* and a *Disable per Instance* instead of just a simple *Disable*.

The point is to minimize the risk of forgetting to re-enable AQT. Forgetting to re-enable AQT is not good because:

Once you get used to playing with auto-quest tracking, you _will rely_ on seeing every zone-relevant quest from your quest log in the tracker; if you don't see a quest in the tracker, you'll assume that you don't have any open quests for that zone in your log. And… there's nothing more frustrating than realizing later that you've missed out on half of your quest log because the quests for that zone weren't auto-tracked!

Basically, we are providing two types of "snooze" buttons, instead of just one "alarm off" button.
</details>

