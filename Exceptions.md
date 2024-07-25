Exceptions have a somewhat similar purpose as disabling AQT: They help you handle situations where AQT's default behavior is sub-optimal.

The principal differences are: 

| Method        | Duration                               | Scope        | Affects                                                |
|---------------|----------------------------------------|--------------|--------------------------------------------------------|
| **Disabling AQT** | Session/instance (unless you use `dp`) | Per char     | All quests                                             |
| **Exceptions**    | Permanent                              | Account-wide | Specific quests, specific quest groups, or quest types |




Furthermore, exceptions allow you to assign _different kinds_ of quest handling to different quests or quest groups/types.

**A fully-fledged exceptions system ~~will be~~ *is* available in v4.**

~~# Available in v3~~

~~In version 3 of AQT you can ignore instance (dungeon and raid) quests.~~

~~The command for this is `instances` or `in`.~~

~~This is an account-wide setting.~~
~~- Enable this to keep the quest tracker free of dungeon quest spam. (Technically, instance quests are on a specific map and have map POIs like any other quest. However, from a player's point of view, these quests aren't tied to a specific zone in the same way as normal quests, as in most cases you enter dungeons via LFG, which is location-neutral.)~~
~~- "Ignore" means that instance quests will not be removed from your tracker when you enable this option, but if you remove them, they won't come back when you zone into the quest's map. (And if you put them in the tracker, they will stay there wherever you are).~~
~~- Once the exceptions by quest type are fully implemented (probably with v4.1), this command will be deprecated. Use regular exceptions by type instead. (Description see below.)~~

# Exception system in v4

## Kinds of exceptions

AQT's default quest handling is "track the quest when we are in the quest's zone, remove it from the tracker when we leave". You can change this by assigning an exception to an individual quest or a quest group. There are 3 types of exceptions:

- **Ignore:**
  - The quest will behave as if AQT wasn't loaded for that quest.
- Always Track:
  - The quest will always be in the quest tracker, from the moment you pick it up until completion. Even if you remove it manually, AQT will track it again the next time you zone out.
  - Very useful for quests with progress that you want to keep track of wherever you are.
- **Never Track:**
  - The quest will immediately be removed from the tracker. If you manually add it to the tracker, it will be removed again at the next zone change.

Basically, _Never Track_ and _Always Track_ can also be achieved with _Ignore_: If you have set a quest to be ignored, and then remove it from the tracker, it will never come back automatically. If you have set a quest to be ignored, and then manually add it to the tracker, it will stay there.

The advantage of _Never Track_ and _Always Track_ is that…
- The behavior will be active for all your toons, without the need to manually add or remove the quest from the tracker,
- You can manually track/untrack the quest temporarily, and it will automatically disappear/reappear in the tracker according to its setting,
- It protects you from the occasional Blizz quirk where a manually tracked quest mysteriously disappears from the tracker.

## Ways to assign exceptions

### Via modifier keys

AQT hooks into the function that is called when you…

- Shift-click a quest in the quest log (track or untrack quest)
- Shift-click a quest in the quest tracker (untrack quest)

By holding down additional modifier keys while doing this, you can assign an exception to the clicked quest:

| OS      | Never Track | Ignore   | Always Track | Remove Exception |
|---------|-------------|----------|--------------|------------------|
| macOS   | Cmd-Option  | Option   | Cmd          | Ctrl             |
| Windows | –           | Ctrl-Alt | Alt          | Ctrl             |

These modifiers are _in addition to the Shift key,_ which is needed to trigger the track/untrack. So, as an example, to _Always Track_ a quest you would Alt-Shift-click it (on Windows) or Command-Shift-click it (macOS).

Don't worry when you forgot the correct modifier key; you always get a feedback of what you've done in the chat console.

Since Windows has only 3 modifier keys, there is no combo for Never Track on Windows. But, as described above, the Never Track behavior can be simulated by setting the quest to Ignore and then removing it from the tracker (and when you Shift-Ctrl-Alt-click the quest in the tracker, it will be instantly removed due to the Shift key).

### Assign via slash command

The slash command has this syntax:

`/aqt <command> <argument>`

\<command\> is the kind of exception you want to assign, \<argument\> is the target.

#### Available commands (kinds of exceptions)

- `a`: Always track
- `n`: Never track
- `i`: Ignore
- `r`: Remove exception

#### Allowed arguments (targets)

- A named _group of quest IDs._ This can be…
  - variants of the "same" quest (e.g. "Aiding the Accord", "Replenish the Reservoir")
  - quests that are somewhat similar or have a thing in common (e.g Dragonriding race quests like "Waking Shores Tour" and friends)
- Quests of a _specific type_
- Quest _headers_ (this is a special thing and needs an additional argument `h`, explained further below).

##### Named groups of quest IDs

- `ata`: "Aiding the Accord" quest IDs (currently 12 quest IDs); legacy
- `lh`: "Last Hurrah" quest IDs (currently 3 quest IDs)
- `awaln`: "A Worthy Ally: Loamm Niffen" (this is just a single quest)
- `awadw`: "A Worthy Ally: Dream Wardens" (this is just a single quest)
- `awa`: "A Worthy Ally (2 quests: Loamm Niffen & Dream Wardens)
- `dr`: Dragonriding race quests (9 quest IDs, e.g. "The Waking Shores Tour", "The Waking Shores Advanced Tour")
- `rtr`: "Replenish the Reservoir" quest IDs for the 4 covenants (Shadowlands)
- `car`: "Catch and Release" quest IDs (6)

These groups are nothing more than _predefined sets of quest IDs,_ and assigning an exception to a group is exactly the same as assigning it to each contained quest ID individually, just less work for you. For example, you could set the `dr` group to Never Track and later remove 2 of the 8 quest IDs from the exception via Ctrl-Shift-click. AQT will not reassign the group itself, it will just leave it as it is. This is intentional behaviour.

Feel free to make suggestions for more predefined groups in the [Issues](https://github.com/tflo/Auto-Quest-Tracker-MkIII/issues) or [Discussions](https://github.com/tflo/Auto-Quest-Tracker-MkIII/discussions)!

##### Quest types

- `dung`: type 81 (Dungeon quests)
- `raid`: type 62 (Raid quests)
- `prof`: type 267 (Profession quests)
- `pet`: type 102 (Pet Battle quests)
- `pvp`: type 255 (PvP quests)

Quest types are assigned to quests by Blizzard. This can be a problem, as we know that the Blizz guys aren't the brightest when it comes to categorizing things (see item types!). That being said, it seems types 62, 81, and 102 are fairly consistently assigned. This seems to be also true for type 267 in Dragonflight, but I haven't checked it with older expansion's profession quests. I haven't tested type 255 at all, as I don't do much PvP.

#### Some examples

- `/aqt a ata` assigns the _Always Track_ exception (`a`) to the "Aiding the Accord" quest group (`ata`).
- `/aqt n dung` assigns the _Never Track_ exception (`n`) to all quests of type 81 "Dungeon" (`dung`).
- `/aqt i dr` assigns the _Ignore_ exception (`i`) to all Dragonriding race quests (`dr`).

It is possible to assign different exceptions to the same quest: For example, you have set type 62 "Dungeon quests" to Always Track (`/aqt a dung`) and then you assign a different exception to a specific dungeon quest (e.g. via modified-click). Nothing bad will happen in this case, but we do not recommend to do this, because AQT's behavior with contradicting exceptions is not really defined. (Currently, the precedence is Ignored > Always Track > Never Track, but this may change with future modifications.)

#### Special case: Quest headers

This is a bit special because there are no predefined arguments you can enter, i.e. it accepts any text you enter (including typos!). 

So to avoid accidental entries due to misspelled type or group names, you need to add the `h` flag after the exception command. This tells AQT to accept all subsequent text exactly as entered, including spaces, and treat it as an arbitrary quest header string.

Quest headers are the gray, collapsable "group names" you see in your quest log:

<img width="319" alt="WoWScrnShot_082523_215118 copy" src="https://github.com/tflo/Auto-Quest-Tracker-MkIII/assets/1410282/f9232ba4-ad16-4242-8c1c-3088fafa163e">

So, to enter a header from the image, you would for example type:

`/aqt a h Tournament`

This will apply the _Always Track_ exception (`a`) to all quests listed (now or in the future) under the "Tournament" header.

`/aqt i h Borean Tundra`

This will apply the _Ignore_ exception (`i`) to all quests listed (now or in the future) under the "Borean Tundra" header.

If you have misspelled a header, just use `r` to remove it: `/aqt r h Turnamment`.

The "Tournament Quest" header is a very good example of **the usefulness of header exceptions**:

When you move through the subzones of Icecrown, AQT would normally untrack the Tournament quests that are not in Icecrown, and vice versa when you leave Icecrown. You could manually "fix" them in the tracker, either by manually re-tracking them, or by modifier-clicking to always track each of the quests. You would need to repeat the first method every day, and the second once for each different quest.

Adding the "Tournament" header to your Always Track exceptions solves this problem once and for all – and for all toons.

_Note:_ In Dragonflight, most or all of the quests under the "Profession" header are also all quests of type "267". In this or similar cases, avoid assigning an exception by type and an exception by header at the same time.


## Displaying the list of active exceptions

You can print a report of all assigned exceptions with `x`.

This will show you the quest titles, quest IDs, and the kind of exception. You should see something like this (example):

```text
/aqt x -->

Auto Quest Tracker: Active exceptions by quest ID:
Aiding the Accord: Researchers Under Fire (75860): Always Tracked
Aiding the Accord: The Hunt is On (72373): Always Tracked
Aiding the Accord: The Isles Call (72375): Always Tracked
Aiding the Accord: Sniffenseeking (75859): Always Tracked
Aiding the Accord: Time Rift (77254): Always Tracked
Aiding the Accord: Suffusion Camp (75861): Always Tracked
Aiding the Accord (70750): Always Tracked
Aiding the Accord: Dragonbane Keep (72374): Always Tracked
Aiding the Accord: Zskera Vaults (75259): Always Tracked
Aiding the Accord: A Feast For All (72068): Always Tracked
A Worthy Ally: Loamm Niffen (75665): Always Tracked
Spoiling For A Fight (58454): Never Tracked
Eggs in Abundance (72664): Never Tracked
Replenish the Reservoir (61981): Always Tracked
Replenish the Reservoir (61982): Always Tracked
Replenish the Reservoir (61983): Always Tracked
Replenish the Reservoir (61984): Always Tracked
Storm Surge (72686): Always Tracked
Auto Quest Tracker: Active exceptions by quest TYPE:
267 (Profession Quests): Always Tracked
Auto Quest Tracker: Active exceptions by quest HEADER:
"Tournament": Always Tracked
```

## Removing exceptions

### Via modifier keys

See the [modifier keys table](https://github.com/tflo/Auto-Quest-Tracker-MkIII/wiki/Exceptions#via-modifier-keys-v40) above.

### Via slash command

The command to remove an exception is `r`. The syntax is the same as described above, e.g. `/aqt r dung`.

### Mass-clearing exceptions

Use these commands to mass-clear assigned exceptions:

- `exceptionsclearid` or `xcleari` removes all exceptions assigned to quest IDs.
- `exceptionscleartype` or `xcleart` removes all exceptions assigned to quest types.
- `exceptionsclearheader` or `xclearh` removes all exceptions assigned to quest headers.
- `exceptionsclearall` or `xclearall` removes _all_ exceptions.

Example: `/aqt xcleart` wipes the table where the exceptions assigned to quest types are stored.