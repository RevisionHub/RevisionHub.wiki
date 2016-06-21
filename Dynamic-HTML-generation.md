One of the most important features of the RevisionHub code is the dynamic HTML generation. All commands take the form `%command_name%`, and are calculated on load.

The code for the map of conversions is <a href="https://github.com/RevisionHub/Page/blob/master/Program.fs#L7">here</a> (Page/Program.fs ```val conversions : list\<string,bool*(unit\->string)>```). Each entry of the conversions takes the form `command_name, (redo, generation_function)`

This is a list of all the commands, followed by a short desciption of what they do:

Command|Desciption|Redo|Status
---|---|---|---
`%%%`|a percent character|false|Done
`%time_generated%`|the time that the generation function was first called for time_generated|false|Done
`%username%`|the username of the user who requested the page|false|WIP
`%password%`|the Base64 encoded value of the SHA2-512 hash of the password|false|TMP