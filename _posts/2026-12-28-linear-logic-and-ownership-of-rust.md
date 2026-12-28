---
layout: post
title: '선형 논리와 러스트의 소유권'
date: '2026-12-28'
category: [rust]
---

## 선형 논리

### 전건 긍정

어떤 논리식 집합 $\Gamma$ 와 $\phi$ 에 대해서, $\Gamma$ 가 옳을 때 $\phi$ 도 옳다는 것을 $\Gamma \vdash \phi$ 로 나타낼 수 있다.  

$$
\Gamma \vdash \phi
$$

만약 현재 $\Gamma$ 이고, $\Gamma \rightarrow \phi$ ($\Gamma$ 라면 $\phi$ 이다)가 참이라면 아래와 같이 나타낼 수 있다.

$$
\Gamma, \Gamma \rightarrow \phi \vdash \phi
$$

예를 들어 $A$ 는 '여름이다.', $B$ 는 '아이스크림 매출이 증가한다.' 라고 하면 다음과 같다.

$$
A, A \rightarrow B \vdash B
$$

확장해서 $C$ 를 '물놀이 사고가 증가한다.' 라고 하면 다음과 같이 나타낼 수 있다.

$$
A, A \rightarrow B, A \rightarrow C \vdash B \land C
$$

($B\land C$ : $B$ 와 $C$ 는 모두 참이다.)

여기서 '여름이다'는 사실을 계속 추가하더라도 논리적으로는 아무런 문제가 없다. 즉, $A$ 를 여러 번 추가해도 논리식은 여전히 참이다.

$$
A, A, \cdots, A, A \rightarrow B, A \rightarrow C \vdash B \land C
$$

하지만 $A$ 가 소모되는 자원이라면 $A$ 를 여러번 추가하는 것과 추가하지 않는 것은 의미가 달라질 가능성을 내포하고 있다.  

다음과 같은 상황에서는 $B$ 가 참이라면 $C$는 참일 수 없다. 
- $A$ : 학내에서 사용할 수 있는 식권 1장을 가지고 있다.
- $B$ : 학생회관 식당에서 점심을 먹는다.
- $C$ : 기숙사 식당에서 점심을 먹는다.

$$
A, A \rightarrow B, A \rightarrow C \not\vdash B \land C
$$

식권은 한 장뿐이므로, 학생회관에서 식권을 내고 나면 기숙사 식당에 낼 식권은 남지 않는다.  

### 선형논리

그런데 지금까지 사용한 논리(고전 논리)에서는 위의 식이 성립해버린다. 가정은 몇 번이든 다시 사용할 수 있기 때문이다. 가정을 사용하면 사라지는 자원으로 다루려면 다른 논리가 필요한데, 이것이 선형 논리(linear logic)이다.

선형 논리에서는 $A \rightarrow B$ 대신 $A \multimap B$ 를 사용한다. $A \multimap B$ 는 '$A$ 를 소모해서 $B$ 를 얻는다'는 뜻이다. 

'$B$ 와 $C$ 는 모두 참이다'를 나타내던 $B \land C$ 도 두 가지로 나뉜다.

- $B \otimes C$ : $B$ 와 $C$ 를 모두 가진다.
- $B \mathbin{\&} C$ : $B$ 와 $C$ 중 원하는 하나를 고를 수 있다. 하지만 하나만 고를 수 있다.

또한 몇 번이든 사용할 수 있고, 사용하지 않아도 되는 가정에는 $!$ 를 붙인다. '식권을 내면 점심을 먹는다'는 규칙은 식권을 낸다고 해서 사라지지 않으므로 $!(A \multimap B)$ 로 나타낸다.

이제 식권 1장으로는 두 식당에서 모두 점심을 먹을 수 없다.

$$
A, !(A \multimap B), !(A \multimap C) \not\vdash B \otimes C
$$

대신 두 식당 중 한 곳을 고를 수는 있다.

$$
A, !(A \multimap B), !(A \multimap C) \vdash B \mathbin{\&} C
$$

두 곳에서 모두 점심을 먹으려면 식권이 2장 있어야 한다.

$$
A, A, !(A \multimap B), !(A \multimap C) \vdash B \otimes C
$$

앞에서 살펴본 '여름이다'는 몇 번을 사용해도 사라지지 않는 사실이므로 $!A$ 라고 할 수 있다.

## 러스트의 소유권

러스트에서 값은 기본적으로 선형 논리로 동작한다. 값을 함수에 넘기면 소유권이 이동(move)하고, 원래의 변수는 더 이상 사용할 수 없다.

```rust
struct Ticket;

fn eat_at_student_hall(_ticket: Ticket) {}
fn eat_at_dormitory(_ticket: Ticket) {}

fn main() {
    let ticket = Ticket;
    eat_at_student_hall(ticket);
    eat_at_dormitory(ticket); // error[E0382]: use of moved value: `ticket`
}
```

`eat_at_student_hall`은 `Ticket`을 소모하는 $A \multimap B$, `eat_at_dormitory`는 $A \multimap C$ 에 해당한다. `ticket`은 하나뿐이므로 두 함수를 모두 호출하는 코드는 컴파일되지 않는다.

반면 `Copy` 트레이트를 구현한 타입은 '여름이다'처럼 몇 번이든 사용할 수 있다.

```rust
#[derive(Clone, Copy)]
struct Summer;

fn sell_ice_cream(_summer: Summer) {}
fn warn_water_accident(_summer: Summer) {}

fn main() {
    let summer = Summer;
    sell_ice_cream(summer);
    warn_water_accident(summer); // Summer는 Copy이므로 문제가 없다.
}
```

### 소유권 이동과 복사, 메모리 자원

앞에서의 논의에서 '여름이다' $A$ 는 소모되지 않는 자원으로서 논의하였지만, 실제로 컴퓨터에서는 그러한 자원은 없다. 위의 `struct Summer` 역시 기본적으로 복사 동작을 보이는 구조체일 뿐, 소모되지 않는 자원인 것은 아니다.  

다만 비슷한 개념으로 동작을 정의할 수 있는 방법이 있다. 아래의 `sell_ice_cream` 함수는 `Summer`를 '빌려서 사용'한다. `Summer`를 수정할 필요가 없을 때는 대상을 참조 목적으로만 가져와 사용할 수 있다.  

```rust
fn sell_ice_cream(_summer: &Summer) {}
```


