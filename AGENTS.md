# Unreal Engine 5.8 Development Guidelines

## C++ Coding Standards & Naming Conventions
- **Prefixes**:
  - `A` for Actors (e.g., `AActor`, `ACharacter`, `AGameModeBase`)
  - `U` for UObjects/Components (e.g., `UActorComponent`, `UStaticMeshComponent`)
  - `F` for Structs, Math types, Non-UObject classes (e.g., `FVector`, `FGameplayTag`, `FCharacterData`)
  - `T` for Templates / Containers (e.g., `TArray`, `TMap`, `TSet`, `TObjectPtr`)
  - `E` for Enums (e.g., `ECharacterState : uint8` with `UENUM(BlueprintType)`)
  - `I` for Interfaces (e.g., `IInteractableInterface`)
  - `S` for Slate Widgets (e.g., `SCompoundWidget`)
  - `b` for Booleans (e.g., `bIsAttacking`, `bCanJump`)

## Memory Management & Safety
- Use `TObjectPtr<T>` for all `UPROPERTY()` object pointer member variables (standard in UE5).
- Use `TWeakObjectPtr<T>` for non-owning references to avoid memory leaks or preventing garbage collection.
- Use `TSoftObjectPtr<T>` and `TSoftClassPtr<T>` for asynchronous / on-demand asset references.
- Never use standard C++ raw pointers for UObjects unless scoped strictly to a single stack frame.
- Avoid calling `new` or `delete` on UObjects; use `NewObject<T>()` or `SpawnActor<T>()`.
- Always check pointers using `IsValid(Ptr)` or `if (Ptr)` before dereferencing.

## Modern UE5 Best Practices
- **Enhanced Input**: Use `UEnhancedInputComponent` and `UInputMappingContext` / `UInputAction` instead of legacy input bindings.
- **Subsystems**: Prefer `UWorldSubsystem`, `UGameInstanceSubsystem`, or `ULocalPlayerSubsystem` over monolithic managers or singletons.
- **Include What You Use (IWYU)**: Include only necessary headers; forward-declare classes in headers and `#include` in `.cpp`.
- **Live Coding**: Ensure headers are cleanly structured and do not change class layouts or add new reflected properties during Live Coding sessions (trigger full build when headers change).
