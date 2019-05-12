# Go straight or make curves?

Zerinho6 Bot like his friend [Switchblade](https://github.com/SwitchbladeBot/switchblade) do a really long path to make sure that everything is okay to reach the command but this can be hard to follow while trying to use it for the first time, so here I'll try to explain everything I can about where how and why things happens...**line by Line.**

## We only work when needed

Starting on ``bot.js``, we have our basic lines, first we start the ``dotenv`` module so we can acess the ``.env`` file, loads discord.js..etc, the only thing that matters here is on the message event.

```JavaScript
Bot.on("message", (message) => {
	if (message.author.bot || !message.content.startsWith(process.env.PREFIX) || message.channel.type === "dm" || !message.channel.permissionsFor(Bot.user.id).has("SEND_MESSAGES") || !message.content.split(" ").slice(process.env.PREFIX.length)) {
		return;
	}
	require("./message.js").run(Bot, message);
});
```
If you have seen the code before, we moved the check from message.js, this way we don't do a 500 require per/message only to see that it doesn't start with the prefix or if the author is a bot or any check that you can see me doing here.

As for the exports.run on message.js we pass Bot and message objects.

## Requiring...a folder?

We are going to start on the ``message.js`` since there's really nothing important on bot.js.

```JavaScript
const { COMMAND_UTILS, LANGUAGE_UTILS, MESSAGE_UTILS } = require("./Utils");
const { guildLanguage } = require("./local_storage");
const SetUpT = new LANGUAGE_UTILS.SetUpT();
const COMMANDS = COMMAND_UTILS.getCommandList();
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
Now we know what's happening on those lines with {}, after that we start the class SetUpT from LANGUAGE_UTILS and get the command list.

Now going inside the function..

## Checking if we want that message.

```JavaScript
	const args = message.content.split(" ");
	const commandName = args[0].slice(process.env.PREFIX.length);

	if (!COMMANDS.includes(commandName)) {
		return;
	}
```

Just a basic check if the command name("ze.thisIsCommandName") is equal to any command that we have on our command List.

## Configuring everything.
```JavaScript
	const setT = SetUpT.setT(guildLanguage[message.guild.id] ? guildLanguage[message.guild.id].language : process.env.LANGUAGE);
	const T = SetUpT.t.bind(SetUpT);
	const UserCD = MESSAGE_UTILS.applyCooldown(message.author.id);
	const zSend = MESSAGE_UTILS.zerinhoConfigSend(message, T);
```

``setT`` is a function that changes the language that the bot'll get string from for the command, if the guild doesn't have a defined language, it'll get the default defined on the .env file.

``T`` Is literaly the translate function that will help you to get the strings from the language files. 

We create a constant called UserCD which executes the function ``applyCooldown`` from MESSAGE_UTILS that will check if the user in com Cooldown, if not it'll apply.

And finally we create zSend that are part of ``special z functions`` that helps a lot for the creation of commands, this function acts like message.channel.send, but it'll start typing, send the message and then stop typing, this function have a second param that by default is false, when you set it to true, it'll understand that you want the first param to be the argument for the T function, so you won't need to put a T function inside a zSend.

## Is User on CD?

```JavaScript
	if (UserCD > 0) {
		if (UserCD === 4) {
			zSend(`${T("utils:cooldownWarning")} ${process.env.COOLDOWN/1000} ${T("utils:seconds")}`);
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
	const PermissionStr = COMMAND_UTILS.checkCommandPermissions(message, commandName, T);
	if (PermissionStr === "") {
		const zEmbed = MESSAGE_UTILS.zerinhoEmbed(message.member);
		console.log(`Executing command: ${commandName}, by user ${message.author.username} on guild ${message.guild.name}, RAM: ${Math.round(process.memoryUsage().rss / 1024 / 1024)}`)
		COMMAND_UTILS.getCommandRequirer(commandName).run({
			bot: bot,
			message,
			args: args.slice(1),
			t: T,
			zSend,
			zEmbed
		});
	} else {
		zSend(PermissionStr);
	}
```

Finally, PermissionStr returns a string with something if there's some requirement of the command that wasn't followed, it'll return a empty string if everything is fine, if everything is fine, it'll execute the function ``getCommandRequirer`` from COMMAND_UTILS which will search for the variable of the command by the commandName on requires.js and execute the exports run of it, giving as argument: bot, message, args, t, zSend and zEmbed, if there's something wrong, it'll reply with a message saying what requirement still need to be follow.

``zEmbed`` is literally a embed with default values already defined.

And that's how Zerinho6 Bot works, basically, I mean, there's a lot of Wiki Pages for you to read yet, good luck.