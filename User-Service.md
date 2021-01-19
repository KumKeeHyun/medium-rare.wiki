# User Service

## JWT 인증
사용자의 정보를 Medium Rare의 모든 마이크로서비스에서 조회할 수 있도록 비밀번호같은 민감한 정보를 제외한 모든 정보를 Claim안에 저장한다. 

```go
type AccessClaim struct {
	ID     int    `json:"id"`
	Email  string `json:"email"`
	Name   string `json:"name"`
	Gender string `json:"gender"`
	Birth  int    `json:"birth"`
	jwt.StandardClaims
}

type RefreshClaim struct {
	ID int `json:"id"`
	jwt.StandardClaims
}
```

토큰 발급은 Access, Refresh 쌍으로 이루어진다. Access, Refresh 토큰의 유효기간은 각각 10분, 12시간이다. Access 토큰의 유효기간이 지나면 `/v1/users/auth/refresh`로 Refresh 토큰을 보내서 인증 토큰 쌍을 재발급받아야 한다. 

인증이 필요한 엔드포인트에 접근할 때 Access 토큰을 헤더에 담아서 요청해야 한다.

## Event Produce
Medium Rare의 다른 마이크로서비스와 비동기 통신을 위해 Kafka의 특정 토픽으로 이벤트를 전달한다. 이벤트를 Kafka에 어떻게 전달할지 2가지 방법중에 고민했다.

- A, B... 이벤트들을 모두 한 토픽에 전달, 각 메시지에는 이벤트를 식별하는 정보를 추가
- A, B... 이벤트들을 각 토픽에 전달

Kafka Consumer 입장에서 여러 이벤트하 하나의 토픽에 있다면 그중 원하지 않는 이벤트를 받을 수 있고 핸들러 구현도 복잡해질 것 같아서 후자를 선택했다.

이벤트 전달은 Kafka가 지원한다고 하는 `Exactly-Once` 스펙을 믿고 오류에 대한 재시도 처리는 구현하지 않았다. 이 스펙을 위해 Sarama Producer(Kafka Client)을 다음과 같이 설정했다.
```go
// 모든 Replicas에 메시지가 전달될 때까지 기다림
cfg.Producer.RequiredAcks = sarama.WaitForAll
// 재시도 횟수 10번
cfg.Producer.Retry.Max = 10
cfg.Producer.Return.Successes = true
```

### 회원가입
새로운 회원이 등록되면 해당 사용자의 정보를 `create-user` 토픽으로 보낸다. 이벤트 형식은 다음과 같다.
```go
type CreateUserEvent struct {
	ID     int    `json:"id"`
	Email  string `json:"email"`
	Name   string `json:"name"`
	Gender string `json:"gender"`
	Birth  int    `json:"birth"`
}
```

### 회원탈퇴
회원정보가 삭제되면 해당 사용자의 정보를 `delete-user` 토픽으로 보낸다. 이벤트 형식은 다음과 같다.
```go
type DeleteUserEvent struct {
	ID     int    `json:"id"`
	Email  string `json:"email"`
	Name   string `json:"name"`
}
```