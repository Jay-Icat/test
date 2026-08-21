---
name: unreal-engine-5-8
description: >-
  Expert guidelines, workflows, and reference patterns for Unreal Engine 5.8 (UE 5.8.1).
  Use this skill whenever creating, modifying, refactoring, or architecting Unreal Engine
  C++ classes, Blueprints, Gameplay Framework systems, Gameplay Ability System (GAS),
  Enhanced Input, Subsystems, Nanite/Lumen optimizations, or automation scripts.
---

# Unreal Engine 5.8+ Developer Skill Guide

This skill provides core procedures, architecture standards, and best practices for developing games and interactive applications in Unreal Engine 5.8 / 5.8.1.

---

## 1. Unreal Engine 5.8 Architecture Overview

### Core Pillars
- **C++20 Standards**: Modern C++ idioms, structured bindings, `concepts`, and type traits aligned with Unreal Engine core libraries.
- **TObjectPtr**: Standard replacement for raw pointers in `UPROPERTY()` members, offering automated tracking and editor access safety.
- **Modular Subsystems**: Decoupled lifecycle managers (`UEngineSubsystem`, `UEditorSubsystem`, `UGameInstanceSubsystem`, `UWorldSubsystem`, `ULocalPlayerSubsystem`).
- **Enhanced Input System**: Modern action-based input routing with Input Mapping Contexts (IMC) and Input Actions (IA).
- **Gameplay Ability System (GAS)**: Data-driven abilities, attributes, gameplay effects, and tags.
- **Next-Gen Rendering**: Substrate, Lumen dynamic GI/reflections, Nanite compute geometry/materials, Virtual Shadow Maps (VSM), Megalights.

---

## 2. Standard C++ Class Templates

### 2.1 Actor Component / Character Setup
```cpp
// Source/MyProject/Public/Character/MyCharacter.h
#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "InputActionValue.h"
#include "MyCharacter.generated.h"

class UInputMappingContext;
class UInputAction;
class USpringArmComponent;
class UCameraComponent;

UCLASS(config=Game)
class MYPROJECT_API AMyCharacter : public ACharacter
{
    GENERATED_BODY()

public:
    AMyCharacter();

protected:
    virtual void BeginPlay() override;
    virtual void SetupPlayerInputComponent(class UInputComponent* PlayerInputComponent) override;

    void Move(const FInputActionValue& Value);
    void Look(const FInputActionValue& Value);

private:
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Camera", meta = (AllowPrivateAccess = "true"))
    TObjectPtr<USpringArmComponent> CameraBoom;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Camera", meta = (AllowPrivateAccess = "true"))
    TObjectPtr<UCameraComponent> FollowCamera;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input", meta = (AllowPrivateAccess = "true"))
    TObjectPtr<UInputMappingContext> DefaultMappingContext;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input", meta = (AllowPrivateAccess = "true"))
    TObjectPtr<UInputAction> MoveAction;

    UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category = "Input", meta = (AllowPrivateAccess = "true"))
    TObjectPtr<UInputAction> LookAction;
};
```

### 2.2 Modern Subsystem Pattern
```cpp
// Source/MyProject/Public/Subsystems/MyGameSubsystem.h
#pragma once

#include "CoreMinimal.h"
#include "Subsystems/GameInstanceSubsystem.h"
#include "MyGameSubsystem.generated.h"

DECLARE_DYNAMIC_MULTICAST_DELEGATE_OneParam(FOnGameStateChanged, FName, NewState);

UCLASS()
class MYPROJECT_API UMyGameSubsystem : public UGameInstanceSubsystem
{
    GENERATED_BODY()

public:
    virtual void Initialize(FSubsystemCollectionBase& Collection) override;
    virtual void Deinitialize() override;

    UFUNCTION(BlueprintCallable, Category = "Game Flow")
    void TransitionState(FName NextState);

    UPROPERTY(BlueprintAssignable, Category = "Game Flow")
    FOnGameStateChanged OnGameStateChanged;

private:
    FName CurrentState;
};
```

---

## 3. Workflow Procedures

### 3.1 Adding New C++ Classes
1. **Header file** (`Public/` or Private folder):
   - Include `CoreMinimal.h` and `<ClassName>.generated.h` as the last header.
   - Use correct prefix (`A` for Actor, `U` for Object/Component, `F` for Struct, `E` for Enum, `I` for Interface).
   - Use `TObjectPtr<T>` for all UObject member variables.
2. **Source file** (`Private/`):
   - Include the class header first.
   - Include specific implementation headers (IWYU).
3. **Compilation**:
   - For header/structure changes: Build from IDE or run UnrealBuildTool.
   - For `.cpp` body changes: Live Coding (`Ctrl + Alt + F11` in Editor).

### 3.2 Enhanced Input Setup
1. In `SetupPlayerInputComponent`:
   - Cast input component: `UEnhancedInputComponent* EnhancedInputComponent = Cast<UEnhancedInputComponent>(PlayerInputComponent);`
   - Bind actions:
     `EnhancedInputComponent->BindAction(MoveAction, ETriggerEvent::Triggered, this, &AMyCharacter::Move);`
2. In `BeginPlay` / PlayerController:
   - Add mapping context via `UEnhancedInputLocalPlayerSubsystem`:
     ```cpp
     if (APlayerController* PC = Cast<APlayerController>(GetController()))
     {
         if (UEnhancedInputLocalPlayerSubsystem* Subsystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(PC->GetLocalPlayer()))
         {
             Subsystem->AddMappingContext(DefaultMappingContext, 0);
         }
     }
     ```

---

## 4. Deep-Dive References

For in-depth references, consult:
- [C++ Conventions & Memory Safety](./references/cpp_conventions.md)
- [Gameplay Framework & GAS](./references/gameplay_framework.md)
- [Performance, Nanite & Lumen](./references/performance_rendering.md)
- [Build, Live Coding & Automation](./references/automation_build.md)
