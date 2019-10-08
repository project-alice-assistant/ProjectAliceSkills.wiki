## Presentation
- Modules belong in the **modules** directory of Project Alice
- Each sub directory represents another module
- The module structure is the following
   - ModuleName
      - [dialogTemplate](#dialogTemplate)
         - en.json
      - talks
         - en.json
      - [_widgets_](https://github.com/project-alice-powered-by-snips/ProjectAliceModules/wiki/Widgets)
      - [ModuleName.install](#ModuleName.install)
      - [ModuleName.py](#ModuleName.py)
      - [README.md](#README.md)

## <a name="dialogTemplate"></a>dialogTemplate
Dialog templates, one for each supported languages, define the intents, the utterances and the slots supported by your module. It's default content should look like
```json
{
    "module": "ModuleName",
    "icon": "time",
    "description": "{description}",
    "slotTypes": [
        {
            "name": "DummySlot",
            "matchingStrictness": null,
            "automaticallyExtensible": false,
            "useSynonyms": true,
            "values": []
        }
    ],
    "intents": [
        {
            "name": "Dummy",
            "description": "REMOVE this dummy intent!",
            "enabledByDefault": true,
            "utterances": [],
            "slots": []
        }
    ]
}
```

## <a name="ModuleName.py"></a>ModuleName.py
```python
import json

import core.base.Managers as managers
from core.base.model.Intent import Intent
from core.base.model.Module import Module
from core.dialog.model.DialogSession import DialogSession


class ModuleName(Module):
	"""
	Author: {username}
	Description: {description}
	"""

	def __init__(self):
		self._SUPPORTED_INTENTS	= [
		]

		super().__init__(self._SUPPORTED_INTENTS)


	def onMessage(self, intent: str, session: DialogSession) -> bool:
		if not self.filterIntent(intent, session):
			return False

		return True
```

## <a name="ModuleName.install"></a>ModuleName.install

```json
{
	"name": "{moduleName}",
	"version": 0.1,
	"author": "{username}",
	"maintainers": [],
	"desc": "{description}",
	"aliceMinVersion": 0.10,
	"pipRequirements": [{pipRequirements}],
	"systemRequirements": [{systemRequirements}],
	"conditions": {{
		"lang": [{langs}]
	}}
}
```

## <a name="README.md"></a>README.md
Remove backslashes!

```markdown
# {moduleName}

### Download

##### > WGET method
\```bash
wget http://bit.ly/????????? -O ~/ProjectAlice/system/moduleInstallTickets/{moduleName}.install
\```

##### > Alice CLI method
\```bash
./alice add module {username} {moduleName}
\```

### Description
{description}

- Version: 0.1
- Author: {username}
- Maintainers: N/A
- Alice minimum version: 0.10
- Conditions:
{langs}
- Pip requirements: N/A
- System requirements: N/A

### Configuration


`foo`:
 - type: `bar`
 - desc: `baz`

`bar`:
 - type: `baz`
 - desc: `bar`
```