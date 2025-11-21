# Introduction
The APS Shell Part Framework provides a subscribable event APSShellManager.APSShellCustomizerUIUpdate that can take a method to be run in the ammo customizer ui.

As customization for base game shell modules use dedicated variable such as for frag angle or frag offset we cannot do this as there are unused fields.

Instead what we can do is use the ShellModuleParams.P1, P2, and P3 to store any data we want to be able to customize about a shell part as those seem to be extra for internal processing.

## Example
```C#
namespace Gravity_Control_Shell_Part
{
    public class ModBase : GamePlugin
    {
        //...
        //Stubbed out the rest of the ModBase class
        void OnStart()
        {
            //...
            //Stubbed out the rest of the OnStart Method

            //Registering UI method to the event

            try 
            {
                APSShellManager.APSShellCustomizerUIUpdate += GravityControlModule.UIMethod;
            }
            catch (Exception ex)
            {
                AdvLogger.LogException("Gravity control shell part failed to add ui method", ex, LogOptions._AlertDevAndCustomerInGame);
            }
        }
    }
    [HarmonyPatch]
    public class GravityControlModule
    {
        //...
        //Rest of class stubbed out

        //Example UI method for storing data about the gravity multiplier for this

        internal static void UIMethod(PickerTab instance, ScreenSegmentStandard screen)
        {
            //Replicating for logic of the PickerTab.ShowCustomisationOfParts()
            //The ScreenSegmentStandard and instance of the PickerTab are retrieved by being inside of a transpiler
            for (int i = 0; i < instance._focus.EditorModel.PartCount; i++)
            {
                ShellModule partFromIndex = instance._focus.EditorModel.GetPartFromIndex(i);
                ShellModuleParamStub paramStub = instance._focus.EditorModel.GetParamFromIndex(i);
                ShellModuleParams shellModuleParams = paramStub.DeepCopy();
                if (partFromIndex.Type == gravityControlType)
                {
                    //Do note while this code only references P1 I believe you can store separate values in P2 and P3 to have up to three options per part
                    screen.AddInterpretter<SubjectiveFloatClampedWithNub<ShellModuleParams>>
                    (
                         SubjectiveFloatClampedWithNub<ShellModuleParams>.Quick
                         (
                              shellModuleParams,
                              0.0f,
                              100f,
                              0.01f,
                              M.m<ShellModuleParams>((ShellModuleParams I) => I.P1), // This produces a delegate the ui calls to return a value to replace the {0} in the next string
                              "Multiple of base gravity x{0}",
                              delegate (ShellModuleParams I, float f)
                              {
                                  I.P1 = f;
                                  paramStub.P1.Us = f;
                              },
                              new ToolTip("The module will add this multiple of gravity to the shell (Only if it is above normal gravity the shell is currently experiencing).", 200f)
                         )
                    );
                }
            }
        }

        //Example Patch for applying the adjusted gravity multiplier from the customization ui

        [HarmonyPostfix]
        [HarmonyPatch(typeof(AdvPooledProjectile), nameof(AdvPooledProjectile.ActivateHere))]
        static void PatchGravity(ShellModel shellModel, AdvPooledProjectile __instance)
        {
            float num = 0;
            for (int k = 0; k < shellModel.PartParams.Parameters.Count; k++)
            {
                ShellModuleParams shellParam = shellModel.PartParams.Parameters[k];
                if (shellParam.Type == gravityControlType)
                {
                    num += shellModel.PartParams.Parameters[k].P1;
                    AdvLogger.LogInfo($"{shellModel.PartParams.Parameters[k].Type}, {shellModel.PartParams.Parameters[k].P1}");
                }
            }
            if (num != 0f)
            {
                minimumGravity(__instance) = StaticPhysics.GetGravityForAltitude(0).y * num;
            }
        }
    }
}
```