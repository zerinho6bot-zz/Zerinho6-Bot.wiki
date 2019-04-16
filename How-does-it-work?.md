# Go straight or make curves?

That's was of things that was always echoing on my mind while making the new look of message.js, in all past version of Zerinho6 Bot, everything was been made on "a straight path", all of the checks were made on message.js. In return, the ``run`` function had almost **20 of complexity** in codacy with also a bad code, that wasn't any good...

That's why the new message.js uses functions all over the place, it's much more efficient and easy to debug, now let's see it.

```JavaScript
	if (message.channel.type === "dm" || message.author.bot || !message.channel.permissionsFor(this.user.id).has("SEND_MESSAGES") || !message.content.startsWith(process.env.PREFIX)) {
		return;
	}
```

Literally on the first line of the function we do some checks to not run a lot of files and variables without reason, here we check if the message is from a DM channel, if the author of the message is a bot, if our bot doesn't have permission to send message on the channel and if the message starts with the bot prefix.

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
Pretty self-explanatory, a message like this, for example: "ze.abc ag", "abc" world be the command name, ``COMMANDS`` is a array with every command created on commands folder(with ss a reason of why requires.js exist that I'll explain), we check if the command name is equal to any element on the array, if not, cancel everything.

```JavaScript
	const { guildLanguage } = require("./local_storage"),
	setUpT = new LANGUAGE_UTILS.SetUpT(),
	setT = setUpT.setT(guildLanguage[message.guild.id] ? guildLanguage[message.guild.id].language : process.env.LANGUAGE),
	t = setUpT.t,
	permissionStr = COMMAND_UTILS.checkCommandPermissions(message, commandName, t.bind(setUpT)),
	userCD = MESSAGE_UTILS.applyCooldown(message.author.id);
```

Now things start to get informations all over the place, ``guildLanguage`` is exported from index.js on local_storage folder with is a file with every guild using a different language, ``setUpT`` is a class from _languageUtils_ with lots of function to set the right language and return the translated string.

We define the language that'll be used for the command on ``setT``, we check if the guild have a different language, if not we use the default language, on ``t`` we get the function that will return our strings-by-path, then we check the permissions of the command on ``commandUtils`` and finally set the user cooldown ``from messageUtils`` because there's always a 32903IQ guy doing funny things.

```JavaScript
	if (userCD.length > 0) {
		if (userCD.length > 3) {
			message.reply(`${t("utils:cooldownWarning")} ${process.env.COOLDOWN/1000} ${t("utils:seconds")}`);
		}
		return;
	}
```

To give more context, userCD will return a string with a length of 0 if there's no CD applied, if the user is on CD it'll return a string with a length of 4, meaning that it should warn the user to wait, after warning the bot will apply a different CD to the user, the warning CD, if the user tries to use the command again, userCD will return a string with a length of 3 making it do a return to nothing.

```JavaScript
	if (!permissionStr.length > 0) {
		COMMAND_UTILS.getCommandRequirer(commandName).run(this, message, args.slice(1), t.bind(setUpT));
	} else {
		message.reply(permissionStr);
	}
```

permissionStr is way more easy to understand, it'll return a empty string if everything is ok or any permission is needed else it'll return a string saying that the user need to do something more(related to the missing permission).

After that it'll get the requirer to the command giving the command name as argument and execute the ``exports.run`` function inside of it.

And that's how it works!