# Introduction
The APS Shell Part Framework provides a subscribable event APSShellManager.APSShellCustomizerUIUpdate that can take a method to be run in the ammo customizer ui.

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
    public class GravityControlModule
    {
        internal static void UIMethod(PickerTab instance, ScreenSegmentStandard screen)
        {
            for (int i = 0; i < instance._focus.EditorModel.PartCount; i++)
            {
                ShellModule partFromIndex = instance._focus.EditorModel.GetPartFromIndex(i);
                ShellModuleParamStub paramStub = instance._focus.EditorModel.GetParamFromIndex(i);
                ShellModuleParams shellModuleParams = paramStub.DeepCopy();
                if (partFromIndex.Type == gravityControlType)
                {
                    screen.AddInterpretter<SubjectiveFloatClampedWithNub<ShellModuleParams>>(SubjectiveFloatClampedWithNub<ShellModuleParams>.Quick(shellModuleParams, 0.0f, 100f, 0.01f, M.m<ShellModuleParams>((ShellModuleParams I) => I.P1), "Multiple of base gravity x{0}", delegate (ShellModuleParams I, float f)
                    {
                        I.P1 = f;
                        paramStub.P1.Us = f;
                        paramStub.P2.Us = f;
                    }, new ToolTip("The module will add this multiple of gravity to the shell (Only if it is above normal gravity the shell is currently experiencing).", 200f)));
                }
            }
        }
    }
}
```