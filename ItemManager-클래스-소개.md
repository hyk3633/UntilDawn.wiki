# ItemManager (UActorComponent 상속)
- 게임 내의 아이템을 스폰하고 관리하는 역할
- 플레이어가 획득한 아이템, 장착한 아이템, 소모되어 파괴되는 아이템을 구분하여 관리
### ⚙아이템 생성
### 📄Code

<details>
    <summary> 아이템 생성 </summary>
    <div markdown="1">

```c++
TWeakObjectPtr<AItemBase> UItemManager::SpawnItem(const FString& itemID, const int itemKey)
{
	auto itemObj = CreateItemObject(itemID, itemKey);

	auto actor = itemPooler->GetPooledActor();
	if (actor.IsValid() == false)
	{
		itemPooler->SpawnPoolableActor(10);
		actor = itemPooler->GetPooledActor();
	}

	TWeakObjectPtr<AItemBase> itemActor = Cast<AItemBase>(actor);
	check(itemActor.IsValid());
	itemActor->SetItemObject(itemObj);
	itemActor->ActivateFieldMode();

	itemActorMap.Add(itemID, itemActor.Get());

	return itemActor;
}

TWeakObjectPtr<UItemObject> UItemManager::CreateItemObject(const FString& itemID, const int itemKey)
{
	const FItemInfo& itemInfo = jsonParser->GetItemCommonInfo(itemKey);
	UItemObject* itemObj = NewItemObject(itemInfo.itemType);
	check(itemObj);
	itemObj->Init(itemID, itemInfo, jsonParser->GetItemConcreteInfoMap(itemKey), GetItemAssetMap(itemKey));
	if (itemObj->GetItemInfo().isConsumable)
	{
		TWeakObjectPtr<UItemConsumable> itemConsumable = Cast<UItemConsumable>(itemObj);
		itemConsumable->DItemExhaust.BindUFunction(this, FName("ItemExhausted"));
	}
	itemObjectMap.Add(itemID, itemObj);
	return itemObj;
}

UItemObject* UItemManager::NewItemObject(const EItemMainType itemType)
{
	switch (itemType)
	{
	case EItemMainType::MeleeWeapon:
		return NewObject<UItemMeleeWeapon>(GetWorld());
	case EItemMainType::RangedWeapon:
		return NewObject<UItemProjectileWeapon>(GetWorld());
	case EItemMainType::RecoveryItem:
		return NewObject<UItemRecovery>(GetWorld());
	case EItemMainType::AmmoItem:
		return NewObject<UItemAmmo>(GetWorld());
	case EItemMainType::ArmourItem:
		return NewObject<UItemArmour>(GetWorld());
	default:
		return nullptr;
	}
}
```
<br>
    </div>
</details>

---

### ⚙게임 내 아이템 동기화
- 아이템 획득이나 소모로 인한 게임 내 아이템 상태 동기화
### 📄Code

<details>
    <summary> 아이템 상태 동기화 </summary>
    <div markdown="1">

```c++
void UItemManager::ItemPickedUp(const FString& itemID)
{
	if (itemActorMap.Find(itemID))
	{
		itemActorMap[itemID]->DeactivateActor();
		itemActorMap.Remove(itemID);
	}
}

void UItemManager::ItemPickedUpOtherPlayer(TWeakObjectPtr<APlayerCharacter> player, const FString& itemID)
{
	if (itemActorMap.Find(itemID))
	{
		auto itemObj = itemActorMap[itemID]->GetItemObject();
		itemObj->SetOwnerCharacter(player);

		AddPossessedItemsToMap(player->GetPlayerNumber(), itemObj);

		itemActorMap[itemID]->DeactivateActor();
		itemActorMap.Remove(itemID);
	}
}

void UItemManager::ItemEquipped(const int playerNumber, const FString& itemID, TWeakObjectPtr<AItemBase> itemActor)
{
	itemActorMap.Add(itemID, itemActor);
	AddEquippedItemsToMap(playerNumber, itemActor);
}

TWeakObjectPtr<AItemBase> UItemManager::DropItem(TWeakObjectPtr<UItemObject> droppedItemObj)
{
	TWeakObjectPtr<AItemBase> itemActor = GetItemActor(droppedItemObj->GetItemID());
	if (itemActor.IsValid()) 
	{
		itemActor->SetItemObject(droppedItemObj);
		itemActorMap.Add(droppedItemObj->GetItemID(), itemActor.Get());
		return itemActor;
	}
	return nullptr;
}

void UItemManager::OtherPlayerUseItem(TWeakObjectPtr<APlayerCharacter> player, const FString& itemID, const int consumedAmount)
{
	if (itemObjectMap.Find(itemID))
	{
		TWeakObjectPtr<UItemObject> itemObj = itemObjectMap[itemID];
		if (itemObj->GetIsConsumable())
		{
			TWeakObjectPtr<UItemConsumable> itemConsumable = Cast<UItemConsumable>(itemObj);
			itemConsumable->Using(consumedAmount);
		}
	}
}
```
<br>
    </div>
</details>

---

### ⚙ItemBase 또는 ItemObject 반환 함수 제공
- 오버로딩을 통해 다양한 매개변수로 ItemBase 또는 ItemObject를 가져올 수 있음
### 📄Code

<details>
    <summary> 좀비 워커 스레드 </summary>
    <div markdown="1">

```c++
TWeakObjectPtr<UItemObject> UItemManager::GetItemObject(const FString& itemID, const int itemKey, const int itemQuantity)
{
	auto itemObj = GetItemObject(itemID);
	if (itemObj.IsValid() == false)
	{
		itemObj = CreateItemObject(itemID, itemKey);
		itemObj->SetItemQuantity(itemQuantity);
		return itemObj;
	}
	else
	{
		return itemObj;
	}
}

TWeakObjectPtr<UItemObject> UItemManager::GetItemObject(const FString& itemID)
{
	if (itemObjectMap.Find(itemID))
	{
		return itemObjectMap[itemID];
	}
	else
	{
		return nullptr;
	}
}

TWeakObjectPtr<AItemBase> UItemManager::GetItemActor(const FString& itemID, const int itemKey, const int itemQuantity)
{
	auto itemObj = GetItemObject(itemID, itemKey, itemQuantity);
	return GetItemActor(itemObj);
}

TWeakObjectPtr<AItemBase> UItemManager::GetItemActor(const FString& itemID)
{
	auto itemObj = GetItemObject(itemID);
	return GetItemActor(itemObj);
}

TWeakObjectPtr<AItemBase> UItemManager::GetItemActor(TWeakObjectPtr<UItemObject> itemObj)
{
	TWeakObjectPtr<AItemBase> itemActor = Cast<AItemBase>(itemPooler->GetPooledActor());

	if (itemActor.IsValid())
	{
		itemActor->SetItemObject(itemObj);
		itemActorMap.Add(itemObj->GetItemID(), itemActor);
		return itemActor;
	}

	return nullptr;
}

TWeakObjectPtr<AItemBase> UItemManager::GetItemActorInField(const FString& itemID)
{
	if (itemActorMap.Find(itemID))
	{
		return itemActorMap[itemID];
	}
	else
	{
		return nullptr;
	}
}
```
<br>
    </div>
</details>