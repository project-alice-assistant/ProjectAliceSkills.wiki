When you create a module, you need an __init__ method in it. This method has to call the super __init__ function like with at least the intent your module supports such as:

```python
from core.base.model.Intent import Intent

class AliceCore(Module):

    _INTENT_MY_FIRST_TRY = Intent('MyFirstTry')

    def __init__(self):
        self._SUPPORTED_INTENTS = [
            self._INTENT_MY_FIRST_TRY
        ]
        super().__init__(self._SUPPORTED_INTENTS)
```

You can add two parameters to this super init call:
- **authOnlyIntents** _dict_[intent: Intent, level: str]: A dictionary of intents that are only for authenticated users. Exemple:
```python
self._AUTH_ONLY_INTENTS = {
    self._INTENT_ADD_USER: 'admin','
}

self._threads = dict()
super().__init__(self._SUPPORTED_INTENTS, self._AUTH_ONLY_INTENTS)
```
- **databaseSchema** _dict_: A dictionary containing the schema of the database tables your module uses. The database manager will take care of creating those tables if needed, but also to update them if you add columns or drop any. Exemple:
```python
class Ifttt(Module):
    DATABASE = {
        'ifttt': [
            'id integer PRIMARY KEY',
            'user TEXT NOT NULL',
            'key TEXT NOT NULL'
        ]
    }
    def __init__(self):
        self._SUPPORTED_INTENTS	= []
        super().__init__(self._SUPPORTED_INTENTS, self.DATABASE)
```