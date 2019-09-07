Modules can access Project Alice managers pretty simply. All the managers have an helper function so instead of using per exemple

```python
from core.base.SuperManager import SuperManager
SuperManager.getInstance().MqttManager.foo()
```

You can simply call

```python
self.MqttManager.foo()
```

### Listing of available managers:
- ConfigManager
- ModuleManager
- DeviceManager
- DialogSessionManager
- MultiIntentManager
- ProtectedIntentManager
- MqttServer
- SamkillaManager
- SnipsConsoleManager
- SnipsServicesManager
- UserManager
- DatabaseManager
- InternetManager
- TelemetryManager
- ThreadManager
- TimeManager
- ASRManager
- LanguageManager
- TalkManager
- TTSManager
- WakewordManager