---
layout: ssketch-article
ssketch_styles: true
article_body_class: ssketch-event-delivery
featured: true
project_slug: ssketch
number: '04'
order: 4
learning_order: 4
title: 게임 로직과 네트워크를 분리한 이벤트 전달 구조
short_title: 이벤트 전달 구조
short_category: 이벤트와 어댑터
series_category: Refactoring
detail_category: 서버 설계
permalink: /projects/ssketch/technical/event-delivery/
summary: 게임 진행 서비스가 만든 이벤트를 어댑터가 네트워크 알림에 연결한다. Unity에서는 방 서비스가 수신 알림으로 방 상태를 갱신하고 UI에 변경 이벤트를 전달한다.
result_label: 서버의 Port·Adapter · 클라이언트의 발행·구독
validation_scope: 서버 도메인 이벤트부터 Unity 방 상태와 UI 변경까지의 전달 흐름.
tags: [Refactoring, Architecture, EventDriven]
nav_context: projects
---

## 게임 규칙과 전송 책임을 나눈다/ 어댑터 패턴

게임 진행 서비스는 라운드와 페이즈를 계산하고, 그 결과를 도메인 이벤트로 만든다. <span class="notice-yellow">서비스는 인터페이스 타입으로 어댑터 객체를 가진다.</span> 서비스가 이벤트를 생성해 `Publish`하면, 어댑터의 `std::visit`가 이벤트 타입에 맞는 람다를 호출하고 브로드캐스터에 연결(호출)한다.

즉, <span class="notice-yellow">어댑터 자체가 이벤트 수신자(sink)다.</span> 게임 진행 서비스는 수신 인터페이스 타입으로 어댑터를 보유하고, 이벤트를 발행할 때 그 어댑터를 호출한다. 인터페이스와 구현체를 통해 게임 로직과 네트워크 전송의 경계를 나눈 Port·Adapter 구조다.

| 구성 | 역할 |
| --- | --- |
| 게임 진행 서비스 | 게임 규칙과 상태를 계산하고 결과 이벤트 생성 |
| 이벤트 수신 인터페이스 | 게임 진행 서비스가 외부에 결과를 전달하는 접점(Port) |
| 네트워크 어댑터 | 수신 인터페이스를 구현하고 이벤트 종류를 전송 동작(람다)에 연결(Adapter) |
| 브로드캐스터 | 결과를 패킷으로 구성하고 대상 세션을 선택해 송신 요청 |
| 참가자 세션 | 연결된 클라이언트로 패킷 전송 |

## 이벤트 전달과 비동기 송신 순서

서버가 클라이언트의 요청을 처리하고 그 결과를 여러 클라이언트에 알리는 구조다. 서버는 초기화 과정에서 네트워크 어댑터를 서비스의 이벤트 수신 인터페이스로 등록한다. 예를 들어 방 단위로 게임을 진행하는 서버는 방의 게임 진행을 시작할 때 어댑터를 연결할 수 있다.

<details class="ssketch-flow-diagram">
<summary>전체 구조도 펼쳐 보기</summary>
<div markdown="1">

```mermaid
%%{init: {"flowchart": {"rankSpacing": 24, "padding": 10}, "themeVariables": {"edgeLabelBackground": "#f7f3e8"}}}%%
flowchart TB
    accTitle: 클라이언트 요청부터 결과 알림까지
    accDescr: 서버가 클라이언트의 수신 바이트를 패킷 단위로 나눈다. 헤더의 식별자로 핸들러를 선택하고, 본문에서 읽은 값으로 요청을 검증해 도메인 로직을 실행한다. 서비스가 이벤트를 발행하면 어댑터가 처리 함수를 호출한다. 브로드캐스터가 보낸 알림은 대상 클라이언트의 상태에 반영된다.

    Request["클라이언트<br/>요청 패킷 전송"] --> Receive["서버 수신 버퍼<br/>헤더의 길이로 패킷 분리"]
    Receive --> Dispatch["패킷 디스패처<br/>식별자로 핸들러 선택"]
    Dispatch -->|본문 데이터| Handler["요청 핸들러<br/>내용 검증 · 서비스 호출"]
    Handler --> Service["도메인 서비스<br/>상태 변경 · 이벤트 발행"]
    Service -->|이벤트 수신 인터페이스| Adapter["네트워크 어댑터<br/>이벤트별 처리 함수 호출"]
    Adapter --> Broadcaster["브로드캐스터<br/>알림 구성 · 수신 대상 선택"]
    Broadcaster -->|결과 알림| Client["대상 클라이언트<br/>알림 수신 · 상태 반영"]

    classDef step fill:#fffdf8,stroke:#a99c88,color:#111111
    classDef emphasis fill:#fff4cc,stroke:#96650f,color:#111111,stroke-width:2px
    class Request,Receive,Dispatch,Handler,Service,Broadcaster,Client step
    class Adapter emphasis
    linkStyle default stroke:#54483b
```

</div>
</details>

### SSketch 예시 · 게임 시작

준비 요청(2503)이 게임 시작 알림(2900)으로 이어지는 경로를 카드 순서대로 따라간다. 호출 표기 `영역::함수(매개변수: 인자)`에서 콜론 왼쪽은 함수의 매개변수 이름이고 오른쪽은 전달한 값이다.

<div id="코드로-따라가는-게임-시작-요청" class="ssketch-code-flow" markdown="1">

<section class="ssketch-code-step" markdown="1">

#### 1. 클라이언트가 준비 요청을 보낸다

`HostAuthoritySession::MarkReadyAsync(contentHash: 0, cancellationToken: 기본값)`는 월드 정보와 콘텐츠 해시를 담은 `SimulationReadyRequest`(2503)를 TCP로 보낸다.

```csharp
// InGameEntryPoint.cs · TrySendSimulationReady(services)의 호출부
_ = services.HostSession.MarkReadyAsync(0);

// HostAuthoritySession.cs · MarkReadyAsync(contentHash, cancellationToken)
return _tcp.SendAsync(new SimulationReadyRequest(World, contentHash), cancellationToken)
    .AsTask();
```

<p class="ssketch-code-next" markdown="1">**TCP 수신 →** `Session::ProcessRecv(numOfBytes: 수신 완료 바이트 수)`가 수신 버퍼에서 패킷 경계를 찾는다.</p>

</section>

<section id="packet-dispatch-code" class="ssketch-code-step" markdown="1">

#### 2. 서버가 패킷을 분리하고 핸들러를 호출한다



<section class="ssketch-code-hop" markdown="1">

##### 완성된 패킷 꺼내기

`Session::ProcessRecv(numOfBytes: 수신 완료 바이트 수)`는 `RecvBuffer::OnWrite(numOfBytes: numOfBytes)`로 수신량을 버퍼에 반영한다. 버퍼에 남은 `dataSize`가 헤더의 패킷 길이에 닿으면 완성된 패킷을 넘긴다.

```cpp
// Session.cpp · ProcessRecv()의 버퍼 갱신 및 패킷 분리 발췌
// 연결 종료 처리, 로그, 패킷 크기 범위 검사는 생략한다.
if (_recvBuffer.OnWrite(numOfBytes) == false) {
    Disconnect();
    return;
}

while (true) {
    const uint32 dataSize = _recvBuffer.DataSize();
    if (dataSize < sizeof(TCPPacketHeader))
        break;

    const auto* header = reinterpret_cast<const TCPPacketHeader*>(
        _recvBuffer.ReadPos());
    if (dataSize < header->size)
        break;

    OnRecvPacket(_recvBuffer.ReadPos(), header->size);
    if (_recvBuffer.OnRead(header->size) == false) {
        Disconnect();
        return;
    }
}
```

<p class="ssketch-code-next" markdown="1">**다음 호출 →** `ClientSession::OnRecvPacket(buffer: _recvBuffer.ReadPos(), len: header->size)`가 완성된 패킷을 받는다.</p>

</section>

<section class="ssketch-code-hop" markdown="1">

##### 완성된 패킷을 디스패처에 넘기기

`ClientSession::OnRecvPacket(buffer: _recvBuffer.ReadPos(), len: header->size)`이 이 연결의 세션, 패킷 바이트, 패킷 길이를 디스패처에 넘긴다.

```cpp
PacketHandler::GetInstance()->Dispatch(
    *this, buffer, len);
```

<p class="ssketch-code-next" markdown="1">**다음 호출 →** `PacketHandler::Dispatch(session: *this, buffer: buffer, size: len)`가 패킷 식별자를 읽고 처리 함수를 찾는다.</p>

</section>

<section class="ssketch-code-hop" markdown="1">

<details class="sql-evidence ssketch-code-prep">
<summary>잠깐! 사전 준비 · 핸들러 등록</summary>
<div class="sql-evidence__content" markdown="1">

서버가 패킷을 받기 전에 **2503을 준비 요청 처리 함수에 연결한다.** `RegisterFixed()`의 두 번째 인자가 실제 처리 함수 포인터다.

```cpp
// PacketHandler.cpp · RegisterHostAuthority()
RegisterFixed<HostAuthorityPacket::C2SSimulationReadyRequestPacket>(
    PacketIdentifier::C2SSimulationReadyRequest,
    HostAuthorityHandler::HandleSimulationReady);
```

`RegisterFixed()`가 크기 검사와 본문 해석을 맡는 공통 람다를 저장한다. 다른 고정 길이 요청도 패킷 타입, 식별자, 처리 함수를 바꿔 같은 템플릿을 사용한다.

```cpp
// PacketHandler.h · RegisterFixed()의 공통 구현
template <typename Packet>
void RegisterFixed(
    PacketIdentifier identifier,
    bool (*custumHandler)(ClientSession&, const Packet&))
{
    _handlers.emplace(identifier,
        [custumHandler](ClientSession& session, PacketBytes packetBytes) {
            if (packetBytes.size() != sizeof(Packet))
                return false;
            Packet packet{};
            std::memcpy(&packet, packetBytes.data(), sizeof(Packet));
            return custumHandler(session, packet);
        });
}
```

</div>
</details>

##### 패킷 ID로 처리 함수 찾기

`PacketHandler::Dispatch(session: *this, buffer: buffer, size: len)`는 `packetId`로 등록된 람다를 찾아 실행한다.

```cpp
// PacketHandler.cpp · Dispatch()
const auto identifier =
    static_cast<PacketIdentifier>(header.packetId);
const auto handlerEntry = _handlers.find(identifier);
if (handlerEntry == _handlers.end())
    return false;
const auto* bytes = reinterpret_cast<const BYTE*>(buffer);
return handlerEntry->second(
    session, PacketBytes{bytes, size});
```

`PacketBytes{bytes, size}`는 기존 수신 버퍼의 읽기 전용 범위다. 람다의 `bool` 결과는 `Dispatch()`를 거쳐 `ClientSession::OnRecvPacket()`으로 돌아간다.

<p class="ssketch-code-next" markdown="1">**다음 호출 →** 2503에 등록된 람다가 바이트를 준비 요청 구조체로 읽고, <code>HostAuthorityHandler::HandleSimulationReady(session: session, packet: packet)</code>를 호출한다.</p>

</section>

</section>

<section class="ssketch-code-step" markdown="1">

#### 3. 준비 상태를 확인하고 어댑터를 연결한다

<section class="ssketch-code-hop" markdown="1">

##### 이 참가자가 준비됐는지 확인

`HostAuthorityHandler::HandleSimulationReady(session: session, packet: packet)`는 세션에서 방과 참가자 ID를 찾고 준비 확인 작업을 Room 큐에 넣는다. 작업 안의 `request`는 **패킷의 월드 정보·콘텐츠 해시와 서버가 확인한 참가자 ID**를 묶어 만든 값이다. `SimulationStarted`와 `RandomSeed` 참조에는 확인 결과가 기록된다.

```cpp
// HostAuthorityHandler.cpp · HandleSimulationReady()가 등록한 Room 작업
bool simulationStarted = false;
uint32 randomSeed = 0;
const HostAuthoritySimulationReadyRequest request{
    .Context = ToDomain(packet.Context),
    .PlayerIdentifier = playerId,
    .ContentHash = packet.ContentHash,
    .SimulationStarted = simulationStarted,
    .RandomSeed = randomSeed
};

if (room->AcceptHostSimulationReady(request) == false ||
    simulationStarted == false)
    return;

// 시뮬레이션 시작 알림(2600) 송신 요청과 방 상태 변경 뒤
room->StartGameLoop(std::make_shared<GameLoopNetworkEvents>(
    room, sessionRef->GetSessionManager()));
```

</section>

<section class="ssketch-code-hop" markdown="1">

##### 만든 어댑터를 게임 진행 서비스에 등록

`std::make_shared`가 만든 어댑터는 `Room::StartGameLoop(events: 생성한 어댑터)`로 들어간다. `Room`이 가진 `m_gameLoopService`에 어댑터를 넘기면, `GameLoopService::SetEventSink(sink: std::move(events))`가 서비스의 `_eventSink` 멤버에 `std::shared_ptr<IGameLoopEventSink>` 타입으로 저장한다. 그다음 서비스가 시작된다.

```cpp
// Room.cpp · Room::StartGameLoop(events)의 마지막 두 호출
m_gameLoopService.SetEventSink(std::move(events));
m_gameLoopService.Start();

// GameLoopService.cpp · GameLoopService::SetEventSink(sink)
std::lock_guard<std::mutex> lock(_mutex);
_eventSink = std::move(sink);
```

<p class="ssketch-code-next" markdown="1">**다음 호출 →** `GameLoopService::Start()`가 게임 상태를 초기화하고 시작 이벤트 발행을 시작한다.</p>

</section>

</section>

<section class="ssketch-code-step ssketch-code-step--publish" markdown="1">

#### 4. 게임 시작 결과를 어댑터에 넘긴다

`GameLoopService::Start()`는 상태를 초기화하고 `GameLoopStarted`를 만든다. `GameLoopService::Publish(event: GameLoopStarted{state})`는 앞 단계에서 `_eventSink`에 등록한 객체를 `IGameLoopEventSink::Publish(event: event)`로 호출한다.

게임 시작은 서비스가 발행하는 이벤트 중 하나다. 라운드나 페이즈 처리에서도 결과에 맞는 이벤트를 같은 `Publish()` 경로로 발행한다.

```cpp
// GameLoopService가 처리 결과에 따라 발행하는 이벤트 예시
Publish(GameLoopStarted{state});
Publish(GamePhaseEnded{state, reason});
Publish(EvaluationRoundFinalized{result});
```

```cpp
// GameLoopService::Start(), 상태 초기화 후 잠금을 해제한 지점
const GameLoopState state = GetState();
NotifyGameLoopStart(state);

void GameLoopService::NotifyGameLoopStart(const GameLoopState& state)
{
    Publish(GameLoopStarted{state});
}

void GameLoopService::Publish(const GameLoopEvent& event)
{
    std::shared_ptr<IGameLoopEventSink> sink;
    {
        std::lock_guard<std::mutex> lock(_mutex);
        sink = _eventSink;
    }
    if (sink)
        sink->Publish(event); // 실제 객체는 GameLoopNetworkEvents
}
```

<p class="ssketch-code-next" markdown="1">**다음 호출 →** `IGameLoopEventSink::Publish(event: event)`가 실제 객체의 `GameLoopNetworkEvents::Publish(event: event)`로 연결된다.</p>

</section>

<section class="ssketch-code-step" markdown="1">

#### 5. 어댑터가 브로드캐스터를 호출해 알림을 보낸다

`GameLoopNetworkEvents::Publish(event: event)`는 `std::visit`에 람다 묶음과 이벤트를 넘긴다. `std::visit`는 `GameLoopEvent`가 담은 타입에 맞는 람다 하나를 실행한다. 이 예시의 `GameLoopStarted` 람다는 `GameLoopBroadcaster::BroadcastGameLoopStart(sessions: _sessions, room: *room, state: e.State)`를 호출한다. 페이즈 종료나 평가 확정 등이 발행되면 각 타입의 람다가 해당 처리 함수를 호출한다.

```cpp
// GameLoopNetworkEvents::Publish(event)의 GameLoopStarted 분기
std::visit(Overloaded{
    [&](const GameLoopStarted& e) {
        GameLoopBroadcaster::BroadcastGameLoopStart(_sessions, *room, e.State);
    },
    // 다른 이벤트 타입의 람다는 생략
}, event);

// GameLoopBroadcaster::BroadcastGameLoopStart(sessions, room, state)
const auto packet = BuildGameLoopStart(state);
BroadcastFixed(sessions, room, PacketIdentifier::S2CGameLoopStartNotification,
    &packet, sizeof(packet));

// GameLoopBroadcaster::BroadcastFixed(sessions, room, identifier, data, size)
// 연결된 참가자 세션마다 송신을 요청한다.
PacketUtils::SendBytes(*target, bytes);
```

Windows가 비동기 송신 I/O를 완료하면 서버의 IOCP 워커가 완료 통지를 처리한다.

<p class="ssketch-code-next" markdown="1">**TCP 수신 →** Unity 메시지 버스가 `GameLoopClientService::OnLoopStarted(message: 수신한 2900 알림)`을 호출한다.</p>

</section>

<section class="ssketch-code-step" markdown="1">

#### 6. Unity가 시작 알림을 받아 상태를 갱신한다

`GameLoopClientService::OnLoopStarted(message: 수신한 2900 알림)`은 알림에서 라운드와 페이즈를 읽어 저장하고 게임 시작 상태 변경을 알린다.

```csharp
// GameLoopClientService.cs · 생성자에서 2900 메시지를 구독
_subscriptions.Add(network.Messages.Subscribe<GameLoopStartNotification>(OnLoopStarted));

// GameLoopClientService::OnLoopStarted(message), 메시지 검증 뒤
_currentRound = message.CurrentRound;
_totalRounds = message.TotalRounds;
_phase = message.Phase;
// 시작·종료 시각과 중복 처리 이력도 갱신한다.
Raise(GameLoopChangeKind.LoopStarted);
```

</section>

</div>

### 어댑터가 이벤트별로 호출하는 함수

게임 시작 뒤에도 게임 진행 서비스는 같은 어댑터로 이벤트를 발행한다. `GameLoopService::Publish(event: 발행할 이벤트)`부터 `GameLoopNetworkEvents::Publish(event: event)`까지는 공통 경로이고, `std::visit`가 실행하는 람다와 그 람다가 호출하는 함수는 이벤트 타입에 따라 달라진다.

| 이벤트 예시 | 호출하는 함수 | 처리 대상 |
| --- | --- | --- |
| 게임 시작 (`GameLoopStarted`) | `GameLoopBroadcaster::BroadcastGameLoopStart(sessions: _sessions, room: *room, state: e.State)` | 방의 연결된 참가자 세션 |
| 페이즈 종료 (`GamePhaseEnded`) | `GameLoopBroadcaster::BroadcastGamePhaseEnd(sessions: _sessions, room: *room, state: e.State, reason: e.Reason)` | 방의 연결된 참가자 세션 |
| 평가 확정 (`EvaluationRoundFinalized`) | `EvaluationBroadcaster::BroadcastEvaluationResult(sessionManager: _sessions, room: *room, result: e.Result)` | 방의 연결된 참가자 세션 |
| 경기 종료 (`MatchCompleted`) | `HostAuthorityRoomLifecycle::HandleMatchCompleted(sourceSession: *host, room: room, endedInfo: e.EndedInfo)` | 현재 호스트 세션을 찾아 경기 종료 처리 호출 |


## HostAuthority의 전체 입력·스냅샷 파이프라인

게스트의 이동 입력은 C++ 릴레이 서버를 거쳐 호스트로 전달된다. 호스트가 시뮬레이션한 결과도 릴레이 서버를 거쳐 방의 모든 클라이언트에 전달된다.

| 순서 | 처리 주체 | 하는 일 |
| --- | --- | --- |
| 1. 입력 전송 (`2000`) | 게스트 | 이동 입력을 묶어 릴레이 서버로 보낸다. |
| 2. 입력 중계 (`2001`) | 릴레이 서버 | 입력을 검증해 현재 호스트에게 전달한다. |
| 3. 시뮬레이션 | 호스트 | `HostAuthorityWorldBridge`가 입력을 권위 시뮬레이션 러너에 전달한다. 러너는 틱마다 시뮬레이션을 실행한다. |
| 4. 스냅샷 전송 (`2002`) | 호스트 | 확정한 시뮬레이션 상태를 스냅샷으로 만들어 릴레이 서버로 보낸다. |
| 5. 스냅샷 중계 (`2003`) | 릴레이 서버 | 스냅샷을 검증한 뒤 방의 모든 클라이언트에 전달한다. |
| 6. 화면 반영 | 각 클라이언트 | 받은 스냅샷을 로컬 상태 또는 원격 객체의 보간 버퍼에 적용한다. |

<details class="sql-evidence">
<summary>클라이언트 입력 → 호스트 처리 → 전체 클라이언트 반영</summary>
<div class="sql-evidence__content" markdown="1">


```csharp
// 아래 코드는 실제 파일의 핵심 호출을 파이프라인 순서로 재배열한 발췌본이다.
// 패킷 역직렬화·진단 로그·예외 처리 등 흐름과 직접 관계없는 세부 구현은 생략했다.

// =====================================================================
// 1. 게스트 클라이언트: 입력을 모아 relay 서버로 보낸다.
// =====================================================================

// Client/.../PlayerInputStream.cs : SendBatch()
private void SendBatch()
{
    if (_history.Count == 0) return;

    // 아직 확정되지 않은 입력 중 최대 8개를 하나의 UDP 요청으로 묶는다.
    PlayerInputBatchRequest request = new PlayerInputBatchRequest(
        _session.World,
        _session.SelfEntityIdentifier,
        _batch.ToArray());

    // C2S 2000: 클라이언트는 호스트 객체가 아니라 relay 서버로 보낸다.
    _udp.SendAsync(request);
}

// Guest Client
//     PlayerInputStream.SendBatch()
//       └─ PlayerInputBatchRequest (2000, C2S UDP)
//          ↓
// =====================================================================
// 2. C++ relay 서버: 입력을 검증하고 현재 호스트에게만 전달한다.
// =====================================================================

// Server/.../UdpService.cpp : ProcessReceive()
case PacketIdentifier::C2SPlayerInputBatchRequest:
    HandlePlayerInputBatch(event.Source, bytes, numOfBytes);
    break;

// UdpService::HandlePlayerInputBatch()
void UdpService::HandlePlayerInputBatch(...)
{
    // 실제 구현은 패킷 크기·command 형식·UDP endpoint와 TCP session의 결합,
    // actor 소유권·room/world context·sequence를 순서대로 검증한다.
    if (bytes == nullptr || size < sizeof(C2SPlayerInputBatchPrefix)) return;
    if (TryGetOrBindSession(source, actorEntityIdentifier, binding, roomId) == false)
        return;
    if (room == nullptr || room->ValidateHostAuthorityInput(validationRequest) == false)
        return;
    if (TryAcceptSequence(source, binding.TcpSessionIdentifier,
            prefix.Header.sequence, true) == false)
        return;

    std::vector<BYTE> notification(bytes, bytes + size);

    // 같은 payload의 packet id를 2001로 바꾸고 현재 호스트 큐에 넣는다.
    SetUdpHeader(header,
        PacketIdentifier::S2CPlayerInputBatchNotification,
        notification.size(), sequence);
    SendOrQueueForHost(binding.RoomIdentifier, std::move(notification));
}

// Relay Server
//     2000 검증
//       └─ 현재 호스트에게 PlayerInputBatchNotification (2001)
//          ↓
// =====================================================================
// 3. 호스트 클라이언트: 네트워크 이벤트를 권위 입력 객체로 연결한다.
// =====================================================================

// Client/.../HostAuthorityWorldBridge.cs : 생성/초기화 시점
// 2000을 직접 받지 않고, relay가 actorEntityId를 확인한 2001만 구독한다.
_inputSubscription =
    _udp.Messages.Subscribe<PlayerInputBatchNotification>(OnInputBatch);

// 다음 시뮬레이션 tick 직전에 전용 입력 큐를 비우면
// 위 구독자 OnInputBatch가 호출된다.
private void PumpGuestInputsBeforeTick()
{
    _udp.PumpPlayerInputBatches(MaximumGuestInputBatchesPerTick);
}

// 네트워크 DTO를 호스트용 입력 명령으로 바꾸고 권위 runner에 전달한다.
private void OnInputBatch(PlayerInputBatchNotification batch)
{
    if (!_running || !IsLocalAuthorityHost || !_session.Accepts(batch.World)) return;
    if (!_actors.ContainsKey(batch.ActorEntityIdentifier)) return;

    foreach (PlayerInputCommand guestCommand in batch.Commands)
    {
        _runner.SubmitInput(
            batch.ActorEntityIdentifier,
            ToHostInput(guestCommand));
    }
}

// HostAuthorityWorldBridge
//     OnInputBatch()
//       └─ HostWorldRunner.SubmitInput()
//          ↓
// =====================================================================
// 4. 호스트 권위 시뮬레이션: 입력 버퍼를 소비하고 결과를 캡처한다.
// =====================================================================

// Client/.../HostWorldRunner.cs
public HostInputInsertResult SubmitInput(
    uint entityIdentifier,
    in HostInputCommand command)
{
    // Runner는 입력을 직접 판정하지 않고 Simulation에 위임한다.
    return Simulation.SubmitInput(entityIdentifier, command);
}

// Client/.../HostWorldSimulation.cs : SubmitInput()
public HostInputInsertResult SubmitInput(
    uint entityIdentifier,
    in HostInputCommand command)
{
    if (!_actors.TryGetValue(entityIdentifier, out ActorSlot slot))
        return HostInputInsertResult.RejectedInvalid;

    // tick별 중복·오래된 입력을 검사하고 권위 입력 버퍼에 저장한다.
    return slot.Inputs.Insert(command);
}

// HostWorldRunner.FixedUpdate() → HostWorldSimulation.Step()
Simulation.Step(deltaTime =>
{
    Physics.SyncTransforms();
    Physics.Simulate(deltaTime);
});

// HostWorldSimulation.Step()
foreach (ActorSlot slot in _actors.Values)
{
    // 해당 tick의 입력을 꺼내거나 held/neutral fallback을 결정한다.
    HostResolvedInput input = slot.Inputs.ResolveTick(tick);
    slot.Actor.Simulate(input, FixedDeltaTime);
}

// 물리 처리 후 모든 actor의 확정 상태를 snapshot으로 만든다.
LastSnapshot = new HostWorldSnapshotFrame(tick, _snapshotScratch.ToArray());
TickCompleted?.Invoke(LastSnapshot);

// HostWorldSimulation
//     입력 버퍼 Insert → ResolveTick → Actor.Simulate → Snapshot
//       └─ TickCompleted
//          ↓
// =====================================================================
// 5. 호스트 클라이언트: 확정 snapshot을 relay 서버로 보낸다.
// =====================================================================

// Client/.../HostWorldRunner.cs
private void OnTickCompleted(HostWorldSnapshotFrame snapshot)
{
    LastCompletedTickEndMicroseconds = MonotonicMicroseconds();
    SnapshotCaptured?.Invoke(snapshot);
}

// Client/.../HostAuthorityWorldBridge.cs : OnSnapshotCaptured()
private void OnSnapshotCaptured(HostWorldSnapshotFrame frame)
{
    if (!_running || !IsLocalAuthorityHost) return;

    // actor 상태와 동적 body 상태를 wire DTO로 변환한다.
    HostWorldSnapshotRequest request = new HostWorldSnapshotRequest(
        _session.World,
        NextSnapshotIdentifier(),
        frame.HostTick,
        ...);

    // H2S 2002: 호스트만 relay 서버에 보낸다.
    _ = ObserveSnapshotSendAsync(request);
}

private async Task ObserveSnapshotSendAsync(HostWorldSnapshotRequest request)
{
    await _udp.SendAsync(request);
}

// Host Client
//     SnapshotCaptured → HostWorldSnapshotRequest (2002, H2S UDP)
//       ↓
// =====================================================================
// 6. C++ relay 서버: 호스트 snapshot을 검증하고 전체에 broadcast한다.
// =====================================================================

// Server/.../UdpService.cpp : ProcessReceive()
case PacketIdentifier::C2SHostWorldSnapshotRequest:
    HandleHostWorldSnapshot(event.Source, bytes, numOfBytes);
    break;

// UdpService::HandleHostWorldSnapshot()
void UdpService::HandleHostWorldSnapshot(...)
{
    // 실제 구현은 snapshot schema, room 존재 여부, 현재 host의 entity/session,
    // sequence, character/body record를 차례로 검증한다.
    if (room == nullptr ||
        TryGetOrBindSession(source, hostEntityId, binding, roomId) == false)
        return;
    if (binding.PlayerIdentifier != hostPlayerId ||
        TryAcceptSequence(source, binding.TcpSessionIdentifier,
            prefix.Header.sequence, true) == false)
        return;

    // Room/HostAuthorityService가 현재 epoch의 snapshot인지 확인한다.
    room->AcceptHostSnapshot(request);

    // packet id를 2003으로 바꾸고 방의 모든 UDP endpoint로 보낸다.
    SetUdpHeader(header,
        PacketIdentifier::S2CWorldSnapshotNotification,
        notification.size(), sequence);
    for (const sockaddr_in& endpoint : GetRoomEndpoints(roomId))
        SendTo(endpoint, notification);
}

// Relay Server
//     2002 검증·수락
//       └─ WorldSnapshotNotification (2003, S2C UDP Broad)
//          ↓
// =====================================================================
// 7. 모든 클라이언트: snapshot을 화면 상태로 반영한다.
// =====================================================================

// Client/.../WorldSnapshotService.cs : 생성자
_subscriptions.Add(
    _udp.Messages.Subscribe<WorldSnapshotNotification>(OnSnapshot));

private void OnSnapshot(WorldSnapshotNotification notification)
{
    if (!_session.Accepts(notification.World)) return;

    // 확정 snapshot의 각 record를 local 확정 상태 또는 remote buffer에 넣는다.
    for (int i = 0; i < notification.Characters.Count; i++)
        ApplyCharacter(notification.Characters[i], notification.HostTick, _clock());

    for (int i = 0; i < notification.Bodies.Count; i++)
        ApplyBody(notification.Bodies[i], notification.HostTick);
}

// Guest/Host Clients
//     OnSnapshot()
//       └─ ApplyLocal() / HostSnapshotBuffer.TryPush()
//          └─ 보간·재조정·화면 렌더링
```

</div>
</details>


## Unity의 이벤트 버스 — 발행·구독 패턴

Unity의 메시지 버스는 수신 메시지를 <span class="notice-yellow">해당 타입을 구독한 모든 처리 함수</span>에 전달한다.

| 순서 | 주체 | 하는 일 |
| --- | --- | --- |
| 1. 수신 | 네트워크 수신 경로 | 서버에서 받은 메시지를 메시지 버스에 발행한다. |
| 2. 전달 | 메시지 버스 | 메시지 타입을 기준으로 구독한 처리 함수를 호출한다. |
| 3. 상태 갱신 | 방 서비스 | 참가자·준비·방장 변경 알림으로 방 상태 모델을 교체한다. 이후 상태 변경·게임 시작·퇴장 이벤트를 발행한다. |
| 4. 화면 갱신 | UI와 관련 서비스 | 방 서비스의 이벤트를 받아 화면과 동작을 갱신한다. |

## 구독의 수명을 서비스에 맞춘다

메시지 버스는 구독을 해제할 수 있는 객체를 반환한다. 방 서비스는 이 객체들을 `CompositeSubscription`에 모으고, 서비스가 정리될 때 구독을 한꺼번에 해제한다. 방을 나갈 때는 보관 중인 방 상태를 비우고 퇴장 이벤트를 발행한다.

서버는 도메인 결과를 어댑터를 통해 네트워크에 연결한다. 클라이언트는 네트워크 알림을 방 상태로 바꾼 뒤 UI에 이벤트로 전달한다. 양쪽 모두 계산·전송·화면 갱신의 책임을 나눠 구성했다.
