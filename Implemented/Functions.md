# Functions

Functions to be invoked in a chatroom are text-based, in response to whomever invokes them. Commands must be preceded with a `!` to be recognized by Smithers. E.g. `!roll 1d20`

##Chat Commands
|Command|Parameters|Return|
|-|-|-|
|ping|_nil_|pong reply|
|pong|_nil_|ping reply|


##Dice Roll Commands
|Command|Parameters|Return|
|-|-|-|
|roll|_nil_|Result of a 1d20 roll|
|roll|'**X**d**Y**'|A list of the results of X rolls of Y-sided dice

##Administrative/Misc Commands
|Command|Parameters|Return|
|-|-|-|
|goodnight|_nil_|Prompts the bot to log off the chat and shut down _(Not yet completely implemented)_
|whisper|_nil_|Prompts the bot to whisper to the invoking user|