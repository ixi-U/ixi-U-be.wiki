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
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/442b682e-a9b1-47d3-98ee-2ca2eb35bb8a" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/b6454ad1-e445-486e-aead-c4564e8ce900" width="300"/></td>
  </tr>
</table>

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
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/3104bba5-41bd-4273-8e04-84dfc4179122" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/d9a4f33c-130e-41a0-9db9-1a0561a34fc2" width="300"/></td>
  </tr>
</table>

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
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/e220d11d-5cbf-4662-85b7-3b24b63b9b26" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/f733b915-4b84-4c0c-9671-a0096abae3a2" width="300"/></td>
  </tr>
</table>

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
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/0ab5a25c-8d31-4bed-ba3e-78f12a0ed859" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/016a5d6c-351a-4251-9d21-84a6eeafc9c3" width="300"/></td>
  </tr>
</table>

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
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/64bd65cc-ee6a-4f09-b186-5863d598b496" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/84ddad3d-a3d0-4e0f-848f-d15d96553c7a" width="300"/></td>
  </tr>
</table>

- 인덱스 적용 전 `User` 에서 시작하여 라벨 스캔 후 `userId` 비교, 전체 `User` 노드를 스캔하는 비효율 발생
- 인덱스 적용 후 `Plan` 에서 시작, `NodeIndexSeek` 로 노드 풀스캔 없이 `Plan` 조회 후 관계 탐색토록 개선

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
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/c1e71ec6-300c-4c89-a5e6-33c036829c92" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/965cc38e-48d1-424b-8589-4dfc20fb6283" width="300"/></td>
  </tr>
</table>
