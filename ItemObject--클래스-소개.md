# ItemObject (UObject 상속)
- 아이템에서 내부적인 데이터를 담고 있는 핵심, UObject를 상속함
- 플레이어가 아이템을 획득한 경우 ItemBase로 부터 꺼내어져 플레이어의 인벤토리에 저장되고 ItemBase는 비활성화 되고 오브젝트 풀링됨
- 아이템 ID, 아이템 타입, 수량, 타입에 따른 구체적인 정보 등과 같은 아이템의 모든 데이터를 가지고 있음
- 아이템 유형에 따라 소모 가능한 ItemConsumable, 무기나 장비 같은 영구 아이템인 ItemPermanent 파생 클래스로 나뉨
### ⚙ItemObject
### 📄Code

<details>
    <summary> ItemObject.h </summary>
    <div markdown="1">

```c++
UCLASS(Abstract)
class UNTILDAWN_API UItemObject : public UObject
{
	GENERATED_BODY()

public:

	UItemObject();
	~UItemObject() = default;

	DelegateUpdateItemQuantity DUpdateItemQuantity;

	void Init(const FString& itemId, FItemInfo newInfo, TMap<FString, TSharedPtr<FJsonValue>> concreteInfoMap, FItemAsset newAsset);

protected:

	virtual void ParseItemConcreteInfo(TMap<FString, TSharedPtr<FJsonValue>>& concreteInfoMap) PURE_VIRTUAL(UItemObject::ParseItemConcreteInfo, );

	virtual void MakeItemFunction() PURE_VIRTUAL(UItemObject::MakeItemFunction, );

public:

	/* Getter Setter */

	void Rotate();

	void ResetOwner();

	/* 아이템 오너 */

	void SetOwnerController(TWeakObjectPtr<APlayerControllerMainMap> controller);

	FORCEINLINE TWeakObjectPtr<APlayerControllerMainMap> GetOwnerController() const { return ownerController; }

	void SetOwnerCharacter(TWeakObjectPtr<APlayerCharacter> character);

	FORCEINLINE TWeakObjectPtr<APlayerCharacter> GetOwnerCharacter() const { return ownerCharacter; }

	/* 아이템 정보 */

	FORCEINLINE FString GetItemID() const { return itemID; }

	FORCEINLINE FItemInfo GetItemInfo() const { return itemInfo; }

	FORCEINLINE EItemMainType GetItemType() const { return itemInfo.itemType; }

	FORCEINLINE bool GetIsConsumable() const { return itemInfo.isConsumable; }

	void SetItemQuantity(const uint8 quantity);

	FORCEINLINE uint16 GetItemQuantity() const { return itemInfo.quantity; }

	/* 아이템 에셋 */

	FORCEINLINE USkeletalMesh* GetSkeletalMesh() const { return itemAsset.skeletalMesh; }

	FORCEINLINE UStaticMesh* GetStaticMesh() const { return itemAsset.staticMesh; }

	FORCEINLINE FName GetSocketName() const { return itemAsset.socketName; }

	UMaterialInstance* GetIcon() const;

	UMaterialInstance* GetRotatedIcon() const;

	FORCEINLINE const FGameplayTagContainer& GetGameplayTags() { return itemAsset.gameplayTags; };

	TSubclassOf<UGameplayAbility> GetAbility(const EInputType inputType);

	/* 아이템 UI 정보 */

	FIntPoint GetDimensions() const;

	FIntPoint GetRotatedDimensions() const;

	FORCEINLINE bool IsRotated() const { return rotated; }

	void SetTopLeft(const FTile& newTopLeft);

	FORCEINLINE FTile GetTopLeft() const { return topLeft; }

private:

	TWeakObjectPtr<APlayerControllerMainMap> ownerController;

	TWeakObjectPtr<APlayerCharacter> ownerCharacter;

	FString itemID;

	FItemAsset itemAsset;

	FItemInfo itemInfo;

	bool rotated;

	FTile topLeft;
	
};
```
<br>
    </div>
</details>

<details>
    <summary> ItemObject.cpp </summary>
    <div markdown="1">

```c++
void UItemObject::Init(const FString& itemId, FItemInfo newInfo, TMap<FString, TSharedPtr<FJsonValue>> concreteInfoMap, FItemAsset newAsset)
{
	itemID = itemId;
	itemInfo = newInfo;
	itemAsset = newAsset;
	ParseItemConcreteInfo(concreteInfoMap);
	MakeItemFunction();
}

void UItemObject::Rotate()
{
	rotated = !rotated;
}

void UItemObject::ResetOwner()
{
	ownerController.Reset();
	ownerCharacter.Reset();
}

void UItemObject::SetOwnerController(TWeakObjectPtr<APlayerControllerMainMap> controller)
{
	ownerController = controller;
}

void UItemObject::SetOwnerCharacter(TWeakObjectPtr<APlayerCharacter> character)
{
	ownerCharacter = character;
}

void UItemObject::SetItemQuantity(const uint8 quantity)
{
	itemInfo.quantity = quantity;
	DUpdateItemQuantity.ExecuteIfBound(quantity);
}

UMaterialInstance* UItemObject::GetIcon() const
{
	if (rotated)
	{
		return itemAsset.iconRotated;
	}
	else
	{
		return itemAsset.icon;
	}
}

UMaterialInstance* UItemObject::GetRotatedIcon() const
{
	return itemAsset.iconRotated;
}

TSubclassOf<UGameplayAbility> UItemObject::GetAbility(const EInputType inputType)
{
	if (itemAsset.abilities.Find(inputType))
	{
		return itemAsset.abilities[inputType];
	}
	return nullptr;
}

FIntPoint UItemObject::GetDimensions() const
{
	if (IsRotated())
	{
		return FIntPoint(itemInfo.itemGridSize.Y, itemInfo.itemGridSize.X);
	}
	else
	{
		return itemInfo.itemGridSize;
	}
}

FIntPoint UItemObject::GetRotatedDimensions() const
{
	return FIntPoint(itemInfo.itemGridSize.Y, itemInfo.itemGridSize.X);
}

void UItemObject::SetTopLeft(const FTile& newTopLeft)
{
	topLeft = newTopLeft;
}
```
<br>
    </div>
</details>