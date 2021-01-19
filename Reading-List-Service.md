# Reading List Service
이 마이크로서비스는 사용자가 최근에 읽었던 아티클, 저장했던 아티클 정보를 관리한다. 최근에 읽었던 아티클을 Kafka에서 `read-article` 토픽을 Consume해서 정보를 얻는다. 아티클을 저장하는 것은 API를 통해 처리한다.

## Event Consume
[User Service Wiki](https://github.com/KumKeeHyun/medium-rare/wiki/User-Service)에서 설명한 것 처럼 `Exactly-Once`를 이용해야 한다. Consumer에서는 사용한 패키지의 구현을 믿고 진행했다. 

Consumer 쪽에서는 이벤트를 한번 전달받는 것보다는 얼마나 많은 메시지를 처리할 수 있는지에 초점을 맞추어 구현하려 했다. `read-article` 메시지를 받을 때마다 DB에 쓰기연산을 하기 때문에 데이터베이스의 쓰기성능이 중요하고  Consumer Group으로 여러 인스턴스를 실행하는 대처가 필요하다. 그래서 이 서비스에서 데이터베이스는 NoSQL 기반으로 해야할 것 같은데 나는 DB를 여러개 실행시킬만큼 여유롭지 않기 때문에 그냥 mariaDB를 사용했다.

### 아티클 조회
`read-article` 토픽에서 다음과 같은 이벤트를 받는다.

```go
type ReadArticleEvent struct {
	User      UserInfo    `json:"user"`
	Article   ArticleInfo `json:"article"`
	Timestamp time.Time   `json:"timestamp"`
}

type UserInfo struct {
	ID     int    `json:"id"`
	Name   string `json:"name"`
	Gender string `json:"gender"`
	Birth  int    `json:"birth"`
}

type ArticleInfo struct {
	ID         int    `json:"id"`
	AuthorID   int    `json:"author_id"`
	AuthorName string `json:"author_name"`
}
```

이 이벤트에서 `User.ID`, `Article.ID`, `Timestamp` 정보를 DB에 저장한다. `User.ID`, `Article.ID`가 primary-key이고 기본키가 충돌하는 상황에서는 `Timestamp`만 업데이트한다. 최근에 읽은 아티클에 대한 정보는 Timestamp로 정렬해서 10개만 조회한다.

## Coupling
이 마이크로서비스는 Article Service와 긴밀하게? 결합되어 있다. Reading List Service는 아티클의 식별자 정보(id)만 관리하기 때문에 아티클에 대한 전체 정보를 Article Service에게 요청한다. 동기식인 REST로 요청을 하고 하나의 API만 사용한다. `http://article-service/v1/articles/list`로 요청을 하고 Query로 아티클 식별자의 배열을 전달해야 한다. Key는 `ids`이고 Value는 `1,2,3,4`같이 쉼표로 구분하는 하나의 문자열로 마샬링해서 전달한다.
