# Go straight or make curves?

Zerinho6 Bot like his friend [Switchblade](https://github.com/SwitchbladeBot/switchblade) do a really long path to make sure that everything is okay to reach the command but this can be hard to follow while trying to use it for the first time, so here I'll try to explain everything I can about where how and why things happens, I'm not going to explain line by line but important parts that define the work of Zerinho6 Bot.


## No, we don't want 300 cached message per channel
Starting on ``bot.js``, we give actually give some options for the Client.

```JavaScript
const Bot = new Discord.Client({ messageCacheMaxSize: 30, messageCacheLifeTime: 300, messageSweepInterval: 350});
```

That's actually defined for a bot with's on 25-35 guilds so we don't have a massive usage of RAM, 30 message per channel is better than 300, we don't need that much, not me. That's also the configuration that the main instance of Zerinho6 Bot uses.

## We only work when needed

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
const TranslationClass = new LANGUAGE_UTILS.InitTranslationClass();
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
Now we know what's happening on those lines with {}, after that we start the class InitTranslationClass from LANGUAGE_UTILS and get the command list.

Now going inside the function..

## Configuring everything.
```JavaScript
	const LanguageForTranslation = TranslationClass.DefineLanguageForTranslation(guildLanguage[message.guild.id] ? guildLanguage[message.guild.id].language : process.env.LANGUAGE);
	const Translate = TranslationClass.Translate.bind(TranslationClass);
	const UserCooldown = MESSAGE_UTILS.applyCooldown(message.author.id);
	const FastSend = MESSAGE_UTILS.zerinhoConfigSend(message.channel, Translate);
```

We define the language that the bot will use for the Translate function based if the guild have a defined personal language or not, if it doesn't have, it'll get the ``LANGUAGE`` value from the ``.env`` file.

``Translate`` Is literaly the translate function that will help you to get the strings from the language files, you can see how to use it [here](https://github.com/zerinho6bot/Zerinho6-Bot/wiki/Getting-translated-string.).

We create ``UserCooldown`` which checks if the user is on cooldown, we'll explain how it works and what we do with that const later.

And finally we create FastSend that are part of ``special z functions`` that helps a lot for the creation of commands(It's part of the "special z functions" because we pass as zSend for the command files), this function acts like message.channel.send, but it'll start typing, send the message and then stop typing, this function have a second param that by default is false, when you set it to true, it'll understand that you want the first param to be the argument for the Translate function, so you won't need to put a Translate function inside a FastSend.

## Is User on CD?

```JavaScript
	if (UserCooldown > 0) {
		if (UserCooldown === 4) {
			FastSend(`${Translate("utils:cooldownWarning")} ${process.env.COOLDOWN/1000} ${Translate("utils:seconds")}`);
		}
		return;
	}
```

UserCooldown returns a number related to the user Cooldown, 0 being that it doesn't have a Cooldown and it's good to go, 4 being that it's on Cooldown, the command won't be executed and it'll warn the user, and 3 being that it's on Cooldown, it was warned but still trying to use the command, it that case the bot will do nothing and cancel the command.

## Give me embed permission! Pls!

```JavaScript
	if (!message.channel.permissionsFor(bot.user.id).has("EMBED_LINKS")) {
		FastSend("utils:needEmbedLinks", true);
		return;
	}
```

I guess literaly 99% of the Zerinho6 Bot commands uses embed so we ask for EMBED_LINKS permission if we don't have already.

## Let's launch the command! Or ask for more..

```JavaScript
	const checkMissingPermission = COMMAND_UTILS.checkCommandPermissions(message, CommandName, Translate);
	if (checkMissingPermission === "") {
		const FastEmbed = MESSAGE_UTILS.zerinhoEmbed(message.member);
		console.log(`Executing command: ${CommandName}, by user ${message.author.username} on guild ${message.guild.name}, RAM: ${Math.round(process.memoryUsage().rss / 1024 / 1024)}`)
		COMMAND_UTILS.getCommandRequirer(CommandName).run({
			bot: bot,
			message,
			args: Args.slice(1),
			t: Translate,
			zSend: FastSend,
			zEmbed: FastEmbed
		});
	} else {
		FastSend(checkMissingPermission);
	}
```

Finally, checkCommandPermissions returns a string with something if there's some requirement of the command that wasn't followed, it'll return a empty string if everything is fine, if everything is fine, it'll execute the function ``getCommandRequirer`` from COMMAND_UTILS which will search for the variable of the command by the commandName on requires.js and execute the exports.run of it, giving as argument: bot, message, args, t, zSend and zEmbed, if there's something wrong, it'll reply with a message saying what requirement still need to be follow.

``zEmbed`` or ``FastEmbed`` is literally a embed with default values already defined.

And that's how Zerinho6 Bot works, basically, I mean, there's a lot of Wiki Pages for you to read yet, good luck.