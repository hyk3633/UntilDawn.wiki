# GameModeMainMap (AGameModeBase 상속)
- 아이템, 좀비 캐릭터, 플레이어 캐릭터, 투사체와 같은 게임 내 모든 액터들을 총괄
- 메인 맵에서 동기화 등과 같은 액터들에 대한 처리를 담당하는 역할
### ⚙패킷 처리
- ClientSocket 객체의 메시지 큐로 부터 데이터를 빼와서 각종 패킷 타입에 따른 처리를 진행함
### 📄Code

<details>
    <summary> 패킷 처리 </summary>
    <div markdown="1">

```c++
// 패킷 타입 Enum을 key로 하는 맵에 해당 패킷 처리 함수 포인터를 value로 하는 맵에 함수 포인터 저장
void AGameModeMainMap::BeginPlay()
{
	Super::BeginPlay();

	check(playerCharacterClass);
	
	// 월드 정보 초기화
	packetCallbacks[EPacketType::WORLD_INITIAL_INFO]		= &AGameModeMainMap::InitializeWorld;
	
	// 플레이어 정보 및 상태 동기화
	packetCallbacks[EPacketType::SPAWN_PLAYER]			= &AGameModeMainMap::SpawnNewPlayerCharacter;
	packetCallbacks[EPacketType::PLAYER_INITIAL_INFO]		= &AGameModeMainMap::InitializePlayerInitialInfo;
	packetCallbacks[EPacketType::PLAYER_INVENTORY]			= &AGameModeMainMap::InitializePlayerPossessedItems;
	packetCallbacks[EPacketType::PLAYER_EQUIPMENT]			= &AGameModeMainMap::InitializePlayerEquippedItems;
	packetCallbacks[EPacketType::SYNCH_PLAYER]			= &AGameModeMainMap::SynchronizePlayers;
	packetCallbacks[EPacketType::HEALTH_CHANGED]			= &AGameModeMainMap::UpdateCharacterHealth;
	packetCallbacks[EPacketType::PLAYER_DEAD]			= &AGameModeMainMap::ProcessPlayerDead;
	packetCallbacks[EPacketType::PLAYER_RESPAWN]			= &AGameModeMainMap::RespawnPlayer;
	packetCallbacks[EPacketType::PLAYER_DISCONNECTED]		= &AGameModeMainMap::ProcessDisconnectedPlayer;
	
	// 플레이어의 공격 동기화
	packetCallbacks[EPacketType::ACTIVATE_WEAPON_ABILITY]	        = &AGameModeMainMap::ActivateWeaponAbility;
	packetCallbacks[EPacketType::ATTACK_RESULT]			= &AGameModeMainMap::ProcessAttackResult;
	packetCallbacks[EPacketType::KICKED_CHARACTERS]			= &AGameModeMainMap::ProcessKickedCharacters;
	packetCallbacks[EPacketType::PROJECTILE]			= &AGameModeMainMap::ReplicateProjectile;

	...
}
// ClientSocket의 메시지 큐에서 데이터를 빼와 처리함
void AGameModeMainMap::ProcessPacket()
{
	check(clientSocket);
	if (clientSocket->messageQ.IsEmpty())
		return;

	std::stringstream recvStream;
	clientSocket->messageQ.Dequeue(recvStream);

	int packetType = -1;
	recvStream >> packetType;
	if (packetCallbacks.find(static_cast<EPacketType>(packetType)) == packetCallbacks.end())
	{
		PLOG(TEXT("Invalid packet number! : type number %d"), packetType);
	}
	else
	{
		(this->*packetCallbacks[static_cast<EPacketType>(packetType)])(recvStream);
	}
}
```
<br>
    </div>
</details>

---

### ⚙액터 동기화
- 메인 맵에서 동기화 등과 같은 액터들에 대한 처리를 담당하는 역할
### 📄Code

<details>
    <summary> 동기화 코드 예시 </summary>
    <div markdown="1">

```c++
void AGameModeMainMap::SynchronizePlayers(std::stringstream& recvStream)
{
	PlayerInfoSet playerInfoSet;
	float pitch = 0.f;
	recvStream >> playerInfoSet >> pitch;

	for (auto& playerInfo : playerInfoSet.characterInfoMap)
	{
		
		if (playerInfo.first != myNumber && playerCharacterMap.Find(playerInfo.first))
		{
			APlayerCharacter* character = playerCharacterMap[playerInfo.first];
			CharacterInfo& info = playerInfo.second;
	
			if (IsValid(character))
			{
				const FVector velocity = FVector(info.velocityX, info.velocityY, info.velocityZ);
				character->AddMovementInput(velocity);
				character->SetActorRotation(FRotator(info.pitch, info.yaw, info.roll));
				character->SetActorLocation(FVector(info.vectorX, info.vectorY, info.vectorZ));
				character->SetPitch(pitch);
				character->SetTargetSpeed(velocity.Length());
			}
		}
	}
}
```
<br>
    </div>
</details>