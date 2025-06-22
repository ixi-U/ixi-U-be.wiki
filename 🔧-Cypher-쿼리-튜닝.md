# 요금제 목록 조회

## 쿼리

```sql
MATCH (p:Plan)
WHERE p.planType = $planType
  AND p.planState <> 'DISABLE'
  AND (
        p.name CONTAINS $searchKeyword
      )
  AND (
        p.mobileDataLimitMb < $cursorSortValue OR
        (p.mobileDataLimitMb = $cursorSortValue AND p.id > $planId)
      )

OPTIONAL MATCH (p)-[:HAS_BENEFIT]->(sb:SingleBenefit)
WITH p, collect({id: sb.id, name: sb.name}) AS singleBenefits

OPTIONAL MATCH (p)-[:HAS_BENEFIT]->(bb:BundledBenefit)
WITH p, singleBenefits, collect({id: bb.id, name: bb.name}) AS bundledBenefits

WITH DISTINCT p, singleBenefits, bundledBenefits

RETURN
  p.id AS id,
  p.name AS name,
  p.mobileDataLimitMb AS mobileDataLimitMb,
  p.sharedMobileDataLimitMb AS sharedMobileDataLimitMb,
  p.callLimitMinutes AS callLimitMinutes,
  p.messageLimit AS messageLimit,
  p.monthlyPrice AS monthlyPrice,
  p.priority AS priority,
  singleBenefits,
  bundledBenefits

ORDER BY
  CASE WHEN p.mobileDataLimitMb = -1 THEN 999999 
  ELSE p.mobileDataLimitMb END DESC,
  CASE WHEN p.sharedMobileDataLimitMb = -1 THEN 999999 
  ELSE p.sharedMobileDataLimitMb END DESC,
  CASE WHEN p.callLimitMinutes = -1 THEN 999999 
  ELSE p.callLimitMinutes END DESC,
  CASE WHEN p.messageLimit = -1 THEN 999999 
  ELSE p.messageLimit END DESC,
  p.id ASC

LIMIT 11
```

# ID 기반 User 조회

## 쿼리

```sql
MATCH (u:User {id: $userId}) return u
```

## 인덱스

```sql
CREATE INDEX user_id_index FOR (u:User) ON (u.id)
```

## 쿼리 프로파일링 전후 비교

![image.png](attachment:87227fc0-be0d-462e-865c-10ab1b7afa15:image.png)

![image.png](attachment:ac5bc114-086d-4cec-8a0d-fa931975735e:image.png)

- 인덱스 적용 전에는 `NodeByLabel` 로 전체 사용자 노드를 탐색
- 인덱스 설정 후 `NodeIndexSeek` 로 인덱스를 통해 단일 노드 탐색하도록 개선

# KakaoID 기반 User 조회

## 쿼리

```sql
MATCH (u:User {kakaoId: $kakaoId}) return u
```

## 인덱스

```sql
CREATE INDEX user_kakao_id_index FOR (u:User) ON (u.kakaoId)
```

## 쿼리 프로파일링 전후 비교

![image.png](attachment:47e6eb57-e1a7-467b-a5f9-5f1b11a6c776:image.png)

![image.png](attachment:5f0a5e98-4c71-4244-84d3-54f1f8212df0:image.png)

- 인덱스 적용 전에는 `NodeByLabel` 로 전체 사용자 노드를 탐색
- 인덱스 설정 후 `NodeIndexSeek` 로 인덱스를 통해 단일 노드 탐색하도록 개선

# ID 기반 Plan 조회

## 쿼리

```sql
MATCH (p:Plan {id: $planId}) return p
```

## 인덱스

```sql
CREATE INDEX plan_id_index FOR (p:Plan) ON (p.id)
```

## 쿼리 프로파일링 전후 비교

![image.png](attachment:ac1149c2-eeb8-46c9-b025-1e2640738ab3:image.png)

![image.png](attachment:3c14ab42-8967-4789-8782-49692d8beaa0:image.png)

- 인덱스 적용 전에는 `NodeByLabel` 로 전체 요금제 노드를 탐색
- 인덱스 설정 후 `NodeIndexSeek` 로 인덱스를 통해 단일 노드 탐색하도록 개선

# ID 기반 리뷰 수정 및 삭제

## 기존 쿼리

```cypher
// 조회
MATCH (u:User)-[r:REVIEWED]->(p:Plan)
WHERE id(r) = $reviewId
SET r.comment = $comment

// 삭제
MATCH (u:User)-[r:REVIEWED]->(p:Plan)
WHERE id(r) = $reviewId
DELETE r
```

- `REVIEWED` 관계만 조회하는 쿼리에서 `User` , `Plan` 도 함께 스캔하는 비효율 발생

## 개선된 쿼리

```sql
// 조회
MATCH ()-[r:REVIEWED]-()
WHERE id(r) = $reviewId
SET r.comment = $comment

// 삭제
MATCH ()-[r:REVIEWED]-()
WHERE id(r) = $reviewId
DELETE r
```

- ID 기반으로 REVIEWED 관계를 바로 조회하여 수정/삭제 수행하도록 개선
- 추가적인 라벨 조회 비용이 발생하는 상황 방지

## 쿼리 프로파일링 전후 비교

![image.png](attachment:56785b0f-7ed7-4f97-a9c7-654a2134a093:image.png)

![image.png](attachment:85741090-be16-4ac4-975b-19390a4a8e3f:image.png)

# 사용자 요금제 구독 이력 확인 / 삭제

## 쿼리

```sql
// 삭제
MATCH (:USER {id: $userId})-[s:SUBSCRIBED]->() DELETE r;

// 사용자 요금제 구독 이력 확인
RETURN EXISTS {
	MATCH (u:User {id: $userId})-[s:SUBSCRIBED]->(p:Plan {id: $planId})
}
```

## 인덱스

```sql
create index user_id_index for (u:User) on u.id; 
create index plan_id_index for (p:Plan) on p.id;
```

## 쿼리 프로파일링 전후 비교

![plan.png](attachment:c5974ebf-ed42-4170-a90e-a610501063c1:plan.png)

![image.png](attachment:cc1ece54-51f3-42d5-aa68-bc138c882fde:image.png)

- 인덱스 적용 전 `User` 에서 시작하여 라벨 스캔 후 `userId` 비교, 전체 `User` 노드를 스캔하는 비효율 발생
- 인덱스 적용 후 `Plan` 에서 시작, `NodeIndexSeek` 로 빠르게 `Plan` 조회 후 관계 탐색토록 개선

---

# 인덱스

# 요금제 타입 기반 요금제 목록 조회

## 쿼리

```sql
PROFILE MATCH (p:Plan)
WHERE p.planType='ONLINE'
RETURN p;
```

## 인덱스

```sql
CREATE INDEX plan_type_index IF NOT EXISTS FOR (p:Plan) ON (p.planType);
```

## 쿼리 프로파일링 전후 비교
![인덱스 전](https://github.com/user-attachments/assets/1ccdd690-55d4-40c3-9d85-f2875df9d291)

![인덱스 후](https://github.com/user-attachments/assets/ca604d3a-360f-4e4e-84c4-21a57fa05f9b)