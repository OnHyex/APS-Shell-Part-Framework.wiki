`C# APSShellManager.TryAddToShellDictionary(ShellModule shell, out ShellModuleType type)`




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
    public class GravityControlModule
    {
        static GravityControlModule()
        {
            module = new ShellModule("Gravity Control Module", "Module allows an adjustable amount of gravity to be added to the shell independet of normal gravity. This will only apply if the added gravity by these shell modules is more than the amount of gravity the shell is currently experiencing.", new GameObjectLoader("R_Aps/adv shell rectifier"), ShellPlacement.ShellAny, ShellCategory.Utility, -1, 1, 1, 1, 1);
            module.DefaultParameters.P1 = 10;
        }
        internal static ShellModule module;
        //Can use this ShellModuleType for determining if its your shell part in patches
        internal static ShellModuleType? gravityControlType;
    }
}
```