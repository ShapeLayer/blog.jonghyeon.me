---
layout: post
title: '목적에 따라 자체 RAW TCP/UDP 데이터를 정의하고 사용하기'
date: '2027-01-02'
category: [report]
tags: [network, c, c++]
---

## Introduction

〈Development and Evaluation of a Unity-Based Virtual Simulation Program for Hospital-Based Disaster Nursing〉의 릴레이 서버 구현([`ktas-trainer-relay-server`](https://github.com/ShapeLayer/ktas-trainer-relay-server))에서 나는 응용 네트워킹 라이브러리를 사용하지 않고 자체적인 데이터 정의를 사용하였다.  

이전 시대에는 자체 네트워킹 구현은 양날 도끼같은 행위였다. 보안성을 아무리 검증하더라도 표준 프로토콜에 비할 것이 못된다는 것은 둘째치더라도, 대개의 상황에서는 순수하게 스펙 변화에 따라서 작업량이 뛰기 때문이다. 자체 구현을 도입하면서 얻으려는 효용이 독보적이지 않은 이상, 다소의 효용을 포기하는 것이 더 나았다.  

다만 현재는 분위기가 다소 바뀌었다. AI에 의해 개인의 구현 능력에 편차가 없다시피 되었으며, 노동집약적인 작업은 빠른 시간에 자동으로 수행되기 때문이다. 플랫폼별 소켓 인터페이스의 차이를 처리하거나 데이터의 직렬화 및 역직렬화 처리 구현은 이제 자동화된 도구를 통해 빠르게 수행할 수 있다.    

## 원격지와의 데이터 교환

이 프로젝트는 연구에 활용하기 위해 한정된 시나리오를 대상으로 구현한 멀티플레이어 시뮬레이션이다. 복수의 참여자가 동일한 가상 응급실에 접속하여 환자의 중증도를 분류하거나 의료기구를 조작하고, 함께 환자 침대를 이송하는 등의 과업을 수행한다.

가령 두 참여자가 하나의 침대를 이송한다고 하자. 각 참여자의 화면에 상대방을 표시하기 위해서는 참여자의 위치와 회전값을 교환하여야 한다. 동시에 침대의 위치와 회전값 역시 서로 일치하여야 하므로, 어느 클라이언트에서 수행한 물리 연산 결과를 공유할 것인지도 결정하여야 한다.  

따라서 오작동하더라도 상황을 쉽게 관리할 수 있을 뿐 아니라, 유출되어도 치명적인 정보가 없다. 서버는 일시적인 세션만을 유지시키는 수단으로 동작한다. 

[릴레이 서버 구현에서 정의한 메시지](https://github.com/ShapeLayer/ktas-trainer-relay-server/blob/d229239c6fd9ff6ec9a64679814d2ef06b396ae0/server/net/transport.hh)(`transport.hh`)를 용도에 따라 일부 나열하면 다음과 같다.

| 용도 | 교환하는 데이터 | 메시지 |
| :-: | :-: | :-: |
| 세션 참가 | 장면 식별자, 참여자 식별자, UDP 수신 포트 | `HELLO`, `WELCOME`, `READY` |
| 다른 참여자의 캐릭터 표시 | 위치, 몸과 머리의 회전값, 표시 플래그 | `PLAYER_STATE`, `PLAYERS_STATE` |
| 물체의 연산 담당자 변경 | 물체 식별자, 소유권 요청<sup>연산 담당자</sup>과 처리 결과 | `OWNERSHIP`, `WORLD_STATE` |
| 물리 연산 결과 공유 | 물체의 위치, 회전값, 선속도, 각속도, 갱신 순번 | `PHYSICS_SAMPLE`, `WORLD_STATE` |
| 시나리오 진행 상태 공유 | 항목 식별자, 해당 항목의 최신 값과 갱신 순번 | `PUBLISH`, `REPLICA` |

\* 서버 구현에는 인게임 환경을 다시보기할 목적이 포함되지 않으므로, 상태값 변화를 캡처해 아카이브할 필요가 없다. 서버는 마지막으로 보고받은 값만 보관하면 된다.

이 프로젝트에서는 사전에 지정된 참여자들이 관리자의 감독하에 시뮬레이션을 수행하는 것을 전제로 하였다. 따라서 참여자가 의도적으로 클라이언트를 변조하여 잘못된 연산 결과를 보고하거나, 중간자가 통신 내용을 가로채어 수정하는 상황은 설계 범위에서 제외하였다.  

## 소켓 통신의 도입

통신을 위해 소켓을 생성하고 포트에 바인딩 후 listen을 시작한다. `listener`는 IPv4(`AF_INET`), 스트림 소켓(`SOCK_STREAM`), TCP(`0`) 통신을 사용하는 소켓의 디스크립터<sup>1</sup>이다. 

<sup>1</sup> `int` 파일 디스크립터(리눅스/macOS) 혹은 `SOCKET` 핸들(윈도우)

```c
#ifdef _WIN32  //  Windows
#include <winsock2.h>
#include <ws2tcpip.h>
#ifdef _MSC_VER
#pragma comment(lib, "Ws2_32.lib")
#endif
#define SOCKET_TYPE SOCKET
#else  // macOS, Linux
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#define SOCKET_TYPE int
#endif

// ...

SOCKET_TYPE listener = socket(AF_INET, SOCK_STREAM, 0);

struct sockaddr_in addr = {0};
addr.sin_family = AF_INET;
addr.sin_addr.s_addr = INADDR_ANY;
addr.sin_port = htons(SERVER_PORT);

bind(listener, (struct sockaddr *)&addr, sizeof(addr));
listen(listener, 3);
```

이 구현은 앞으로 특정 네트워크 인터페이스의 주소를 명시하지 않고 호스트의 모든 로컬 IPv4 주소에 대해 지정한 포트로 들어오는 접속 요청을 받을 수 있다.  

<br />

반대로 클라이언트 측에서는 소켓을 생성하고 `listen` 중인 구현 측에 `connect`를 시도한다. 아래는 `127.0.0.1`에 연결을 시도한다.  

```c
SOCKET_TYPE sock = socket(AF_INET, SOCK_STREAM, 0);

struct sockaddr_in server = {0};
server.sin_family = AF_INET;
server.sin_port = htons(SERVER_PORT);
inet_pton(AF_INET, "127.0.0.1", &server.sin_addr);

connect(sock, (struct sockaddr *)&server, sizeof(server));
```

<br />

서버 측에서는 들어오는 연결에 대해 기본적으로 `accept`를 호출하여 처리할 수 있다. 다만 `accept`는 블로킹 함수이며, 간단한 서버 측 응답을 구현하면 대개는  단발성 응답만을 처리하는 흐름으로 구현될 것이다. 서버는 `accept`를 호출하여 접속 대기열에 존재하는 연결을 하나씩 수락하거나, 새로운 연결이 수립될 때까지 호출한 스레드의 실행이 중단된다.  

```c
struct sockaddr_in remote;
#ifdef _WIN32
int len = sizeof(remote);
#else
socklen_t len = sizeof(remote);
#endif
SOCKET_TYPE peer = accept(listener, (struct sockaddr *)&remote, &len);

// ...

char line[STRING_BUFFER_SIZE];
#ifdef _WIN32
int n = recv(peer, line, (int)sizeof(line) - 1, 0);  // (a)
#else
ssize_t n = recv(peer, line, sizeof(line) - 1, 0);  // (a)
#endif
if (n > 0) {
  line[n] = '\0';
  line[strcspn(line, "\r\n")] = '\0';

  char msg[STRING_BUFFER_SIZE + 50];
  snprintf(msg, sizeof(msg), "[%s]: %s\n", "Guest0", line);
  send(peer, msg, strlen(msg), 0);  // (b)
}
```

위의 구현에서 (a) 서버 측은 클라이언트 측과 통신에 사용할 소켓 `peer`를 획득하고 소켓에 클라이언트 측이 작성된 값을 읽어들인다. (b) 이어 읽어들인 값을 다시 클라이언트 측에 전송한다. `accept`는 이와 같이 단발적으로 처리된다. 

## 다중 접속 처리 / 멀티스레드

이 프로젝트에서는 여러 클라이언트와의 연결을 유지하면서, 각 클라이언트로부터 전달받은 입력에 따라 게임 상태를 갱신하고 그 결과를 다시 전파하여야 한다. 또한 클라이언트로부터 새로운 입력이 전달되지 않더라도 시간의 경과에 따라 처리하여야 할 작업이 존재한다.

이를 구현하는 방법 중 하나는 네트워크 처리와 게임 상태 관리를 서로 다른 스레드에서 수행하도록 하는 것이다.

```c
void enqueue_messages(SOCKET_TYPE, char[], int);

void handle_client(SOCKET_TYPE peer) {
  while (true) {
    int n = recv(peer, buffer, sizeof(buffer), 0);
    if (n <= 0) break;

    // 수신한 메시지를 스레드 안전한 큐에 추가
    enqueue_messages(peer, buffer, n);
  }
}

void accept_clients() {
  while (true) {
    SOCKET_TYPE peer = accept(listener, nullptr, nullptr);
    std::thread(handle_client, peer).detach();
  }
}

int main() {
  std::thread(accept_clients).detach();

  while (true) {
    process_messages(); // 클라이언트 입력 반영
    update_world();     // 물리 연산 및 게임 상태 갱신
    broadcast_world();  // 갱신된 상태 전파

    wait_next_tick();
  }
}
```

```
접속 관리 스레드
 ├─ 클라이언트 A 수신 스레드 ─┐
 ├─ 클라이언트 B 수신 스레드 ─┼─▶ 메시지 큐
 └─ 클라이언트 C 수신 스레드 ─┘ 

 메시지 큐 ─▶ 게임 루프 스레드
              ├─ 입력 처리
              ├─ 월드 갱신
              └─ 상태 전파
```

## 다중 접속 처리 - I/O 멀티플렉싱

혹은 `select`, `poll` 계열의 IO 멀티플렉싱 구현을 사용하여도 된다. 이 방법에서는 여러 소켓에서 발생하는 이벤트를 하나의 스레드에서 감시하고, 입출력이 가능한 소켓을 선별하여 처리한다. 대규모 세션에서는 오버헤드를 고려해야하겠으나, 이 프로젝트는 상대적으로 작은 규모였으므로 단일 스레드 IO 멀티플렉싱 구현을 사용하였다.  

```c
// poll
#ifdef _WIN32
#define POLL(fds, count, timeout) \
  WSAPoll((fds), static_cast<ULONG>(count), (timeout))
#else
#define POLL(fds, count, timeout) \
  poll((fds), (count), (timeout))
#endif


while (true) {
  std::vector<pollfd> events;

  // listener 피어를 폴링 대상으로
  events.push_back({listener, POLLIN, 0});

  // 참여자 피어들을 폴링 대상으로
  for (const auto &[fd, peer] : participants) {
    short flags = POLLIN;
    if (!peer.output.empty()) flags |= POLLOUT;

    events.push_back({fd, flags, 0});
  }

  // 50ms 동안 폴링 대상 소켓의 이벤트 발생 대기
  POLL(events.data(), events.size(), 50);

  // 새로운 접속 요청 처리
  // events[0](=listener)에서 POLLIN이 발생하면 accept 호출
  if (events[0].revents & POLLIN) {
    SOCKET_TYPE peer = accept(listener, nullptr, nullptr);
    if (peer != INVALID_SOCKET_VALUE) {
      set_nonblocking(peer);  // 들어오는 피어를 논블로킹 모드로 설정
      participants.try_emplace(peer);
    }
  }

  // 기존 클라이언트의 메시지 처리
  for (size_t i = 1; i < events.size(); i++) {
    auto &peer = participants.at(events[i].fd);

    if (events[i].revents & POLLIN)
      receive_messages(events[i].fd, peer);  // recv 호출

    if (events[i].revents & POLLOUT)
      send_messages(events[i].fd, peer);  // send 호출
  }

  // 연결이 종료된 클라이언트 정리
  remove_disconnected_clients();

  // ...
  // 세션 상태 업데이트, 전파
}
```

IO 멀티플렉싱 구현에서는 접속 대기 소켓과 기존 접속자들의 소켓을 함께 감시하므로, 스레드 차원에서 분리하지 않고도 단일 스레드에서 새로운 접속 요청과 여러 클라이언트의 메시지를 처리할 수 있다.  

또한 들어오는 접속 요청 fd를 `set_nonblocking` 해두었는데, 이렇게 하여 IO 함수 호출이 블로킹되지 않게 할 수 있다. 논 블로킹 상태에서 IO를 호출하면, 마땅한 데이터가 없을 때 멈추지 않고 즉시 -1을 반환한다.  

> \*참고:
> ```c
> // peer는 accept로 획득한 소켓이다. (리눅스/macOS)
> ssize_t n = recv(peer, buffer, sizeof(buffer), 0);
> printf("%zd\n", n);
> // 논블로킹 모드에서 읽을 데이터가 없으면 -1을 반환하고 errno는 EAGAIN 또는 EWOULDBLOCK으로 설정된다.
> ```  
{: .prompt-info }

> \*참고: 위 코드에서는 `recv`/`send` 호출을 블로킹/논블로킹 논의의 대상으로 하였다. 그러나 설명을 위해 `receive_messages`/`send_messages`라는 가상의 추상화 래퍼를 가정하였다.  
{: .prompt-info }

## 사례: ktas-trainer-relay-server의 커스텀 응용 계층 구현

위와 같이 구현한 트랜스포트 계층 위에 [〈원격지와의 데이터 교환〉](#원격지와의-데이터-교환) 절에서 언급한 것과 같은 메시지 타입을 정의하고, 타입에 따라 직렬화/역직렬화 할 수 있는 패킷 구조를 정의해 사용할 수 있다.  

| Body Length<sup>2</sup> | Message Type | NULL | Payload |
| :-: | :-: | :-: | :-: |
| 4Bytes | 1~31Bytes | 1Byte(`00`) | Variable |

<sup>2</sup> 상태값 브로드캐스트에 사용하는 패킷은 UDP 통신으로 처리되므로 Body Length 필드가 존재하지 않도록 구성하였다.  

> 메시지가 가변 길이인데, 개발 과정에서 스펙의 지속 변경되어 다소 유연성을 갖게 하기 위해 열거하지 않고 문자열로 정의하였다. 최초에는 이어지는 `\0`을 포함해 32바이트 고정 크기로 가정하였으나, 빈 바이트 공간을 낭비하는 것보다 가변 길이로 두고 메시지 타입 문자열의 끝에만 널 문자를 붙이는 것이 더 효율적이라고 판단하였다.  
{: .prompt-info }

<br />

이 구현은 유니티 클라이언트 간의 데이터 교환을 목적으로 작성하였으므로, 유니티가 제공하는 기본적인 엔진 처리를 구현해내는 것이 이후 문제의 여지를 두지 않을 것이라 판단하였다. RigidBody를 위시한 물리 연산 처리가 바로 그것이다.  

하지만 물리 엔진까지 구현할 것이라면 자체 게임 엔진을 재개발할 것과 다르지 않게 되며, 산정한 작업 범위를 한참은 상회한다. 이에 이 구현에서는 유니티 엔진에 의존하는 물리 연산을 클라이언트에 위임하였다. 특정 참여자가 소유한 물체는 해당 참여자가, 소유자가 없는 물체는 서버가 선정한 대리자 클라이언트가 연산을 수행한다. 서버는 기존 대리자가 자격을 유지하는 동안에는 그대로 두고, 새로 선정할 때에는 조건을 만족하는 참여자 중 접속 식별자가 가장 작은 참여자를 대리자로 선정한다. 이렇게 보고받은 연산 결과를 다른 클라이언트에게 브로드캐스트한다.  

서버는 이렇게 대리한 클라이언트를 전적으로 신뢰한다. 이렇게 구현한 데에는 이 클라이언트-서버 프로젝트가 실제 게임이 아니라, 연구용으로 한정된 시나리오만을 구현하며 잘 관리된 상황에서 감독되어 동작할 것을 전제하였기 때문이다. 기대 사용자는 위조된 값을 보내도록 클라이언트를 수정하여도 획득할 수 있는 이득이 없다.  

### 대리 처리

하지만 서버 측이 대리자 클라이언트의 값을 검증하는 최소한의 장치는 마련해두었다. 이것은 악의적인 공격을 고려했다기보다는 대리자 클라이언트가 예기치 못한 지연이나 연결 끊김으로부터 발생할 문제를 최소화하기 위함이다.  

서버는 대리자 클라이언트가 3초 동안 새로운 월드 상태의 수신을 확인하지 않으면 대리자를 다시 선정하도록 하였다. 이때 네트워크 지연 등으로 인해 이전 대리자 클라이언트가 전송한 연산 결과가 새 대리자가 선정된 이후에 도착할 수 있다. 따라서 서버는 연산 결과를 보고한 클라이언트의 식별자와 권한 세대 번호를 확인하여, 현재 연산 권한에 해당하지 않는 보고는 무시하도록 하였다.  

```cpp
static bool eligible(const Participant &peer, Clock::time_point now)
{
  // 준비 직후에는 Ready 수신 시각, 이후에는 세션 상태값 전파를 수신 확인한 시각을 사용.
  return peer.ready && !peer.closed && now - peer.last_udp < std::chrono::seconds(3);
}
```

![](/static/posts/2027-01-02-using-raw-tcp-udp-for-specific-purpose/mermaid-diagram.png)  

이전 대리자 클라이언트와 새 대리자 클라이언트를 구분하기 위해 [대리자의 세대 값](https://github.com/ShapeLayer/ktas-trainer-relay-server/blob/d229239c6fd9ff6ec9a64679814d2ef06b396ae0/server/runtime/session.cc#L567-L598)을 관리한다. 새 대리자 클라이언트가 선정되면 서버는 세대 값(`epoch_`)를 증가시키고, 인게임 상태를 브로드캐스트하는 `WORLD_STATE` 패킷에 새 대리자 정보를 포함시켜 준비 여부를 확인한다. 새 대리자 클라이언트가 2초 안에 `PROXY_READY`를 보내 수락하지 않으면 서버는 새 후보를 선정한다.

```cpp
if (candidate != proxy_)
{
  proxy_ = candidate;
  proxy_confirmed_ = false;
  proxy_deadline_ = now + std::chrono::seconds(2);
  ++epoch_;

  // 중략

  for (auto &body : bodies_)
    if (!body.owner)
      body.renew_authority();
}
```

`WORLD_STATE` 메시지의 페이로드 도입부  

| Field | Size | Description |
| :-: | :-: | :-- |
| Epoch | 8Bytes | 대리자 세대 번호 |
| Proxy ID | 8Bytes | 현재 대리자의 참여자 식별자 |
| Sequence | 8Bytes | 월드 상태의 배포 순번 |
| ... | ... | ... |

`PROXY_READY` 메시지의 페이로드  

| 세대 번호 | 수락 여부 |
| :-: | :-: |
| 8바이트 | 1바이트 (`01` 수락, `00` 거절) |
