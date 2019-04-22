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

## Creating a help to your command

You have done everything, created your command, configured the necessary permissions but there's one thing left, putting it on help command, now, to do this it's quite simple, let's go to locales, inside each locale there's the translated string to help like every other command but help have actually a key for every command, example:

```JavaScript
		"avatar": {
			"description": {
				"argumentOptions": {
					"server": "Shows the guild icon.",
					"mention": "Shows the mentioned user avatar.",
					"nothing": "Shows your avatar."
				},
				"actualDescription": "Shows a avatar."
			},
			"image": "https://cdn.discordapp.com/attachments/499671331021914132/562747491250995200/unknown.png"
		},
		"help": {
			"description": {
				"argumentOptions": {
					"command": "Basicly shows a manual of the command.",
					"nothing": "Shows prefix and command list."
				},
				"actualDescription": "Shows the list of commands and the manual of the command if ya gave any as argument."
			},
			"image": "https://cdn.discordapp.com/attachments/499671331021914132/566587422859722782/unknown.png"
		}
```

To make one for your command you would need to follow the same template as those, so let's make one.

The name of our command'll still be ``newcommand``.

```JSON
		"newcommand": {
			"description": {
				"argumentOptions": {
					"nothing": "I gonna make something even without argument"
				},
				"actualDescription": "Here's a complete description of what this command does"
			},
			"image": "Here's a image link that shows me using the command."
		}
```

Now I gonna explain everything, ``description`` is everything that'll be on the _embed description of the *help* reply_, inside of it there's ``argumentOptions`` and ``actualDescription`` and outside of ``description`` there's ``image``.

Inside of ``argumentOptions`` you can put any key that have been translated inside of the ``help`` key, for example:

![](https://cdn.discordapp.com/attachments/490329576300609538/569952257798569984/unknown.png)

You can get anything inside the red box, **but only what's inside of it**.

And what's inside of the red box, you can put **as a key** inside ``argumentOptions`` and the value is what the command'll do with that argument, for example:

![](https://cdn.discordapp.com/attachments/490329576300609538/569955488733593630/unknown.png)

The help command WON'T put directly what's on the key, it'll search for what that key was translated by inside of the ``help`` key.

If you want to make another key to use, you'll need to translated that key for help in all language files.