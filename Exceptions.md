Exceptions have a somewhat similar purpose as disabling AQT: They help you handle situations where AQT's interference is not desired.

The principal differences are: 

|               | Duration                               | Scope        | Affects                                                |
|---------------|----------------------------------------|--------------|--------------------------------------------------------|
| Disabling AQT | Session/instance (unless you use `dp`) | Per char     | All quests                                             |
| Exceptions    | Permanent                              | Account-wide | Specific quests, specific quest groups, or quest types |




Furthermore, exceptions allow you to assign _different kinds_ of treatment to different quests.

--> **A fully-fledged Exceptions system will be available in v4.** <--

## Available already in v3

In version 3 of AQT you can ignore instance (dungeon and raid) quests.

The command for this is `instances` or `in`.

This is an account-wide setting.
- Enable this to keep the quest tracker free of dungeon quest spam. (Technically, instance quests are on a specific map and have map POIs like any other quest. However, from a player's point of view, these quests aren't tied to a specific zone in the same way as normal quests, as in most cases you enter dungeons via LFG, which is location-neutral.)
- "Ignore" means that instance quests will not be removed from your tracker when you enable this option, but if you remove them, they won't come back when you zone into the quest's map. (And if you put them in the tracker, they will stay there wherever you are).

## Exception system in v4 (upcoming)

There are 3 kinds of special treatment:

- Ignore the quest.
  - As if AQT was disabled for that quest.
- Track the quest always and everywhere.
  - If you manually untrack the quest, AQT will re-track it at the next zone change.
- Never track the quest.
  - If you manually track the quest, AQT will untrack it at the next zone change.


