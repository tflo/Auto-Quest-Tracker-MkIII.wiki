Unsorted things that are planned or in work:

### Recently done:

- [x] Add quest frequency (daily, weekly) to quest list (`q`)
- [x] Add even more (useful) info to quest list (`q`)

### In work or next:

- [ ] ~~I'm currently evaluating whether to switch from the slash-command-based settings UI to a graphical Ace UI (with checkboxes and dropdown menus, etc.).~~
  - ~~Adding Exclusions for quest ID groups and quest types will lead to a significant increase in slash commands, which may be hard to remember for the user:~~
    - ~~E.g. `/aqt a ata` for 'always track quest IDs of the "Aiding the Accord" group'~~
    - ~~E.g. `/aqt i prof` for 'ignore quests of type "Profession" (267)'~~
  - ~~Basically, I don't like dependencies on the Ace stuff, but an AceGUI for such settings might be more convenient here.~~
  - ~~I would appreciate your feedback on this! (You can use the [Discussions](https://github.com/tflo/Auto-Quest-Tracker-MkIII/discussions).)~~
- [ ] Add version info to help text

### Near future:

- [ ] Add warnings to the loading message and status report, if there are any quests set to _Ignore_ or _Never Track_
- [ ] If not switching to AceGUI, then add Exclusions via slash commands, which means:
  - [x] Overhaul the slash command system
  - [x] Quest ID exceptions via slash command
  - [x] Quest type exceptions via slash command (Dungeon, Raid, Profession, PvP, Pet Battle)
  - [x] Quest group exception presets (e.g. "AtA" group that contains all quest IDs of the "Aiding the Accord" weeklies)
  - [ ] Proper help text for all the new exceptions slash commands …sigh
- [ ] Add the possibility to dynamically assign Exceptions to all members of a quest header
- [ ] _Maybe_ add the possibility to assign Exceptions to all weeklies/dailies by frequency tag (is this useful?).

### Future:

- [ ] Properly colorize and format the Exceptions report

### Someday:

- [ ] \<placeholder\>
