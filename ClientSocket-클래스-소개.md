# ClientSocket (FRunnable 상속)
- GameInstance가 멤버로 소유하고 싱글톤으로 구현
- 서버와 연결하고 데이터를 주고받는 클래스
### ⚙데이터 수신
- 서버로 부터 수신한 데이터를 메시지 큐에 채워 게임모드가 빼갈 수 있게 함
### 📄Code

<details>
    <summary> 서버 데이터 수신 코드 </summary>
    <div markdown="1">

```c++
bool ClientSocket::Init()
{
	bRun = true;
	return true;
}

uint32 ClientSocket::Run()
{
	FPlatformProcess::Sleep(0.05);
	while (bRun)
	{
		std::stringstream recvStream;
		int recvBytes = recv(clientSocket, recvBuf, PACKET_SIZE, 0);

		if (recvBytes <= 0)
			break;

		recvStream << recvBuf;
		messageQ.Enqueue(std::move(recvStream));
	}
	return 0;
}

void ClientSocket::Exit()
{
	WLOG(TEXT("[Log] : Thread exit."));
}

void ClientSocket::Stop()
{
	if (!bRun) return;
	bRun = false;
	WLOG(TEXT("[Log] : Thread stopped."));
	if (clientSocket)
	{
		closesocket(clientSocket);
		WSACleanup();
		WLOG(TEXT("[Log] : Closed the connection to server."));
	}
}
```
<br>
    </div>
</details>

---

### ⚙데이터 전송
- 플레이어 컨트롤러가 호출하는 각종 데이터 전송함수를 제공
### 📄Code

<details>
    <summary> 데이터 전송 함수 예시 </summary>
    <div markdown="1">

```c++
void ClientSocket::SendAccountInfo(const FText& id, const FText& pw, const bool isLogin)
{
	std::stringstream sendStream;
	if (isLogin)
	{
		sendStream << static_cast<int>(EPacketType::LOGIN) << "\n";
	}
	else
	{
		sendStream << static_cast<int>(EPacketType::SIGNUP) << "\n";
	}
	std::string tempId(TCHAR_TO_UTF8(*id.ToString()));
	std::string tempPw(TCHAR_TO_UTF8(*pw.ToString()));
	sendStream << tempId << "\n";
	sendStream << tempPw << "\n";

	Send(sendStream);
}

void ClientSocket::Send(std::stringstream& sendStream)
{
	send(clientSocket, (CHAR*)sendStream.str().c_str(), sendStream.str().length(), 0);
}
```
<br>
    </div>
</details>

---
