# 5분만에 메시징 인프라 구성하기

ZSMQ 를 이용해서 5분만에 메시징 플랫폼을 구성해봅시다.

예제는 다음과 같은 상황을 구현합니다.

<img width="1352" alt="image" src="https://user-images.githubusercontent.com/48385288/193443880-2538a642-7d87-4fd3-89dd-70cbc587f688.png">

- **order-service** 에서 두가지 이벤트를 발행합니다.
  1. `ORDER-CONFIRMED`
  2. `ORDER-CANCELED`
- **delivery-service** 에서는 두가지 이벤트를 consume 합니다
  - `ORDER-CONFIRMED` 의 payload 는 객체 형태입니다.
  - `ORDER-CANCELED` 의 payload 는 String 형태입니다.

# 순서

구성 순서는 [README](https://github.com/dhslrl321/zsmq) 에 존재하는 quick start 를 그대로 따릅니다.

1. run messaging server and dashboard
2. gradle dependency
3. configure property
4. just U.S.E it

# 1. run messaging server and dashboard

우선 도커를 이용해서 messaging 서버와 dashboard 를 실행시킵니다.

<img width="1586" alt="image" src="https://user-images.githubusercontent.com/48385288/193444017-82f42de5-eee0-4273-bed2-9d860f7ec9e5.png">

잘 실행된 것을 확인합니다.

# 2. gradle dependency

gradle 의존성을 추가하기 위해서 두개의 spring application 을 생성해줍니다.

<img width="171" alt="image" src="https://user-images.githubusercontent.com/48385288/193444059-7bf7e383-ce4d-4f61-917d-739bb292757f.png">

그리고 각각의 `build.gradle` 에서 의존성을 추가합니다.

<img width="1390" alt="image" src="https://user-images.githubusercontent.com/48385288/193444105-bf8c6a7b-2fe2-40b0-81cf-a679de73e5b8.png">

version 은 [release note](https://github.com/dhslrl321/zsmq/releases) 를 확인해주세요

# 3. configure property

두 애플리케이션의 용도는 서로 다릅니다.

1. order-service
2. delivery-service

### order-service

order-service 는 메시지를 발행하는 애플리케이션입니다.

다음과 같이 `application.yml` 설정하세요

<img width="436" alt="image" src="https://user-images.githubusercontent.com/48385288/193444204-e2f5be7a-00a0-47f3-9f09-11a8489a00b9.png">

`zsmq.listening` 을 false 로 준다는 것은 메시지 리스너 스레드를 실행시키지 않겠다는 뜻입니다.
