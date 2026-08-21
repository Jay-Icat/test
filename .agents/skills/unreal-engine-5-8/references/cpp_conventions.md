# UE 5.8 C++ Conventions & Memory Safety

## 1. Type Prefixes & Standards
| Prefix | Type Description | Example |
| :--- | :--- | :--- |
| `A` | Inherits from `AActor` | `AMyCharacter`, `APickupItem` |
| `U` | Inherits from `UObject` / `UActorComponent` | `UInventoryComponent`, `UMyDataAsset` |
| `F` | Structs, non-UObject classes, math types | `FItemData`, `FTransform`, `FGameplayTag` |
| `T` | Templates / Containers | `TArray`, `TMap`, `TSet`, `TObjectPtr` |
| `E` | Enumerations (`UENUM(BlueprintType)`) | `ECombatState : uint8` |
| `I` | Interfaces (`UINTERFACE()`) | `IInteractableTarget` |
| `S` | Slate UI widgets | `SInventoryWidget` |
| `b` | Boolean variables | `bIsSprinting`, `bHasKey` |

## 2. Smart Pointers and Object Lifetime

### 2.1 UObject Pointers
- **`TObjectPtr<T>`**: Standard in UE5 for `UPROPERTY()` member variables. Provides optional access tracking, dynamic resolution in editor builds, and full GC integration.
- **`TWeakObjectPtr<T>`**: Safe weak reference to a UObject. Does not prevent Garbage Collection. Check with `.IsValid()` or `.Get()` before using.
- **`TSoftObjectPtr<T>` / `TSoftClassPtr<T>`**: Asynchronous asset references storing soft paths (`FSoftObjectPath`). Load via `StreamableManager` or `.LoadSynchronous()`.

### 2.2 Non-UObject Memory
- **`TSharedPtr<T>` / `TSharedRef<T>`**: Reference-counted smart pointers for non-UObject C++ classes.
- **`TWeakPtr<T>`**: Weak pointer for `TSharedPtr`.
- **`TUniquePtr<T>`**: Sole ownership pointer (similar to `std::unique_ptr`).

## 3. Reflection Macros Best Practices

### UPROPERTY Specifiers
```cpp
// Visible in blueprint and editor details, read-only
UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Combat")
TObjectPtr<USkeletalMeshComponent> WeaponMesh;

// Configurable in archetype/class defaults, not per-instance
UPROPERTY(EditDefaultsOnly, BlueprintReadWrite, Category = "Combat")
float BaseDamage = 25.0f;

// Transient runtime state not saved to disk
UPROPERTY(Transient, BlueprintReadOnly, Category = "Combat")
float CurrentHealth;
```

### UFUNCTION Specifiers
```cpp
// Callable from Blueprints
UFUNCTION(BlueprintCallable, Category = "Combat")
void ApplyDamage(float Amount);

// Implemented in C++, overridable in Blueprint
UFUNCTION(BlueprintNativeEvent, BlueprintCallable, Category = "Combat")
void OnDeath();
virtual void OnDeath_Implementation();

// Pure Blueprint event with no C++ implementation
UFUNCTION(BlueprintImplementableEvent, Category = "Combat")
void OnShieldBroke();
```

## 4. Include What You Use (IWYU)
1. Always include the class header first in `.cpp`:
   `#include "Character/MyCharacter.h"`
2. Forward-declare types in headers:
   `class UStaticMeshComponent;`
   `class UInputAction;`
3. Include specific engine headers in `.cpp` rather than `Engine.h`.
