One of the most important features of the RevisionHub code is the dynamic HTML generation. All commands take the form `%command_name%`, and are calculated on load.

The code for the map of conversions is <a href="https://github.com/RevisionHub/Page/blob/f965b7ac4c45d516e2408585a486e505bd5de100/Program.fs#L7">here</a> (Page/Program.fs val conversions : Map<string,bool*(unit->string)>). Each entry of the conversions takes the form `command_name, (redo, generation_function)`

This is a list of all the commands, followed by a short desciption of what they do:

Command|Desciption|Redo
---|---|---
`%%%`|a percent character|false
`%time_generated%`|the time that the generation function was first called for time_generated|false
`%username%`|the username of the user who requested the page (WIP)|false
`%password%`|the password of the user who requested the page (TEMP)|false