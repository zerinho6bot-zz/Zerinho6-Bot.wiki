You've to do a bit more to create a command on Zerinho6 Bot.

## Create a .js file on commands folder

Inside of it should be a ``exports.run`` function, that function will be executed when the command is called.

## Put the name of the command as a key on requires.js

Example:

```JavaScript
module.exports = {
	//commands
	"set-language": require("./commands/set-language.js"),
	ram: require("./commands/ram.js"),
	avatar: require("./commands/avatar.js"),
	help: require("./commands/help.js"),
	ping: require("./commands/ping.js"),
	tictactoe: require("./commands/tictactoe.js"),
	"tictactoe-profile": require("./commands/tictactoe-profile.js"),
	"tictactoe-match": require("./commands/tictactoe-match.js"),
	embed: require("./commands/embed.js"),
        newcommand: require("./commands/newcommand")
};
```
~~Hey, if the command is spaced with "-" like set-language, put it as string~~

## Do the command need a permission? Or a Mention?

On ``command_needs.json`` inside ``local_storage`` folder you can create a new key with the name of the command, then inside it put a key with the name of "options" and inside of it you can put the follow options:

* userNeed: "permission" 
* needMention: boolean
* needArg: boolean
* onlyOwner: boolean
* needAttch: boolean

Use example:

```JSON
	"newcommand": {
		"options": {
			"needArg": true
		}
	}
```

## Given parameters from run function

For now you have those parameters: ``({bot, message, args, t, zSend, zEmbed})``

* bot being the client instance
* message being the message object
* args being a message splited for every space
* t being the function to get the translated string, you can learn how to use it [here](https://github.com/zerinho6/Zerinho6-Beta/wiki/Getting-translated-string.).
* zSend being a function that starts typing on the channel, sends the message and stop typing, **it doesn't return the message, it's a void function.**
* zEmbed being a already defined with default values embed.