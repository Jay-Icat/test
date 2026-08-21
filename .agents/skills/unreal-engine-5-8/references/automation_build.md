# UE 5.8 Build, Live Coding & Automation

## 1. UnrealBuildTool (UBT) & Build Targets
- Project Target files: `<ProjectName>.Target.cs` and `<ProjectName>Editor.Target.cs`.
- Module Build Rules: `<ProjectName>.Build.cs`.

### Example `MyProject.Build.cs`
```csharp
using UnrealBuildTool;

public class MyProject : ModuleRules
{
    public MyProject(ReadOnlyTargetRules Target) : base(Target)
    {
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;
        bEnforceIWYU = true;

        PublicDependencyModuleNames.AddRange(new string[] {
            "Core",
            "CoreUObject",
            "Engine",
            "InputCore",
            "EnhancedInput",
            "GameplayTags",
            "GameplayTasks"
        });

        PrivateDependencyModuleNames.AddRange(new string[] {
            "Slate",
            "SlateCore",
            "UMG"
        });
    }
}
```

---

## 2. Live Coding vs Clean Rebuilds

### When Live Coding is Safe (`Ctrl + Alt + F11`):
- Editing existing function bodies in `.cpp` files.
- Adding private non-virtual methods without changing class memory layout.
- Tweaking math, calculations, or execution branches.

### When Full Recompile & Editor Restart is Required:
- Adding, removing, or changing `UPROPERTY()` / `UFUNCTION()` macros.
- Changing header inheritance or adding new classes/structs.
- Modifying constructor defaults or CDO properties.
- Updating `*.Build.cs` module dependencies.

---

## 3. Automation & CLI Commands

### Generate Project Files (Windows PowerShell)
```powershell
& "C:\Program Files\Epic Games\UE_5.8\Engine\Build\BatchFiles\GenerateProjectFiles.bat" -project="c:\Users\test\Documents\Unreal Projects\test\test.uproject" -game -engine
```

### AutomationTool (UAT) Build & Cook
```powershell
& "C:\Program Files\Epic Games\UE_5.8\Engine\Build\BatchFiles\RunUAT.bat" BuildCookRun `
    -project="c:\Users\test\Documents\Unreal Projects\test\test.uproject" `
    -noP4 -platform=Win64 -clientconfig=Development -cook -allmaps -build -stage -pak -archive
```
