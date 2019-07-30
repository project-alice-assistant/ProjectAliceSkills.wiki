In the module install file you can specify conditions for it to start when Project Alice boots

This is an exemple install file, exposing all the possible conditions:

```json
{
	"name": "Disco",
	"version": 1.0,
	"author": "ProjectAlice",
	"maintainers": ["Psycho"],
	"desc": "Disco let's you set your Philips Hue bulbs into a disco mode",
	"aliceMinVersion": "",
	"requirements": [],
	"conditions": {
		"lang": [
			"en",
			"fr"
		],
		"module": [
			{
				"name": "PhilipsHue",
				"url": "http://modules.projectalice.ch/PhilipsHue"
			}
		],
		"online": true,
                "asrArbitraryCapture": false
	}
}
```

Our exemple here has all the possible conditions:
- `lang`: **list**. This defines what languages are supported by the module. If your Alice runs in another language, the module won't load
- `module`: **list[dict]**. This defines if any other module is needed for this one to work. It can contain many modules. Modules are defined with their name and download url. If the required module is not found on your install, Alice will download it. If you have that module installed but set as inactive, the module won't load
- `online` **boolean**. This define if the module requires connectivity. If set to True and your have configured your assistant as "stayCompletlyOffline" or if your raspberry pi is not connected, this module won't load
- `asrArbitraryCapture` **boolean**. This define if the module requires an asr capable of returning the sentence even if the asr hasn't been trained for it