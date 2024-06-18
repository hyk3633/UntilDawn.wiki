# ItemBase (AActor 상속)
- 아이템에서 외형을 담당하는 액터
- 플레이어가 아이템을 장착하는 경우 플레이어 캐릭터의 스켈레탈 메쉬에 부착됨
- 실질적인 데이터를 담당하는 ItemObject를 소유하며 ItemObject를 보관하는 그릇 역할을 한다고 볼 수 있음
### ⚙ItemBase
### 📄Code

<details>
    <summary> ItemBase.h </summary>
    <div markdown="1">

```c++
UCLASS()
class UNTILDAWN_API AItemBase : public AActor, public IPoolableActor
{
	GENERATED_BODY()
	
public:	

	AItemBase();

	/* 풀러블 액터 인터페이스 가상 함수 */

	virtual void ActivateActor() override;

	virtual void DeactivateActor() override;

	virtual bool IsActorActivated() override;

	/* 활성화 */

	void ActivateFieldMode();

	void ActivateEquipMode(const EItemMainType itemType);

	/* Getter Setter */

	FString GetItemID() const;

	void SetItemObject(TWeakObjectPtr<UItemObject> newItemCore);

	FORCEINLINE TWeakObjectPtr<UItemObject> GetItemObject() const { return itemObj; }

	EItemMainType GetItemType();

	FORCEINLINE USkeletalMeshComponent* GetSkeletalMesh() const { return skeletalMesh; }

	FORCEINLINE UStaticMeshComponent* GetStaticMesh() const { return staticMesh; }

	FName GetSocketName() const;

	const FGameplayTagContainer& GetGameplayTags();

	/* 포스트 프로세스 */

	void RenderCustomDepthOn();

	void RenderCustomDepthOff();

private:

	UPROPERTY()
	USceneComponent* scene;

	TWeakObjectPtr<UItemObject> itemObj;

	UPROPERTY(EditDefaultsOnly)
	UStaticMeshComponent* staticMesh;

	UPROPERTY(EditDefaultsOnly)
	USkeletalMeshComponent* skeletalMesh;

	bool isActive;

};
```
<br>
    </div>
</details>

<details>
    <summary> ItemBase.cpp </summary>
    <div markdown="1">

```c++
void AItemBase::ActivateActor()
{
	isActive = true;
}

void AItemBase::DeactivateActor()
{
	skeletalMesh->SetVisibility(false);
	skeletalMesh->SetCollisionProfileName(FName("DeactivatedItem"));
	staticMesh->SetVisibility(false);
	staticMesh->SetCollisionProfileName(FName("DeactivatedItem"));
	itemObj.Reset();
	isActive = false;
}

bool AItemBase::IsActorActivated()
{
	return isActive;
}

void AItemBase::ActivateFieldMode()
{
	skeletalMesh->SetVisibility(true);
	skeletalMesh->SetCollisionProfileName(FName("ActivatedItem"));
	staticMesh->SetVisibility(true);
	staticMesh->SetCollisionProfileName(FName("ActivatedItem"));
}

void AItemBase::ActivateEquipMode(const EItemMainType itemType)
{
	if (itemType == EItemMainType::ArmourItem)
	{
		skeletalMesh->SetVisibility(false);
	}
	else
	{
		skeletalMesh->SetVisibility(true);
	}
	skeletalMesh->SetCollisionResponseToChannel(ECC_ItemTrace, ECR_Ignore);
	isActive = true;
}

FString AItemBase::GetItemID() const
{
	return itemObj->GetItemID();
}

void AItemBase::SetItemObject(TWeakObjectPtr<UItemObject> newItemObj)
{
	itemObj = newItemObj;
	skeletalMesh->SetSkeletalMesh(newItemObj->GetSkeletalMesh());
	staticMesh->SetStaticMesh(newItemObj->GetStaticMesh());
}

EItemMainType AItemBase::GetItemType()
{
	if (itemObj.IsValid())
	{
		return itemObj->GetItemType();
	}
	return EItemMainType::MAX;
}

FName AItemBase::GetSocketName() const
{
	return itemObj->GetSocketName();
}

const FGameplayTagContainer& AItemBase::GetGameplayTags()
{
	return itemObj->GetGameplayTags();
}

void AItemBase::RenderCustomDepthOn()
{
	skeletalMesh->SetRenderCustomDepth(true);
	staticMesh->SetRenderCustomDepth(true);
}

void AItemBase::RenderCustomDepthOff()
{
	skeletalMesh->SetRenderCustomDepth(false);
	staticMesh->SetRenderCustomDepth(false);
}
```
<br>
    </div>
</details>