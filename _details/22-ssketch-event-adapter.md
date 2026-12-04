---
layout: ssketch-article
ssketch_styles: true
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

게임 진행 서비스는 라운드와 페이즈를 계산하고, 그 결과를 도메인 이벤트로 만든다. <span class="notice-pink">서비스는 인터페이스 타입으로 어댑터 객체를 가진다.</span> 서비스는 `BroadcastGameLoopStart` 같은 구체적인 네트워크 기능을 알지 못하고, `Publish(GameLoopEvent)`만 호출한다. 이후 어댑터의 <span class="notice-pink">std::visit가 이벤트 타입에 맞는 람다를 호출</span>하고 <span class="notice-pink">브로드캐스터에 연결(호출)</span>한다.

<br><br>
즉, 어댑터 자체가 이벤트 수신자(sink)다. 게임 진행 서비스는 수신 인터페이스 타입으로 어댑터를 보유하고, 이벤트를 발행할 때 그 어댑터를 호출한다. <span class="notice-pink">인터페이스와 구현체</span>를 통해 <span class="notice-pink">게임 로직과 네트워크 전송의 경계</span>를 나눈 Port·Adapter 구조다.



| 구성 | 역할 |
| --- | --- |
| 게임 진행 서비스 | 게임 규칙과 상태를 계산하고 결과 이벤트 생성 |
| 이벤트 수신 인터페이스 | 게임 진행 서비스가 외부에 결과를 전달하는 접점(Port) |
| 네트워크 어댑터 | 수신 인터페이스를 구현하고 이벤트 종류를 전송 동작(람다)에 연결(Adapter) |
| 브로드캐스터 | 결과를 패킷으로 구성하고 대상 세션을 선택해 송신 요청 |
| 참가자 세션 | 연결된 클라이언트로 패킷 전송 |

## 객체 위치와 기능 구조를 먼저 본다

```mermaid
classDiagram
    class HostAuthorityHandler {
        +HandleSimulationReady()
    }

    class Room {
        +StartGameLoop(events)
        -GameLoopService m_gameLoopService
    }

    class GameLoopService {
        +SetEventSink(sink)
        +Publish(event)
        -IGameLoopEventSink _eventSink
    }

    class IGameLoopEventSink {
        <<interface>>
        +Publish(GameLoopEvent event)
    }

    class GameLoopNetworkEvents {
        <<adapter>>
        -weak_ptr Room _room
        -SessionManager& _sessions
        +GameLoopNetworkEvents(room, sessions)
        +Publish(GameLoopEvent event)
    }

    class GameLoopEvent {
        <<std variant>>
        GameLoopStarted
        GameRoundStarted
        GamePhaseEnded
        EvaluationRoundFinalized
        MatchCompleted
        MatchRankingPublished
        ArtworkOwnershipPublished
    }

    class GameLoopBroadcaster {
        +BuildGameLoopStart(state)
        +BroadcastGameLoopStart(...)
        +BroadcastGamePhaseEnd(...)
        +BroadcastGamePhaseTransition(...)
    }

    class EvaluationBroadcaster {
        +BuildResult(result)
        +BroadcastEvaluationResult(...)
        +BuildMatchRanking(result)
    }

    class HostAuthorityRoomLifecycle {
        +HandleMatchCompleted(host, room, endedInfo)
    }

    class HostAuthorityBroadcaster {
        +BroadcastArtworkOwnership(...)
    }

    class SessionManager {
        +FindByPlayerId(playerId)
    }

    class ClientSession {
        +IsConnected()
        +SendBytes(packet)
    }

    HostAuthorityHandler ..> GameLoopNetworkEvents : creates
    HostAuthorityHandler ..> Room : passes adapter
    Room *-- GameLoopService : owns
    GameLoopService o--> IGameLoopEventSink : stores
    GameLoopNetworkEvents ..|> IGameLoopEventSink : implements
    GameLoopService ..> GameLoopEvent : publishes
    GameLoopNetworkEvents ..> Room : weak reference
    GameLoopNetworkEvents ..> SessionManager : queries
    GameLoopNetworkEvents ..> GameLoopEvent : visits
    GameLoopNetworkEvents ..> GameLoopBroadcaster : routes
    GameLoopNetworkEvents ..> EvaluationBroadcaster : routes
    GameLoopNetworkEvents ..> HostAuthorityRoomLifecycle : routes
    GameLoopNetworkEvents ..> HostAuthorityBroadcaster : routes
    GameLoopBroadcaster ..> SessionManager : gets targets
    EvaluationBroadcaster ..> SessionManager : gets targets
    HostAuthorityRoomLifecycle ..> SessionManager : gets host
    HostAuthorityBroadcaster ..> SessionManager : gets targets
    SessionManager ..> ClientSession : FindByPlayerId

    classDef creator fill:#e6f4ff,stroke:#175cd3,color:#172033,stroke-width:2px
    classDef port fill:#f0eaff,stroke:#6d4cc1,color:#172033,stroke-width:1.5px
    classDef adapter fill:#ffe5ef,stroke:#c24c78,color:#172033,stroke-width:2px
    classDef domain fill:#fff4cc,stroke:#934f00,color:#172033,stroke-width:1.5px
    classDef transport fill:#e6f4ff,stroke:#175cd3,color:#172033,stroke-width:1.5px
    class HostAuthorityHandler,Room,GameLoopService creator
    class IGameLoopEventSink port
    class GameLoopNetworkEvents adapter
    class GameLoopEvent,GameLoopBroadcaster,EvaluationBroadcaster,HostAuthorityRoomLifecycle,HostAuthorityBroadcaster domain
    class SessionManager,ClientSession transport
```

상단은 실행 순서가 아니라 클래스/인터페이스 관계도다. 분홍색 `GameLoopNetworkEvents`가 어댑터 구현체이고, 보라색 `IGameLoopEventSink`가 서비스가 바라보는 Port다. `HostAuthorityHandler::HandleSimulationReady()`가 어댑터를 생성하고 `Room`에 전달하면, `GameLoopService`가 인터페이스 타입으로 보관한다. 그 다음 `GameLoopService`가 만든 이벤트가 어댑터를 거쳐 브로드캐스터와 클라이언트 세션으로 이동한다.

## 이벤트 전달 파이프라인

```mermaid
flowchart TB
    Wire["HostAuthorityHandler::HandleSimulationReady()<br/>make_shared(GameLoopNetworkEvents)"] -->|① 어댑터 생성·전달| Start["Room::StartGameLoop(events)"]
    Start -->|② m_gameLoopService.SetEventSink| Slot["GameLoopService::_eventSink<br/>IGameLoopEventSink"]

    subgraph DOMAIN[도메인 기능 · 이벤트만 발행]
        Game["GameLoopService<br/>라운드·페이즈·상태 계산"] -->|③ Publish event| Event["GameLoopEvent<br/>std::variant"]
    end

    subgraph ADAPTER[어댑터 · 이벤트와 핸들러 연결]
        Port["IGameLoopEventSink<br/>Publish(GameLoopEvent)"]
        Adapter["GameLoopNetworkEvents::Publish"]
        Visit["std::visit<br/>활성 이벤트 타입에 맞는 람다 선택"]
        Port -. 구현 .-> Adapter
        Adapter -->|⑤ 이벤트 타입으로 분기| Visit
    end

    subgraph HANDLERS[이벤트별 핸들러 · 구체 기능]
        H1["GameLoopStarted<br/>→ GameLoopBroadcaster::BroadcastGameLoopStart"]
        H2["GamePhaseEnded<br/>→ GameLoopBroadcaster::BroadcastGamePhaseEnd"]
        H3["EvaluationRoundFinalized<br/>→ EvaluationBroadcaster::BroadcastEvaluationResult"]
        H4["MatchCompleted<br/>→ HostAuthorityRoomLifecycle::HandleMatchCompleted"]
    end

    subgraph TRANSPORT[전송 기능 · 패킷과 세션]
        Packet["패킷 구성·대상 세션 선택<br/>PacketUtils::SendBytes"]
        Session["참가자 세션<br/>송신 요청"]
    end

    Slot -. 보관된 실제 구현체 .-> Port
    Event -->|④ sink Publish event| Port
    Visit -->|⑥ GameLoopStarted| H1
    Visit -->|⑥ GamePhaseEnded| H2
    Visit -->|⑥ EvaluationRoundFinalized| H3
    Visit -->|⑥ MatchCompleted| H4
    H1 -->|⑦ 전송 호출| Packet
    H2 -->|⑦ 전송 호출| Packet
    H3 -->|⑦ 전송 호출| Packet
    H4 -->|⑦ 생명주기 처리| Session
    Packet -->|⑧ 비동기 송신 요청| Session

    classDef domain fill:#e6f4ff,stroke:#175cd3,color:#172033,stroke-width:1.5px
    classDef port fill:#f0eaff,stroke:#6d4cc1,color:#172033,stroke-width:1.5px
    classDef adapter fill:#ffe5ef,stroke:#c24c78,color:#172033,stroke-width:2px
    classDef handler fill:#fff4cc,stroke:#934f00,color:#172033,stroke-width:1.5px
    classDef transport fill:#e6f4ff,stroke:#175cd3,color:#172033,stroke-width:1.5px
    class Wire,Start,Slot,Game,Event domain
    class Port port
    class Adapter,Visit adapter
    class H1,H2,H3,H4 handler
    class Packet,Session transport
    linkStyle 0,1 stroke:#175cd3,stroke-width:2px
    linkStyle 2 stroke:#175cd3,stroke-width:2px
    linkStyle 3 stroke:#6d4cc1,stroke-width:2px
    linkStyle 4 stroke:#c24c78,stroke-width:2px
    linkStyle 5 stroke:#175cd3,stroke-width:2px
    linkStyle 6 stroke:#c24c78,stroke-width:2px
    linkStyle 7,8,9,10 stroke:#934f00,stroke-width:2px
    linkStyle 11,12,13,14 stroke:#934f00,stroke-width:2px
    linkStyle 15 stroke:#175cd3,stroke-width:2px
```

### 어댑터로 연결되는 실제 코드 지점

다이어그램의 ①~⑥은 추상적인 파이프라인 단계가 아니라 실제 호출 관계다. 시작 요청에서 `GameLoopNetworkEvents`를 만들고, `Room::StartGameLoop`가 이를 `GameLoopService`의 `IGameLoopEventSink` 슬롯에 주입한다. 게임이 진행되면 서비스는 슬롯에 보관된 객체의 `Publish`만 호출한다.

<details class="sql-evidence">
<summary>생성 → 주입 → 인터페이스 호출</summary>
<div class="sql-evidence__content" markdown="1">

```cpp
// Server/Server/Handler/HostAuthority/HostAuthorityHandler.cpp
// HostAuthorityHandler::HandleSimulationReady()
// ready barrier를 통과한 뒤 이 함수가 GameLoopNetworkEvents를 생성한다.
if (room->AcceptHostSimulationReady(request) == false ||
    simulationStarted == false)
    return;

room->StartGameLoop(std::make_shared<GameLoopNetworkEvents>(
    room, sessionRef->GetSessionManager()));

// Server/Server/Model/Room/Room.cpp
void Room::StartGameLoop(std::shared_ptr<IGameLoopEventSink> events)
{
    m_gameLoopService.SetEventSink(std::move(events));
    m_gameLoopService.Start();
}

// Server/Server/Model/Room/Services/GameLoop/GameLoopService.cpp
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

</div>
</details>

주목할 연결점은 `sink->Publish(event)`다. `GameLoopService`의 변수 타입은 `IGameLoopEventSink`이므로 네트워크 어댑터의 이름이나 브로드캐스터의 함수명을 직접 참조하지 않는다. 실행 시점에는 앞에서 주입한 `GameLoopNetworkEvents`의 `Publish`가 호출된다.

### `IGameLoopEventSink`의 구현체와 어댑터 생성 대상

여기서 `GameLoopNetworkEvents`를 실제로 생성하는 함수는 `HostAuthorityHandler::HandleSimulationReady()`다. 모든 참가자의 ready barrier가 통과되어 `AcceptHostSimulationReady(request)`가 성공하고 `simulationStarted`가 true가 된 뒤, `room->PushJob(...)` 내부에서 `std::make_shared<GameLoopNetworkEvents>(...)`가 실행된다. 생성된 어댑터를 받는 대상은 `Room`이고, `Room`은 다시 자신의 `GameLoopService`에 인터페이스 타입으로 주입한다.

`IGameLoopEventSink`의 구현체는 `GameLoopNetworkEvents`다. 인터페이스의 유일한 계약은 `Publish(const GameLoopEvent&)`이고, `GameLoopNetworkEvents`는 이 함수를 오버라이드해 도메인 이벤트를 네트워크 전송 기능으로 연결한다. 즉, `IGameLoopEventSink`가 이벤트를 생성하는 것이 아니라 `GameLoopService`가 만든 `GameLoopEvent`를 전달받는 입구다.

`GameLoopNetworkEvents::Publish()`가 하는 일은 세 단계다. 먼저 `_room.lock()`으로 방을 확인하고, 다음으로 `std::visit`로 `GameLoopEvent`의 실제 타입을 판별한다. 마지막으로 이벤트에 맞는 `GameLoopBroadcaster`, `EvaluationBroadcaster`, `HostAuthorityRoomLifecycle`을 호출한다. 패킷 자체는 각 브로드캐스터의 `Build...()` 함수가 만들고, 어댑터는 이벤트와 처리 함수를 연결한다.

<details class="sql-evidence">
<summary>Port 인터페이스와 유일한 구현체</summary>
<div class="sql-evidence__content" markdown="1">

```cpp
// GameLoopEvents.h
using GameLoopEvent = std::variant<
    GameLoopStarted,
    GameRoundStarted,
    GameRoundEnded,
    GamePhaseStarted,
    GamePhaseEnded,
    GameLoopEnded,
    GamePhaseTransitionStarted,
    GamePhaseTransitionReady,
    EvaluationRoundFinalized,
    MatchCompleted,
    MatchRankingPublished,
    ArtworkOwnershipPublished,
    NightItemsGranted>;

// GameLoopService가 외부로 이벤트를 내보내는 Port
class IGameLoopEventSink
{
public:
    virtual ~IGameLoopEventSink() = default;

    // GameLoopService가 계산한 이벤트를 전달받는 계약이다.
    virtual void Publish(const GameLoopEvent& event) = 0;
};

// 실제 구현체: 도메인 이벤트를 네트워크 처리 함수로 변환한다.
class GameLoopNetworkEvents final : public IGameLoopEventSink
{
public:
    GameLoopNetworkEvents(
        std::weak_ptr<Room> room,
        SessionManager& sessions);

    // 인터페이스의 유일한 구현 함수
    void Publish(const GameLoopEvent& event) override;

private:
    // 방을 강하게 소유하지 않아 Room 수명과 순환 참조를 만들지 않는다.
    std::weak_ptr<Room> _room;

    // 이벤트별 전송 대상 ClientSession을 찾는 서버 전체 조회소다.
    SessionManager& _sessions;
};
```

</div>
</details>

어댑터가 생성될 때 기억하는 대상도 두 가지다. `_room`은 이벤트가 발생한 방을 찾기 위한 `weak_ptr<Room>`이고, `_sessions`는 실제 클라이언트 세션을 찾기 위한 서버 전체 `SessionManager` 참조다. 따라서 어댑터가 이벤트를 받으면 `Room`에서 대상 플레이어 목록을 얻고, `SessionManager`에서 각 플레이어의 연결 세션을 찾아 브로드캐스터에 전달한다.

<details class="sql-evidence">
<summary>어댑터 생성자 → 주입 대상 → 실제 전송 대상</summary>
<div class="sql-evidence__content" markdown="1">

```cpp
// 1) 생성 주체: HostAuthorityHandler::HandleSimulationReady()
//    ready barrier 통과 후 Room job에서 아래 생성이 실행된다.
//    생성되는 것은 GameLoopNetworkEvents 객체다.
std::shared_ptr<GameLoopNetworkEvents> adapter =
    std::make_shared<GameLoopNetworkEvents>(
        room,                              // 이벤트가 속한 Room
        sessionRef->GetSessionManager());  // 클라이언트 세션 조회소

// 2) 전달 대상: Room
//    Room은 어댑터를 GameLoopService의 Port에 주입한다.
room->StartGameLoop(std::move(adapter));

// Room.cpp
void Room::StartGameLoop(std::shared_ptr<IGameLoopEventSink> events)
{
    // 실제 구현 객체는 GameLoopNetworkEvents지만,
    // 서비스가 보관하는 타입은 인터페이스다.
    m_gameLoopService.SetEventSink(std::move(events));
    m_gameLoopService.Start();
}

// 3) 이벤트가 발생하면 GameLoopService가 Port를 호출한다.
void GameLoopService::Publish(const GameLoopEvent& event)
{
    std::shared_ptr<IGameLoopEventSink> sink = _eventSink;
    if (sink)
        sink->Publish(event);
    // 실행 시점의 실제 대상: GameLoopNetworkEvents::Publish()
}

// 4) 어댑터는 이벤트를 패킷 생성·전송 함수에 연결한다.
void GameLoopNetworkEvents::Publish(const GameLoopEvent& event)
{
    const auto room = _room.lock();
    if (!room) return;

    std::visit(Overloaded{
        [&](const GameLoopStarted& e) {
            // 대상: room.GetPlayerIds()의 연결된 모든 플레이어 세션
            GameLoopBroadcaster::BroadcastGameLoopStart(
                _sessions, *room, e.State);
        },
        [&](const EvaluationRoundFinalized& e) {
            // 대상: 같은 방의 모든 플레이어 세션
            EvaluationBroadcaster::BroadcastEvaluationResult(
                _sessions, *room, e.Result);
        },
        [&](const MatchCompleted& e) {
            // 대상: 방 전체가 아니라 현재 host 세션 하나
            const auto host = _sessions.FindByPlayerId(
                room->GetHostPlayerId());
            if (host && host->IsConnected())
                HostAuthorityRoomLifecycle::HandleMatchCompleted(
                    *host, room, e.EndedInfo);
        }
    }, event);
}

// 5) Broadcaster가 실제 세션을 찾아 패킷을 보낸다.
void GameLoopBroadcaster::BroadcastFixed(
    SessionManager& sessions,
    const Room& room,
    PacketIdentifier identifier,
    const void* data,
    std::size_t size)
{
    for (const PlayerId playerId : room.GetPlayerIds())
    {
        const auto target = sessions.FindByPlayerId(playerId);
        if (target == nullptr || !target->IsConnected()) continue;

        PacketUtils::SendBytes(*target, bytes);
    }
}
```

</div>
</details>

정리하면 `HostAuthorityHandler → Room → GameLoopService`는 **어댑터를 생성하고 보관하는 흐름**이고, `GameLoopNetworkEvents::Publish → Broadcaster → ClientSession`은 **생성된 어댑터가 이벤트를 실제 수신자에게 전달하는 흐름**이다. 어댑터는 직접 클라이언트를 만들지 않으며, 이미 연결된 `ClientSession`을 찾아 전송 함수에 넘긴다.

<details class="sql-evidence">
<summary>어댑터 내부의 이벤트 → 핸들러 연결</summary>
<div class="sql-evidence__content" markdown="1">

```cpp
// Server/Server/Application/GameLoop/GameLoopNetworkEvents.cpp
void GameLoopNetworkEvents::Publish(const GameLoopEvent& event)
{
    const auto room = _room.lock();
    if (!room)
        return;

    std::visit(Overloaded{
        [&](const GameLoopStarted& e) {
            GameLoopBroadcaster::BroadcastGameLoopStart(
                _sessions, *room, e.State);
        },
        [&](const GamePhaseEnded& e) {
            GameLoopBroadcaster::BroadcastGamePhaseEnd(
                _sessions, *room, e.State, e.Reason);
        },
        [&](const EvaluationRoundFinalized& e) {
            EvaluationBroadcaster::BroadcastEvaluationResult(
                _sessions, *room, e.Result);
        },
        [&](const MatchCompleted& e) {
            const auto host = _sessions.FindByPlayerId(room->GetHostPlayerId());
            if (host && host->IsConnected())
                HostAuthorityRoomLifecycle::HandleMatchCompleted(
                    *host, room, e.EndedInfo);
        }
    }, event);
}
```

</div>
</details>

여기서 어댑터가 파이프라인의 기능을 직접 구현하는 것은 아니다. 어댑터는 **이벤트 타입을 확인해 알맞은 핸들러를 호출하는 연결부**이고, 실제 패킷 구성·대상 세션 선택·송신은 각 브로드캐스터가 맡는다. 따라서 `GameLoopService`는 게임 규칙만, `GameLoopNetworkEvents`는 이벤트 매핑만, `GameLoopBroadcaster`는 전송만 나눠 관리할 수 있다.

## HostAuthority의 전체 입력·스냅샷 파이프라인

앞의 `GameLoopNetworkEvents`는 **서버의 게임 진행 이벤트를 클라이언트로 보내는 단방향 흐름**이다. 반면 HostAuthority 이동은 클라이언트 입력이 호스트 권위 객체에 도착하고, 호스트가 시뮬레이션한 결과를 다시 모든 클라이언트로 보내는 별도의 왕복 흐름이다.

핵심은 게스트 클라이언트가 호스트 객체를 직접 호출하지 않는다는 점이다. 게스트의 `2000` 입력을 C++ relay 서버가 검증한 뒤 현재 호스트에게 `2001`로 전달하고, 호스트의 `HostAuthorityWorldBridge`가 그 네트워크 메시지를 `_runner`에 연결한다. 호스트가 만든 `2002` 스냅샷은 relay 서버가 `2003`으로 모든 클라이언트에 전달한다.

<details class="sql-evidence">
<summary>클라이언트 입력 → 호스트 처리 → 전체 클라이언트 반영</summary>
<div class="sql-evidence__content" markdown="1">

<p>
<span class="notice-sky">클라이언트 입력·반영</span>
→ <span class="notice-pink">HostAuthority 어댑터</span>
→ <span class="notice-yellow">호스트 권위 시뮬레이션</span>
→ <span class="notice-lavender">C++ relay 검증·중계</span>
</p>

`csharp` 문법 색상을 적용한 흐름 발췌본이다. 서버 C++ 구간도 호출 순서를 따라 읽을 수 있도록 같은 코드 블록 안에 배치했다.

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

이 코드에서 **이벤트의 연결점**은 함수 호출 자체다. `OnInputBatch`는 네트워크 DTO를 `_runner.SubmitInput`으로 연결하는 어댑터이고, `OnSnapshotCaptured`는 시뮬레이션 결과를 `HostWorldSnapshotRequest`로 연결하는 반대 방향의 어댑터다. 따라서 입력을 보낸 게스트가 호스트 객체를 직접 호출하는 것이 아니라, `2000 → relay 검증 → 2001 → HostAuthorityWorldBridge` 순서로 권위 경계에 들어온다.



## 이벤트 객체와 처리 함수를 연결한다

서버는 여러 종류의 <span class ="notice-pink">이벤트 객체</span>를 <span class ="notice-pink">std::variant</span> 하나로 전달한다. 어댑터는 각 이벤트 타입을 매개변수로 받는 람다 함수를 준비한다. `std::visit`는 전달된 이벤트의 실제 타입에 맞는 람다 함수를 호출한다.

즉, 게임 진행 서비스가 결과 이벤트를 발행하면 어댑터는 그 이벤트에 대응하는 처리 함수를 실행한다. 처리 함수는 이벤트에 담긴 값을 적절한 브로드캐스터에 넘긴다. 이벤트 타입과 처리 함수의 연결은 컴파일할 때 정해진다.(이벤트 타입에 맞는 처리 함수가 오버로딩 규칙에 따라 결정된다)

이 방식으로 이벤트 종류에 따른 처리 분기를 어댑터에 모았다. 게임 진행 서비스는 게임 상태와 결과를 계산하고 게임 규칙을 판단하는 역할을 맡고, <span class ="notice-yellow">브로드캐스터</span>는 이미 <span class ="notice-yellow">결정된 결과의 전송</span>을 맡는다. 

## 이벤트 전달과 비동기 송신의 실행 순서

게임 진행 서비스는 Room 작업 큐에서 상태를 변경하고 이벤트를 만든다. 서비스는 자신의 상태 lock을 놓은 뒤 등록된 어댑터를 호출한다. 어댑터와 브로드캐스터 호출도 같은 작업의 실행 흐름에서 이어진다.

브로드캐스터는 방 참가자 목록에서 연결된 세션을 찾아 송신을 요청한다. 이후 Windows가 비동기 I/O를 완료하면 IOCP worker가 완료 통지를 받아 처리한다. 도메인 이벤트의 전달과 소켓 I/O 완료는 이 순서로 연결된다.

## Unity의 이벤트 버스 — 발행·구독 패턴

Unity의 네트워크 메시지 버스는 메시지 타입별로 구독한 처리 함수들을 보관한다. <span class ="notice-yellow">네트워크 수신 경로가 메시지를 발행</span>하면, 버스는 해당 타입의 구독 목록을 찾아 각 <span class ="notice-yellow">처리 함수를 호출</span>한다. 발행자는 메시지를 사용할 UI나 서비스를 직접 참조하지 않는다.

서버 어댑터의 `std::visit`는 한 이벤트에 맞는 처리 분기를 선택한다. Unity의 메시지 버스는 한 메시지를 구독한 여러 처리 함수에 전달한다.서버와 클라이언트는 각각의 역할에 맞게 이벤트를 연결했다.

```mermaid
flowchart TB
    Network[네트워크 메시지 수신] --> Dispatcher[메시지 버스 · 타입별 구독자 호출]
    Dispatcher --> Room[방 서비스 · 방 상태 갱신]
    Room --> Snapshot[새 방 상태 모델로 교체]
    Snapshot --> Event[상태 변경 · 게임 시작 · 퇴장 이벤트]
    Event --> UI[UI와 관련 서비스]
```

방 서비스는 참가자·준비·방장 변경 알림을 구독한다. 서비스는 받은 내용으로 새 방 상태 모델을 만들고 기존 모델을 교체한 뒤 변경 이벤트를 발행한다. UI와 관련 서비스는 방 서비스의 이벤트를 구독해 화면과 동작을 갱신한다.

방 서비스가 네트워크 알림을 화면에서 사용할 상태로 바꾸는 창구를 맡으므로, UI는 서버 패킷을 직접 해석하거나 참가자 목록을 별도로 관리할 필요가 없다.

## 구독의 수명을 서비스에 맞춘다

메시지 버스는 구독을 해제할 수 있는 객체를 반환한다. 방 서비스는 이 객체들을 `CompositeSubscription`에 모으고, 서비스가 정리될 때 구독을 한꺼번에 해제한다. 방을 나갈 때는 보관 중인 방 상태를 비우고 퇴장 이벤트를 발행한다.

서버는 도메인 결과를 어댑터를 통해 네트워크에 연결한다. 클라이언트는 네트워크 알림을 방 상태로 바꾼 뒤 UI에 이벤트로 전달한다. 양쪽 모두 계산·전송·화면 갱신의 책임을 나눠 구성했다.
