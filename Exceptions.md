Exceptions have a somewhat similar purpose as disabling AQT: They help you handle situations where AQT's interference is not desired.

The principal differences are: 

| Method        | Duration                               | Scope        | Affects                                                |
|---------------|----------------------------------------|--------------|--------------------------------------------------------|
| **Disabling AQT** | Session/instance (unless you use `dp`) | Per char     | All quests                                             |
| **Exceptions**    | Permanent                              | Account-wide | Specific quests, specific quest groups, or quest types |




Furthermore, exceptions allow you to assign _different kinds_ of treatment to different quests.

--> **A fully-fledged Exceptions system will be available in v4.** <--

## Available already in v3

In version 3 of AQT you can ignore instance (dungeon and raid) quests.

The command for this is `instances` or `in`.

This is an account-wide setting.
- Enable this to keep the quest tracker free of dungeon quest spam. (Technically, instance quests are on a specific map and have map POIs like any other quest. However, from a player's point of view, these quests aren't tied to a specific zone in the same way as normal quests, as in most cases you enter dungeons via LFG, which is location-neutral.)
- "Ignore" means that instance quests will not be removed from your tracker when you enable this option, but if you remove them, they won't come back when you zone into the quest's map. (And if you put them in the tracker, they will stay there wherever you are).

## Exception system in v4 (upcoming)

### Kinds of exceptions [v4 beta]

There are 3 kinds of special treatment:

- Ignore the quest.
  - As if AQT was disabled for that quest.
- Track the quest always and everywhere.
  - If you manually untrack the quest, AQT will re-track it at the next zone change.
- Never track the quest.
  - If you manually track the quest, AQT will untrack it at the next zone change.

### Ways to assign exceptions

#### Via modifier keys [v4 beta]

AQT hooks into the function that is called when you…

- Shift-click a quest in the quest log (track or untrack quest)
- Shift-click a quest in the quest tracker (untrack quest)

By holding down additional modifier keys while doing this, you can assign an exception to the clicked quest:

| OS      | Never Track | Ignore   | Always Track | Remove Exception |
|---------|-------------|----------|--------------|------------------|
| macOS   | Cmd-Option  | Option   | Cmd          | Ctrl             |
| Windows | –           | Ctrl-Alt | Alt          | Ctrl             |

These modifiers are in addition to the Shift key, which is needed to trigger the track/untrack. So, as an example, to _Always Track_ a quest you would Alt-Shift-click it (on Windows) or Command-Shift-click it (macOS).

#### Assign to quest ID(s) via slash command

- [comes later in v4]


#### Assign to quest type(s) or groups via slash command

- [comes later in v4]
- This will allow you to assign an Exception to…
  - quests of a specific type (e.g. Pet Battle quests (type 102) or Dungeon quests (type 81)
  - to a group of quest IDs that are variants of the "same" quest (e.g. "Aiding the Accord")

- As this is not yet implemented, the legacy method from AQT v2 that allows to ignore all Instance (i.e. Dungeon & Raid) quests is still active (use `/aqt in` to toggle).

### Displaying a list of exceptions

You can print a list of all assigned exceptions with `x`.

This will show you the quest titles, quest IDs, and the kind of exception. You should see something like this (example):

```text
/aqt x -->

Auto Quest Tracker: List of quest exceptions:
The Waking Shores Tour (72481): Ignored
The Waking Shores Advanced Tour (72482): Ignored
Storm Surge (72686): Always tracked
A Worthy Ally: Loamm Niffen (75665): Always tracked
Auto Quest Tracker: You have no quest type exceptions.
```

### Removing exceptions

#### Via modifier keys [v4 beta]

See the table above.

#### Remove from quest ID(s) via slash command

- [comes later in v4]

#### Remove from quest type(s) or groups via slash command

- [comes later in v4]

#### Mass-clearing exceptions [v4 beta]

Use these commands to mass-clear assigned exceptions:

- `exceptionsclearid` or `xcleari` removes all exceptions assigned to quest IDs.
- `exceptionscleartype` or `xcleart` removes all exceptions assigned to quest types.
- `exceptionsclearall` or `xclearall` removes all exceptions.

