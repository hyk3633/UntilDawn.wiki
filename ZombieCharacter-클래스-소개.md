# ZombieCharacter (ACharacter 상속)
- 게임에서 몬스터와 같은 역할
- 서버로부터 스테이트를 전달받아 움직임
- ChaseState 일 때는 다음에 이동할 위치를 전달받아 현재 위치와 다음 위치를 보간하며 이동함
### ⚙상태 갱신
- 서버로 부터 갱신해야 하는 정보를 받고 비트마스킹으로 갱신해야 할 값을 해석
### 📄Code

<details>
    <summary> 상태 갱신 </summary>
    <div markdown="1">

```c++
void AZombieCharacter::SetZombieInfo(const ZombieInfo& info)
{
	const int bitMax = static_cast<int>(ZIBT::MAX);
	for (int bit = 0; bit < bitMax; bit++)
	{
		if (info.recvInfoBitMask & (1 << bit))
		{
			ProcessZombieInfo(info, bit);
		}
	}
}

void AZombieCharacter::ProcessZombieInfo(const ZombieInfo& info, const int bitType)
{
	ZIBT type = static_cast<ZIBT>(bitType);
	switch (type)
	{
		case ZIBT::Location:
		{
			SetActorLocation(FVector(info.location.X, info.location.Y, GetActorLocation().Z));
			break;
		}
		case ZIBT::Rotation:
		{
			SetActorRotation(info.rotation);
			break;
		}
		case ZIBT::State:
		{
			SetZombieState(info.state);
			break;
		}
		case ZIBT::TargetNumber:
		{
			break;
		}
		case ZIBT::NextLocation:
		{
			SetNextLocation(info.nextLocation);
			break;
		}
	}
}
```
<br>
    </div>
</details>

---

### ⚙이동
- 서버로부터 받은 데이터에 다음 위치 값이 있으면 이동 시작
### 📄Code

<details>
    <summary> 이동 </summary>
    <div markdown="1">

```c++
// 서버로 부터 전달받은 데이터에 NextLocation 값이 있으면 이동 시작
void AZombieCharacter::SetNextLocation(const FVector& nextLoc)
{
	if (nextLoc.X != nextPoint.X || nextLoc.Y != nextPoint.Y)
	{
		nextPoint = nextLoc;
		nextDirection = (nextPoint - GetActorLocation()).GetSafeNormal();
		const float dist = FVector::Distance(nextPoint, GetActorLocation());
		if (GetWorldTimerManager().IsTimerActive(movementUpdateTimer) == false && dist >= 1.f)
		{
			GetWorldTimerManager().SetTimer(movementUpdateTimer, this, &AZombieCharacter::StartMovementUpdate, interval, true);
		}
	}
}
// 타겟 캐릭터와 거리를 계산하여 계속 이동할지 판단
void AZombieCharacter::StartMovementUpdate()
{
	if (IsValid(targetPlayer))
	{
		const float dist = FVector::Distance(GetActorLocation(), targetPlayer->GetActorLocation());
		if (dist > 70.f && dist <= 1200.f)
		{
			FollowPath();
			return;
		}
	}
	else
	{
		GetWorldTimerManager().ClearTimer(movementUpdateTimer);
	}
}
// 다음 위치까지의 거리를 계산하여 계속 이동할지 판단
void AZombieCharacter::FollowPath()
{
	const float dist = FVector::Distance(nextPoint, GetActorLocation());
	if (dist <= 1)
	{
		GetWorldTimerManager().ClearTimer(movementUpdateTimer);
	}
	else
	{
		UpdateMovement();
	}
}
// 다음 위치까지 보간을 통해 이동
void AZombieCharacter::UpdateMovement()
{
	const float maxStep = speed * interval;
	FVector nextLocation;
	if ((nextPoint - GetActorLocation()).Size() > maxStep)
	{
		nextLocation = GetActorLocation() + (nextDirection * speed * interval);
	}
	else
	{
		nextLocation = nextPoint;
	}
	VectorTruncate(nextLocation);
	SetActorLocation(FVector(nextLocation.X, nextLocation.Y, GetActorLocation().Z));
	FRotator nextRotation = FMath::RInterpTo(GetActorRotation(), nextDirection.Rotation(), GetWorld()->GetDeltaSeconds(), 15.f);
	SetActorRotation(FRotator(0.f, nextRotation.Yaw, 0.f));
}
```
<br>
    </div>
</details>