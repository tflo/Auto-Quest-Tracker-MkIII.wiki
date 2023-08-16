Auto Quest Tracker Mk III is the continuation of a [continuation](https://github.com/gamer-angel05/AutoQuestTracker) (last version: Jan 2021) of the [original Auto Quest Tracker](https://www.curseforge.com/wow/addons/auto-quest-tracker) addon (last version: Jan 2018).

_If you're not familiar with the original Auto Quest Tracker:_  

What it does is basically move the quests that belong to your current zone into the quest tracker, and move them out when you leave the zone. If you manually add a quest to the tracker (Shift-click in the quest log), AQT will respect that and leave the quest in the tracker. 

Quest checks are triggered by any of these events:

- `ZONE_CHANGED`
- `ZONE_CHANGED_NEW_AREA`

To avoid congestion with other processes or addons responding to these events, AQT delays its checks by 3 seconds. AQT is also throttle-protected against multiple ZONE_CHANGED events in quick succession (this can happen when you are moving along a zone boundary, or due to server communication glitches). This means that you should never see a CPU usage spike or frame rate drop caused by AQT.

When you're in combat, it doesn't do any checks at all.

The addon works with most known quest trackers, like [Quester](https://www.curseforge.com/wow/addons/quester), [Kaliel's Tracker](https://www.curseforge.com/wow/addons/kaliels-tracker) and of course Blizz's built-in quest tracker. If using with Kaliel's Tracker, make sure to have Kaliel's Auto Zone feature disabled.
