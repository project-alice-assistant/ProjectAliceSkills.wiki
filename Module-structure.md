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
      - ModuleName.install
      - ModuleName.py
      - README.md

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
}```

## 