## Your Chat Console is your UI

AQT has no "graphical" user interface and does not use AceGUI.

All input and feedback happens in the chat console:

- You manipulate AQT's settings via simple slash commands.
- There is basic in-game help available via `/aqt h`.
- Any information you request is printed to the chat console.
- Automatic messages and confirmations are printed to the chat console.

## Base Command for Everything: `/aqt`

The base command to communicate with AQT is `/autoquesttracker` or, more convenient, `/aqt`:

- This command has to precede _every_ command that is listed in this wiki, separated by a space character. 
- So, for example, when we say "use `e`" or "type `e`", then this actually means "use `/aqt e`".

If you type `/aqt` without any additional command, it prints a short status message.

## Other generic commands

### `loadingmessage`

Toggles the printing of a message after login/reload. This is not a silly message like the usual "Hello, addon loaded successfully", but it contains useful information:

- If AQT is enabled, or disabled for the session, disabled for the instance, or permanently disabled.
- If there are Exceptions active that prevent quests from being auto-tracked.[^1]

### `help` or `h`

Prints the help text with all available commands. The new commands of v4 are not yet included.

This will be extended to contain info about available Exceptions, and available quest ID groups and quest types you can assign the Exceptions to. For the moment, please refer to the [Exceptions section](https://github.com/tflo/Auto-Quest-Tracker-MkIII/wiki/Exceptions) of this wiki.

---

[^1]: Currently, it shows only if instance quests are ignored, as the new Exceptions system in v4 is not yet completely implemented.

