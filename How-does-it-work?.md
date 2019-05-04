# Go straight or make curves?

Zerinho6 Bot like his friend [Switchblade](https://github.com/SwitchbladeBot/switchblade) do a really long path to make sure that everything is okay to reach the command but this can be hard to follow while trying to use it for the first time, so here I'll try to explain everything I can about where how and why things happens...**line by Line.**

## Requiring...a folder?

We are going to start on the ``message.js`` since there's really nothing important on bot.js.

```JavaScript
const { COMMAND_UTILS, LANGUAGE_UTILS, MESSAGE_UTILS } = require("./Utils"),
COMMANDS = COMMAND_UTILS.getCommandList();
```
If you don't know what's happening here, it's okay, not everyone uses [object destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#Object_destructuring), click on object destructuring then come back.

All done? Time to explain, obviusly we are exporting the follow variables: COMMAND_UTILS, LANGUAGE_UTILS and MESSAGE_UTILS...but from where you might ask? Well, that was a really big question that I had while looking at [Switchblade](https://github.com/SwitchbladeBot/switchblade) code, "How are you requiring a folder?".

What's hapenning is that when you "require a folder" like that, it'll, **by default**, search for a index.js on to the "required" folder, you can see that I'm getting the values from the index.js inside of Utils folder just by opening it and seeing that it have the exact variables that i need:

```JavaScript
module.exports = {
	COMMAND_UTILS: require("./commandUtils.js"),
	LANGUAGE_UTILS: require("./languageUtils.js"),
	MESSAGE_UTILS: require("./messageUtils.js"),
	STORAGE_UTILS: require("./storageUtils.js"),
	USER_UTILS: require("./userUtils.js")
};
```
Now we know what the first and second line of message.js is doing!

1. Getting the variables COMMAND_UTILS, LANGUAGE_UTILS and MESSAGE_UTILS from Utils/index.js which value is a require to the respective file.

2. Executing the function ``getCommandList`` from COMMAND_UTILS and putting the value on a constant called COMMANDS.

Now on the next line we create a exports.run which the value is a function that have message as parameter, going for the first line of the function we have this:

## Checking if we want that message.

```JavaScript
	if (message.author.bot || !message.content.toLowerCase().startsWith(process.env.PREFIX) || message.channel.type === "dm" || !message.channel.permissionsFor(this.user.id).has("SEND_MESSAGES")) {
		return;
	}
```

What this does is that it checks if the message.author is a bot, if the message doesn't start the bot prefix, if the channel type is a DM or if the bot doesn't have permission to send messages to the channel.

If any of those conditions happens to be true, the bot will cancel and do nothing related to that message.

```JavaScript
	const args = message.content.split(" "),
	commandName = args[0].slice(process.env.PREFIX.length).toLowerCase();
	
	if (!commandName) {
		return;
	}

	if (!COMMANDS.includes(commandName)) {
		return;
	}
```

Here we have the famous variable that almost every bot dev uses, ``args`` and commandName, first we check "if there's a commandName on the message", like: "prefixcommandName", we cut the prefix by the prefix length and check if there's a commandName after that, now we finally use the COMMANDS constant to check if the commandName is equal to any.

## Configuring everything.
```JavaScript
	const { guildLanguage } = require("./local_storage"),
	SetUpT = new LANGUAGE_UTILS.SetUpT(),
	setT = SetUpT.setT(guildLanguage[message.guild.id] ? guildLanguage[message.guild.id].language : process.env.LANGUAGE),
	T = SetUpT.t,
	PermissionStr = COMMAND_UTILS.checkCommandPermissions(message, commandName, T.bind(SetUpT)),
	UserCD = MESSAGE_UTILS.applyCooldown(message.author.id),
	zEmbed = MESSAGE_UTILS.zerinhoEmbed(message.member),
	zSend = MESSAGE_UTILS.zerinhoConfigSend(message, T.bind(SetUpT));
```

Oh.., that's big, well, we start creating a constant exports guildLanguage from local_storage/index.js which's a JSON file that stores personal guild languages, we create a SetUpT constant which value is a class from Utils/language_utils.js also called SetUpT, another constant called setT which uses a function from SetUpT called setT which will set the language that the bot will use for the command after that we create a T constant which value is a anotehr function from SetUpT called t.

Now finally getting out of language things, we create a constant called PermissionsStr that's executing a function from COMMAND_UTILS called ``checkCommandPermissions`` which you check the requirements for that command to work, [there's a wiki page for that](https://github.com/zerinho6bot/Zerinho6-Bot/wiki/Creating-a-command.#do-the-command-need-a-permission-or-a-mention).

We create a constant called UserCD which executes the function ``applyCooldown`` from MESSAGE_UTILS that will check if the user in com Cooldown, if not it'll apply.

And finally we create zEmbed and zSend that are ``special z functions`` that helps a lot for the creation of commands, ``zEmbed`` is a embed with default values already defined, ``zSend`` is the same as message.js but it start typing before sending the message and stop after that.

That was a lot wasn't it? But almost everything is self-explanatory, like, we the function that return the command list is literally called ``getCommandList`` and it's on COMMMAND_UTILS, it's nothing random like ``GCL_JE``, I always try my best to create a name that already explains a lot about what the function does.

## Is User on CD?

```JavaScript
if (UserCD > 0) {
		if (UserCD === 4) {
			zSend(`${SetUpT.t("utils:cooldownWarning")} ${process.env.COOLDOWN/1000} ${SetUpT.t("utils:seconds")}`);
		}
		return;
	}
```

UserCD returns a number related to the user CD(If you don't know what I'm trying to say with "CD", it means cooldown), 0 being that it doesn't have a CD and it's good to go, 4 being that it's on CD, the command won't be execute and it'll warn the user and 3 being that it's on CD, it was warned but still trying to use the command, it that case the bot will do nothing and cancel the command.

## Give me embed permission! Pls!

```JavaScript
	if (!message.channel.permissionsFor(this.user.id).has("EMBED_LINKS")) {
		zSend("utils:needEmbedLinks", true);
		return;
	}
```

I guess literaly 99% of the Zerinho6 Bot commands uses embed so we ask for EMBED_LINKS permission if we don't have already.

## Let's launch the command! Or ask for more..

```JavaScript
	if (!PermissionStr.length > 0) {
		COMMAND_UTILS.getCommandRequirer(commandName).run({
			bot: this,
			message,
			args: args.slice(1),
			t: T.bind(SetUpT),
			zSend,
			zEmbed
		});
	} else {
		zSend(PermissionStr);
	}
```

Finally, PermissionStr returns a string if there's some requirement of the command that wasn't followed, it'll return a empty string if everything is fine, if everything is fine, it'll execute the function ``getCommandRequirer`` from COMMAND_UTILS which will search for the variable of the command by the commandName on requires.js and execute the exports run of it, giving as argument: bot, message, args, t, zSend and zEmbed, if there's something wrong, it'll reply with a message saying what requirement still need to be follow.

And that's how Zerinho6 Bot works, basically, I mean, there's a lot of Wiki Pages for you to read yet, good luck.