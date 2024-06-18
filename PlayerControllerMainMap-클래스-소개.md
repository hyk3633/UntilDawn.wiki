# PlayerControllerMainMap (APlayerController 상속)
- 메인 맵에서 플레이어 캐릭터를 소유하는 컨트롤러
- 게임 내에서 그 게임을 하고 있는 단 하나의 로컬 플레이어에게만 배정되며 나머지 플레이어 캐릭터는 AIController가 배정됨
- Ability System Component의 오너 액터를 담당
- 각종 키 입력을 받아 플레이어 캐릭터로 전달하여 Gameplay Ability를 활성화하도록 함
### ⚙결과 데이터 전송

- 입력에 따른 결과들을 ClientSocket 객체를 통해 서버로 전송하도록 함
### 📄Code

<details>
    <summary> 데이터 전송 예시 </summary>
    <div markdown="1">

```c++
// 킥으로 적중한 캐릭터 정보를 서버로 전송
void APlayerControllerMainMap::SendKickResult(FHitResult& hit)
{
	if (hit.bBlockingHit)
	{
		TWeakObjectPtr<APlayerCharacter> player = Cast<APlayerCharacter>(hit.GetActor());
		if (player.IsValid())
		{
			clientSocket->SendKickedCharacters(player->GetPlayerNumber(), true);
		}
		else
		{
			TWeakObjectPtr<AZombieCharacter> zombie = Cast<AZombieCharacter>(hit.GetActor());
			if (zombie.IsValid())
			{
				clientSocket->SendKickedCharacters(zombie->GetNumber(), false);
			}
		}
	}
}
```
<br>
    </div>
</details>

---

### ⚙아이템 장착, 무기 무장
- 아이템 장착, 무기 무장 등의 동작을 수행하고 연관된 객체들에 결과를 반영하도록 함
### 📄Code

<details>
    <summary> 아이템 장착 및 무기 무장 예시 </summary>
    <div markdown="1">

```c++
// 마우스 휠 입력을 통해 장착 중인 무기를 변경함
void APlayerControllerMainMap::WheelRolled()
{
	if (inventoryComponent->IsAnyWeaponArmed())
	{
		auto changedWeaponActor = inventoryComponent->ChangeWeapon();
		if (changedWeaponActor.IsValid())
		{
			onWeaponArmed.ExecuteIfBound(changedWeaponActor->GetItemObject().Get());
			myCharacter->ChangeWeapon(changedWeaponActor);

			FGameplayEventData payloadData;
			UAbilitySystemBlueprintLibrary::SendGameplayEventToActor(myCharacter, UD_EVENT_CHARACTER_CHANGEWEAPON, payloadData);

			clientSocket->ChangeWeapon(changedWeaponActor->GetItemID());
		}
	}
}

void APlayerControllerMainMap::ArmWeapon()
{
	const EWeaponType currentWeaponType = inventoryComponent->GetCurrentWeaponType();
	if (currentWeaponType == EWeaponType::NONE)
	{
		auto itemActor = inventoryComponent->ArmRecentWeapon();
		if (itemActor.IsValid() && myCharacter->ArmWeapon(itemActor))
		{
			onWeaponArmed.ExecuteIfBound(itemActor->GetItemObject().Get());
			clientSocket->ArmWeapon(itemActor->GetItemID());
		}
	}
}

void APlayerControllerMainMap::DisarmWeapon()
{
	const EWeaponType weaponType = inventoryComponent->GetCurrentWeaponType();
	if (weaponType != EWeaponType::NONE && myCharacter->DisarmWeapon())
	{
		inventoryComponent->DisarmWeapon();
		clientSocket->DisarmWeapon();
		onWeaponArmed.ExecuteIfBound(nullptr);
	}
}

void APlayerControllerMainMap::EquipItem(const int boxNumber, TWeakObjectPtr<AItemBase> itemActor)
{
	DEquipItem.ExecuteIfBound(itemActor->GetItemObject().Get(), boxNumber);
	inventoryComponent->EquipItem(boxNumber, itemActor);
	myCharacter->EquipItem(itemActor, boxNumber);

	itemActor->GetItemObject()->SetOwnerController(this);
	itemActor->GetItemObject()->SetOwnerCharacter(myCharacter);

	PlayItemPickUpSound();
}

void APlayerControllerMainMap::UnequipItem(TWeakObjectPtr<AItemBase> itemActor)
{
	if (myCharacter->GetArmedWeapon() == itemActor)
	{
		onWeaponArmed.ExecuteIfBound(nullptr);
	}
	myCharacter->UnEquipItem(itemActor);
	inventoryComponent->UnequipItem(itemActor);

	PlayItemPickUpSound();
}
```
<br>
    </div>
</details>