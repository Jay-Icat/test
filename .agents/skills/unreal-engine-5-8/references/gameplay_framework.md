# UE 5.8 Gameplay Framework & Gameplay Ability System (GAS)

## 1. Gameplay Framework Core Hierarchy

| Class | Primary Responsibility | Network Authority |
| :--- | :--- | :--- |
| `AGameModeBase` / `AGameMode` | Game rules, win/lose conditions, player spawning | Server Only |
| `AGameStateBase` / `AGameState` | Game state replication (scores, match timer, team stats) | Server (Replicated to Clients) |
| `APlayerController` | Player input processing, UI/HUD management, client RPCs | Server & Owning Client |
| `APawn` / `ACharacter` | Physical agent in the world, collision, animation, movement | Server & Autonomous Proxy |
| `APlayerState` | Non-physical player data (score, ping, player name, GAS attributes) | Server (Replicated to Clients) |
| `USubsystem` | Decoupled managers with automatic lifecycles | Subsystem Dependent |

---

## 2. Subsystems Guide

Unreal Engine Subsystems provide managed singletons that automatically initialize and clean up with their outer context:

1. **`UEngineSubsystem`**: Lives for the entire engine session.
2. **`UEditorSubsystem`**: Lives only in Unreal Editor sessions.
3. **`UGameInstanceSubsystem`**: Lives across level transitions for a single game run.
4. **`UWorldSubsystem`**: Bound to a specific `UWorld` level lifecycle.
5. **`ULocalPlayerSubsystem`**: Bound to an individual local player (ideal for UI/Input).

### Accessing Subsystems
```cpp
// In C++:
UMyGameSubsystem* Subsystem = GetGameInstance()->GetSubsystem<UMyGameSubsystem>();
UMyWorldSubsystem* WorldSys = GetWorld()->GetSubsystem<UMyWorldSubsystem>();

// In Blueprints:
// Subsystems are automatically exposed as Blueprint nodes without extra setup!
```

---

## 3. Gameplay Ability System (GAS) in UE 5.8

### 3.1 Setup Checklist
1. Add `"GameplayAbilities"`, `"GameplayTags"`, `"GameplayTasks"` to `PublicDependencyModuleNames` in `MyProject.Build.cs`.
2. Implement `IAbilitySystemInterface` on your Character or PlayerState:
```cpp
#include "AbilitySystemInterface.h"
#include "AbilitySystemComponent.h"

UCLASS()
class AMyHeroCharacter : public ACharacter, public IAbilitySystemInterface
{
    GENERATED_BODY()

public:
    virtual UAbilitySystemComponent* GetAbilitySystemComponent() const override
    {
        return AbilitySystemComponent;
    }

protected:
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Abilities")
    TObjectPtr<UAbilitySystemComponent> AbilitySystemComponent;

    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Abilities")
    TObjectPtr<class UMyAttributeSet> AttributeSet;
};
```

### 3.2 Defining Attributes
```cpp
#pragma once
#include "CoreMinimal.h"
#include "AttributeSet.h"
#include "AbilitySystemComponent.h"
#include "MyAttributeSet.generated.h"

#define ATTRIBUTE_ACCESSORS(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_PROPERTY_GETTER(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_GETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_SETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_INITTER(PropertyName)

UCLASS()
class MYPROJECT_API UMyAttributeSet : public UAttributeSet
{
    GENERATED_BODY()

public:
    UPROPERTY(BlueprintReadOnly, Category = "Attributes", ReplicatedUsing = OnRep_Health)
    FGameplayAttributeData Health;
    ATTRIBUTE_ACCESSORS(UMyAttributeSet, Health)

    UFUNCTION()
    virtual void OnRep_Health(const FGameplayAttributeData& OldHealth);
};
```
