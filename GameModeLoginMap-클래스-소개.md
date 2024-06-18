# GameModeLoginMap (AGameModeBase 상속)
### ⚙좀비 관련 동작을 처리하는 워커 스레드 생성
- 로그인 맵에서 로그인 및 회원가입에 대한 처리를 담당하는 역할
- ClientSocket 객체의 메시지 큐로 부터 데이터를 빼와서 로그인, 회원가입과 같은 처리를 진행함
- 로그인이 성공하면 게임 맵으로 LevelTransition
### 📄Code

<details>
    <summary> GameModeLoginMap.h </summary>
    <div markdown="1">

```c++
UCLASS()
class UNTILDAWN_API APlayerControllerLoginMap : public APlayerController
{
	GENERATED_BODY()

public:

	APlayerControllerLoginMap();

	virtual void BeginPlay() override;

	void SetSocket(ClientSocket* socket);

	void SetSignUpMessageText(const bool isGranted);

	void SetLoginMessageTextAndLoginToMap(const bool isGranted, FString playerID = TEXT(""), const int playerNumber = -1);

protected:

	UFUNCTION()
	void ReceiveAccountInfo(const FText& id, const FText& pw, const bool isLogin);

	void StartLevelTransition();
	
private:

	ClientSocket* clientSocket;

	UPROPERTY()
	AHUDLoginMap* loginMapHUD;

	FTimerHandle levelTransitionTimer;

};
```
<br>
    </div>
</details>

<details>
    <summary> GameModeLoginMap.cpp </summary>
    <div markdown="1">

```c++
APlayerControllerLoginMap::APlayerControllerLoginMap()
{
	bShowMouseCursor = false;
}

void APlayerControllerLoginMap::BeginPlay()
{
	Super::BeginPlay();

	loginMapHUD = Cast<AHUDLoginMap>(GetHUD());
	if (loginMapHUD)
	{
		loginMapHUD->DSendAccountInfo.BindUFunction(this, FName("ReceiveAccountInfo"));
	}

	FInputModeUIOnly uiInputMode;
	SetInputMode(uiInputMode);
}

void APlayerControllerLoginMap::SetSocket(ClientSocket* socket)
{
	clientSocket = socket;
}

// HUD에서 위젯을 통해 입력한 계정 정보를 ClientSocket을 통해 서버로 전송
void APlayerControllerLoginMap::ReceiveAccountInfo(const FText& id, const FText& pw, const bool isLogin)
{
	clientSocket->SendAccountInfo(id, pw, isLogin);
}

// 회원가입 성공 여부 신호를 수신
void APlayerControllerLoginMap::SetSignUpMessageText(const bool isGranted)
{
	loginMapHUD->SetSignUpMessageBox(isGranted);
}

// 서버로부터 로그인 성공 신호를 받으면 타이머로 2초후 게임 맵으로 레벨 트랜지션
void APlayerControllerLoginMap::SetLoginMessageTextAndLoginToMap(const bool isGranted, FString playerID, const int playerNumber)
{
	loginMapHUD->SetLoginMessageBox(isGranted);
	if (isGranted)
	{
		GetWorldTimerManager().SetTimer(levelTransitionTimer, this, &APlayerControllerLoginMap::StartLevelTransition, 2.f, false);
	}
}

void APlayerControllerLoginMap::StartLevelTransition()
{
	UGameplayStatics::OpenLevel(this, TEXT("MainMap"));
}
```
<br>
    </div>
</details>

---