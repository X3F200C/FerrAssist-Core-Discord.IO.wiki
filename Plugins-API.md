# Plugin API

## File Structure

module.exports must be Actual JSON

### Command Structure

Help Page (HelpPage, Object)

* Title (Name of the Command, String)
* Syntax (How to Use the Commmand, String)
* Description (an Explanatory Description of What the Command Does, String)

Permission to Verify (TestPermission, HexaDecimal Number)

* See [Discord Developer Documentation => Permissions](https://discordapp.com/developers/docs/topics/permissions#permissions-bitwise-permission-flags)

Command Code (Exec, Function)

* Arguments : Bot, Prefix, Command, Arguments, ChannelID, UserID, Message, Event

## Example

```
module.exports = {
    "Handlers": {
        "Commands": {
            "helloworld": {
                "HelpTopic": {
                    "Title": "helloworld",
                    "Syntax": "helloworld",
                    "Description": "Hello World Command"
                },
                "TestPermission": 0x00000800,
                "Exec": function (Bot, Prefix, Command, Arguments, ChannelID, UserID, Message, Event) {
                    Bot.sendMessage({
                        "to": ChannelID,
                        "typing": true,
                        "message": "Hello <@" + User + ">. "
                    });
                }
            }
        }
    }
};
```