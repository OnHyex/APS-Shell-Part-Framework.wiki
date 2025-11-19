## Example
```C#
namespace Gravity_Control_Shell_Part
{
    public class ModBase : GamePlugin
    {
        string GamePlugin.name => "Gravity Control Shell Part";
        Version GamePlugin.version => new Version(1, 0, 0, 0);
        void GamePlugin.OnLoad()
        {
            GameEvents.StartEvent.RegWithEvent(OnStart);
            AdvLogger.LogInfo("Custom Shell Addition OnStart registered", LogOptions._AlertDevInGame);
        }
        void GamePlugin.OnSave()
        {
            return;
        }
        void OnStart()
        {
            GameEvents.StartEvent.UnregWithEvent(OnStart);
            if (!APSShellManager.TryAddToShellDictionary(GravityControlModule.module, out GravityControlModule.gravityControlType))
            {
                AdvLogger.LogInfo("Gravity control shell part failed to add to dictionary");
            }
        }
    }
}
```