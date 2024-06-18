# PlayerCharacter (ACharacter 상속)
### ⚙플레이어 캐릭터
- 플레이어가 조종하는 캐릭터
- Ability System Component의 아바타 액터를 담당
- PlayerController 여부를 통해 로컬 플레이어와 리모트 플레이어를 구분
### 📄Code

<details>
    <summary> PossessedBy 함수 </summary>
    <div markdown="1">

```c++
void APlayerCharacter::PossessedBy(AController* newController)
{
	Super::PossessedBy(newController);

	IAbilitySystemInterface* ascOwnerController = CastChecked<IAbilitySystemInterface>(newController);
	asc = ascOwnerController->GetAbilitySystemComponent();
	asc->InitAbilityActorInfo(newController, this);
	for (const auto& ability : defaultAbilities)
	{
		FGameplayAbilitySpec spec(ability);
		asc->GiveAbility(spec);
	}
	for (const auto& ability : inputAbilities)
	{
		if (asc->FindAbilitySpecFromClass(ability.Value) == nullptr)
		{
			FGameplayAbilitySpec spec(ability.Value);
			asc->GiveAbility(spec);
		}
	}
        
        // PlayerController가 유효하면 로컬 플레이어(플레이어가 직접 조종하는 캐릭터), 그렇지 않으면 리모트 플레이어(다른 클라이언트의 움직임을 반영하는 캐릭터)
	TWeakObjectPtr<APlayerController> playerController = Cast<APlayerController>(newController);
	if (playerController.IsValid())
	{
		if (UEnhancedInputLocalPlayerSubsystem* Subsystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(playerController->GetLocalPlayer()))
		{
			Subsystem->AddMappingContext(defaultMappingContext, 0);
		}
		playerRange->SetCollisionEnabled(ECollisionEnabled::QueryOnly);
		isLocal = true;
	}

	GetMesh()->SetCollisionProfileName(FName("LocalPlayer"));
	playerRange->OnComponentBeginOverlap.AddDynamic(this, &APlayerCharacter::OnPlayerRangeComponentBeginOverlap);
	playerRange->OnComponentEndOverlap.AddDynamic(this, &APlayerCharacter::OnPlayerRangeComponentEndOverlap);
}
```
<br>
    </div>
</details>

---

### ⚙Gameplay Ability 활성화
- 플레이어 컨트롤러로 부터 입력 타입을 전달받아 해당 입력 타입에 맞는 GamePlay Ability를 활성화함
### 📄Code

<details>
    <summary> Gameplay Ability 활성화 </summary>
    <div markdown="1">

```c++
bool APlayerCharacter::TryActivateWeaponAbility(const EInputType inputType)
{
	if (armedWeapon.IsValid())
	{
                // 무장한 무기가 소유하고 있는 Gameplay Ability를 가져옴
		TSubclassOf<UGameplayAbility> ability = armedWeapon->GetItemObject()->GetAbility(inputType);
		if (ability)
		{
			FGameplayAbilitySpec* specPtr = asc->FindAbilitySpecFromClass(ability);
			if (specPtr)
			{
				specPtr->InputID = StaticCast<uint8>(inputType);
				if (specPtr->IsActive())
				{
					if (inputType == EInputType::LeftClick_Released || inputType == EInputType::RightClick_Released)
					{
						asc->AbilitySpecInputReleased(*specPtr);
					}
					else
					{
						specPtr->InputPressed = true;
						asc->AbilitySpecInputPressed(*specPtr);
					}
				}
				else
				{
					if (inputType != EInputType::LeftClick_Released && inputType != EInputType::RightClick_Released)
					{
						asc->TryActivateAbility(specPtr->Handle);
					}
				}
			}
			else
			{
				FGameplayAbilitySpec spec(ability);
				spec.InputID = StaticCast<uint8>(inputType);
				asc->GiveAbility(spec);
				asc->TryActivateAbilityByClass(ability);
			}
			return true;
		}
	}
	return false;
}

bool APlayerCharacter::TryActivateInputAbility(const EInputType inputType)
{
	FGameplayAbilitySpec* spec = asc->FindAbilitySpecFromClass(inputAbilities[inputType]);
	spec->InputID = StaticCast<uint8>(inputType);
	if (spec)
	{
		if (spec->IsActive())
		{
			asc->AbilitySpecInputReleased(*spec);
			return true;
		}
		else
		{
			const bool result = asc->TryActivateAbility(spec->Handle);
			return result;
		}
	}
	return false;
}
```
<br>
    </div>
</details>
