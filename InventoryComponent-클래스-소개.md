# InventoryComponent (UActorComponent 상속)
- PlayerControllerMainMap이 소유하는 액터 컴포넌트
- 플레이어가 획득한 아이템과 장착 무기를 관리하고 관련 정보 및 사용 함수 제공
### ⚙무기 무장
### 📄Code

<details>
    <summary> 무기 무장 및 변경 </summary>
    <div markdown="1">

```c++
TWeakObjectPtr<AItemBase> UInventoryComponent::ArmRecentWeapon()
{
	if (armedWeapon.IsValid())
	{
		return nullptr;
	}

	if (recentWeaponSlot != -1)
	{
		armedWeapon = equippedItems[recentWeaponSlot];
		return armedWeapon;
	}

	for (uint8 i = 0; i < equippedItems.Num(); i++)
	{
		if (equippedItems[i].IsValid())
		{
			armedWeapon = equippedItems[i];
			recentWeaponSlot = i;
			return armedWeapon;
		}
	}
	return nullptr;
}

void UInventoryComponent::DisarmWeapon()
{
	armedWeapon.Reset();
}

TWeakObjectPtr<AItemBase> UInventoryComponent::ChangeWeapon()
{
	if (recentWeaponSlot == -1)
		return nullptr;

	const uint8 size = equippedItems.Num();

	uint8 nextIndex = recentWeaponSlot, count = 0;
	while (count < size - 1)
	{
		++count;
		nextIndex = (nextIndex + 1) % size;
		if (equippedItems[nextIndex].IsValid() && (equippedItems[nextIndex]->GetItemType() == EItemMainType::RangedWeapon || equippedItems[nextIndex]->GetItemType() == EItemMainType::MeleeWeapon))
		{
			recentWeaponSlot = nextIndex;
			armedWeapon = equippedItems[nextIndex];
			return armedWeapon;
		}
	}
	return nullptr;
}
```
<br>
    </div>
</details>

---

### ⚙아이템 사용
### 📄Code

<details>
    <summary> 아이템 사용 </summary>
    <div markdown="1">

```c++
void UInventoryComponent::UsingConsumableItemOfType(const EItemMainType itemType)
{
	TWeakObjectPtr<UItemConsumable> consuambleItemObj = Cast<UItemConsumable>(GetItemObjectOfType(itemType));
	if (consuambleItemObj.IsValid())
	{
		consuambleItemObj->Using();
	}
}

void UInventoryComponent::Attack()
{
	if (armedWeapon.IsValid())
	{
		TWeakObjectPtr<UItemPermanent> permanentItem = Cast<UItemPermanent>(armedWeapon->GetItemObject());
		if (permanentItem.IsValid())
		{
			permanentItem->Using(armedWeapon->GetSkeletalMesh());
		}
	}
}
```
<br>
    </div>
</details>

---

### ⚙소유한 아이템 정보 반환 함수
### 📄Code

<details>
    <summary> 소유한 아이템 정보 반환 함수 </summary>
    <div markdown="1">

```c++
bool UInventoryComponent::IsWeaponUsable()
{
	if (armedWeapon.IsValid())
	{
		if (armedWeapon->GetItemType() == EItemMainType::RangedWeapon)
		{
			if (GetItemObjectOfType(EItemMainType::AmmoItem).IsValid())
			{
				return true;
			}
		}
		else
		{
			return true;
		}
	}
	return false;
}

TWeakObjectPtr<UItemAmmo> UInventoryComponent::FindAmmo(const EAmmoType ammoType)
{
	for (auto& pair : items)
	{
		if (pair.Key->GetItemType() == EItemMainType::AmmoItem)
		{
			TWeakObjectPtr<UItemAmmo> ammoItem = Cast<UItemAmmo>(pair.Key);
			if (ammoItem->GetAmmoType() == ammoType)
			{
				return ammoItem;
			}
		}
	}
	return nullptr;
}

EWeaponType UInventoryComponent::GetCurrentWeaponType() const
{
	if (armedWeapon.IsValid())
	{
		auto permanentItem = Cast<UItemPermanent>(armedWeapon->GetItemObject());
		return StaticCast<EWeaponType>(permanentItem->GetItemSubType());
	}
	return EWeaponType::NONE;
}
```
<br>
    </div>
</details>