# Trend Service
이 마이크로서비스는 어떤 사용자가 어떤 아티클을 읽었는지에 대한 정보를 저장하고 쌓인 정보를 바탕으로 사용자에게 아티클을 추천해준다. 상용 서비스는 아티클을 주제별로 라벨링하고 사용자의 기록을 추적해서 아티클을 추천하는 방식으로 진행되겠지만 Medium Rare는 예시프로젝트이고 능력도 부족해서 아티클의 주제를 고려하지 않고 사용자의 정보도 나이, 성별같은 정보만 활용해서 추천 리스트를 뽑는 방식으로 진행한다. 그래서 이 서비스의 이름을 `Recommendation`이 아니라 `Trend`로 지었다.

- Medium의 추천 시스템 : [Medium's Go Recommendations Microservice](https://medium.engineering/rex-mediums-go-recommendation-microservice-e077bc9582a)

## Event Consume
[Reading List Service Wiki](https://github.com/KumKeeHyun/medium-rare/wiki/Reading-List-Service)에서 설명했던 `read-article` 토픽의 이벤트를 Consume한다. 이 이벤트에서 `User.Gender`, `User.Birth`, `Article.ID`, `Timestamp` 정보를 DB에 저장한다. 

## Trend List
인기있는 아티클을 뽑는 것은 조회수를 기반으로 선정한다. 데이터베이스 테이블에 `read-article` 이벤트를 모두 저장하고 다음과 같은 Query를 통해서 아티클 리스트를 뽑는다. 

```sql
SELECT article_id FROM read_records
WHERE (gender=?), (birth BETWEEN ? AND ?), (timestamp > ?)
GROUP BY article_id
ORDER BY count(*) LIMIT 10;
```

`WHERE`절을 이용해서 특정 성별, 세대, 기간을 `남성, 20대, 최근 1달` 같이 필터링을 할 수 있도록 했다. 추천 서비스를 흉내내기 위해서 야매로 설계했기 때문에 조잡하긴 하지만 예시서비스이기 때문에 이해해주세요.

## Coupling
[Reading List Service Wiki](https://github.com/KumKeeHyun/medium-rare/wiki/Reading-List-Service)와 동일하게 이 서비스는 아티클의 식별자 정보만 관리하기 때문에 Aritlce Service에게 아티클에 대한 전체 정보를 요청한다. 요청방식은 Reading List Service와 동일하다. 