If you look at the code of some command, you'll see that there's a function t that's used like this ``t("utils:needEmbedLinks")``.

"How does that work?", here, take a look.

```JSON
	"please": {
		"prefixLiteral": "Prefix",
		"CPW": "Command usage example:",
		"source": "Description"
	},
	"utils": {
		"needEmbedLinks": "Sorry but, literally 99% of the bot commands use embed so I really need EMBED_LINKS permission, if you can ask someone to give me, please do it.(I check permissions on channel, so if there's any permission overwriting, it won't work.)",
		"cooldownWarning": "Hey, wait just a little, after using a command you need to wait",
		"seconds": "seconds.",
		"commandUtils": {
			"onlyOwner": "This command is only for the bot owner.",
			"needArg": "This command need argument.",
			"needAttch": "You need to use the command with a attachment.",
			"needMention": "You also need to mention someone.",
			"userNeed": {
				"part1": "You need",
				"part2": "permission to use that command."
			}
		}
	}
```

Every language.json have a element with a estructure like this, when trying to get the value of one of those elements, you must make a string path with the keys where you want the value from.

Let's say that I want to get the ``"onlyOwner"`` value, it's simple!

First I say that i want to get from ``"utils"``by doing ``"utils:"``, now I want to get from ``"commandUtils"`` that's inside ``"utils"`` by doing ``"utils:commandUtils"`` and now i want the ``"onlyOwner"``, do: ``"utils:commandUtils.onlyOwner"`` now we have the string that we gonna use as param on the ``t`` function!

``t("utils:commandUtils.onlyOwner")``