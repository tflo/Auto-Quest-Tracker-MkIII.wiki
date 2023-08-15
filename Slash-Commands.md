# Basic

The base command to call AQT is `/autoquesttracker` or, more convenient, `/aqt`. This command has to precede _every_ command that is listed on this page, separated by a space character. So, for example, when we say "use `e`" or "type `e`", than this actually means "use `/aqt e`".

## Enabling/Disabling AQT

All enabling and disabling happens on a per-char scope. If you disable AQT on char A, it will not affect AQT on char B.

### Enabling

Use `e` or `on` to enable AQT. This also doubles as a force-refresh of the quest tracker, if necessary (as if you had entered a new zone).

### Disabling

#### Default (per session)

Use `d` or `off`. This will disable AQT for the current session. AQT will auto-enable itself when you start a new session.

A new session begins when you login after having been logged out for 20 minutes or more (not with an UI reload or a disconnect).

<details>
<summary>Why we define a session differently</summary>

Unlike as with other addons, a `/reload`, or a disconnect, or a short logout does not mark the end of a session. While technically a UI reload or a disconnect does start a new session, from a player's point of view it would be nonsense to treat those events as new sessions: If the player does an UI reload, he does so because he has not yet finished his session (otherwise he would just log out, right?). A disconnect also doesn't make sense as session end marker, simply because it doesn't happen intentionally.

The purpose of the logout grace time (currently 20 minutes) is to allow you to switch to a different char (e.g. your AH char) without immediately killing your session on the previous char.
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

The point is to minimize the risk of forgetting to re-enable AQT. 

Once you get used to playing with auto-quest tracking, you _will rely_ on seeing every zone-relevant quest from your quest log in the tracker; if you don't see a quest in the tracker, you'll assume that you don't have any open quests for that zone in your log. And… there's nothing more frustrating than realizing later that you've missed out on half of your quest log because the quests for that zone weren't auto-tracked!

Basically, we are providing two types of "snooze" buttons, instead of just one "alarm off" button.
</details>

