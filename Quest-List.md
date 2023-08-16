Mainly used as a debugging tool (and as a resource to better understand the quest log API), it can also provide useful information for the player.

The quest list shows all quests currently in the quest log, including headers and hidden quests, along with detailed information for each quest. You can print the quest list with `/aqt q`.

The currently provided info (subject to change):

- questIndex
- isHeader
- isHidden
- isWorldQuest
- isCalling
- questTitle
- questId
- level
- questType
- isOnMap
- hasLocalPOI
- frequency (daily/weekly)
- watchType (0/1)
- isTask
- isBounty
- isStory
- startEvent
- isImportant
- isQuestReplayable
- isQuestReplayedRecently
- isRepeatableQuest
- isQuestTrivial
- isComplete
- readyForTurnIn
- accountQuest

To save space, a property is only shown if it evaluates to true (or in some cases to not nil or not zero). For example, the quest type is only shown if it is not `0`, since `0` corresponds to "normal" or "uncategorized", which is not very interesting.

Examples:

<img width="541" alt="WoWScrnShot_081623_054608 copy" src="https://github.com/tflo/Auto-Quest-Tracker-MkIII/assets/1410282/6dbbd366-370c-45d2-ab37-507423d7ba8a">

<img width="540" alt="WoWScrnShot_081623_141820 copy" src="https://github.com/tflo/Auto-Quest-Tracker-MkIII/assets/1410282/08be1725-c521-4488-be68-2d7ea7671d2d">


