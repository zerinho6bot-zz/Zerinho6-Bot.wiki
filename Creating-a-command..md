You've to do a bit more to create a command on Zerinho6 Bot.

## Create a .js file on commands folder

Inside of it should be a ``exports.run`` function, that function will be executed when the command is called.

## Put the name of the command as a key on src/requires.js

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

On ``command_needs.json`` inside ``src/local_storage`` folder you can create a new key with the name of the command, then inside it put a key with the name of "options" and inside of it you can put the follow options:

* userNeed: "permission" 
* needMention: boolean or number
* needArg: boolean or number
* onlyOwner: boolean
* needAttch: boolean or number
* guildOwner: boolean
* specificRole: string"ID" or string"Number"
* specificChannel: Array of string"ID" or string"ID"
* specificGuild: Array of string"ID" or string"ID"
* specificAuthor: Array of string"ID" or string"ID"

Use example:

```JSON
	"newcommand": {
		"options": {
			"needArg": true
		}
	}
```

### After [80cdd12](https://github.com/zerinho6bot/Zerinho6-Bot/commit/80cdd12c6b80fe1fa6ecd228a418ad3314e1b26c) users will be able to see those required permissions, example:

![](https://cdn.discordapp.com/attachments/591080362910679060/613534122333306955/unknown.png)

## Given parameters from run function

For now you have those parameters: ``({bot, message, args, t, zSend, zEmbed, zSendAsync})``

* bot being the client instance
* message being the message object
* args being a message splited for every space
* t being the function to get the translated string, you can learn how to use it [here](https://github.com/zerinho6/Zerinho6-Beta/wiki/Getting-translated-string.).
* zSend being a function that starts typing on the channel, sends the message and stop typing, **it doesn't return the message, it's a void function.**
* zEmbed being a already defined with default values embed.
* zSendAsync being a version of zSend that returns a Promise that's expected to be a message.

## Creating a help to your command

You have done everything, created your command, configured the necessary permissions but there's one thing left, putting it on help command, now, to do this it's quite simple, let's go to src/locales, inside each locale there's the translated string to help like every other command but help have actually a key for every command, example:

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

## Defining who can see the command

[9677c09](https://github.com/zerinho6bot/Zerinho6-Bot/commit/a0d3b00028a6f1623b233d8efb27e73bcdaa94c4) Came with a really good update if you want to make a personal command or defining who can see the comand on the help comand to sync with who can execute the command, **THIS PART ONLY AFFECT WHO CAN SEE THE COMMAND ON HELP, [HERE](https://github.com/zerinho6bot/Zerinho6-Bot/wiki/Creating-a-command./_edit#do-the-command-need-a-permission-or-a-mention) you can define who can use.**

On local_storage there's a new json file called command_availables, inside of it you might see something like this:

```JSON
{
	"all": [
		"tictactoe", "tictactoe-match", "tictactoe-profile",
		"help", "avatar", "bot-invite", "embed", "ping", "ram",
		"render", "serverinfo", "stoptyping", "userinfo", "info", 
		"rpg", "serverstats"
	],
	"every": [
		"tictactoe", "tictactoe-match", "tictactoe-profile",
		"help", "avatar", "bot-invite", "embed", "ping", "ram",
		"render", "serverinfo", "stoptyping", "userinfo", "info", 
		"rpg", "**serverstats**", "_set-language_", "_move_", "_eval_"
	],
	"p.MANAGE_GUILD": ["set-language"],
	"p.MANAGE_MESSAGES": ["move"],
	"owner": ["eval"]
}
```

Looking at first it might be obvius that ``all`` means the commands that everyone can see, ``every`` means literally EVERY command; Please put your new command on this array; Put it on _italic_ if they will always need a special permission or as **bold** if they will only need a permission sometimes, ``owner`` means the commands that only the bot owner can see, now...what the f#@$ does ``p.MANAGE_GUILD`` means?

Well, the new system gives you some really cool powers, you have a lot of prefixes to use on the keys.

### Prefixes

* p. - **Need permission**
* a. - **Specific Author**
* c. - **Specific Channel**
* g. - **Specific Guild**
* r. - **Specific Role**

### Example:

```JSON
{
	"all": [
		"tictactoe", "tictactoe-match", "tictactoe-profile",
		"help", "avatar", "bot-invite", "embed", "ping", "ram",
		"render", "serverinfo", "stoptyping", "userinfo", "info", 
		"rpg", "serverstats"
	],
	"every": [
		"tictactoe", "tictactoe-match", "tictactoe-profile",
		"help", "avatar", "bot-invite", "embed", "ping", "ram",
		"render", "serverinfo", "stoptyping", "userinfo", "info", 
		"rpg", "**serverstats**", "_set-language_", "_move_", "_eval_"
	],
	"p.MANAGE_GUILD": ["set-language"],
        "c.298518634765221890": ["move"],
        "a.265572319609487364": ["eval"],
        "g.298518634765221890": ["lewd"],
        "r.430169839181758474": ["spotlightban"],
        "r.LookYouCanAlsoPutByRoleName,ThisISNOTCaseSensivite": ["lucky"],
	"owner": ["eval"]
}
```

It's like a command ``prefix``.ID(or name for r.), the magic names for now are ``all`` and and ``owner``.

### FAQ

Zerinho6 Bot does not check if the command exist or not it'll show **exactly** what you put here.

Yes, you can repeat the same command on infinite values, but remember, the value must **ALWAYS** be a Array.