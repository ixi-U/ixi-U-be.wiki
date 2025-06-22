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

- `NodeByLabelScan → NodeIndexSeek`로 변경되어 전체 탐색 제거
- `DbHits`가 1010 → 11로 약 99% 이상 감소
- `Filter` 연산 제거: 인덱스로 필터링을 대체
- 탐색 방식 향상 및 리소스 절감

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

- `NodeByLabelScan` 제거 → 전체 탐색 대신 인덱스 기반 직접 조회
- `Filter` 제거 → 조건 일치 여부를 탐색 단계에서 해결
- `DbHits` 약 2010 → 11로 99% 이상 감소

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

- `NodeIndexSeek` 사용으로 전체 노드 탐색 제거
- `Filter` 제거 → 조건 처리 비용 제거
- `DbHits`: 2021 → 21, 약 99% 이상 감소
- 탐색 정확도 증가 (1 estimated → 1 actual)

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

## 쿼리 프로파일링 전후 비교
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/0ab5a25c-8d31-4bed-ba3e-78f12a0ed859" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/016a5d6c-351a-4251-9d21-84a6eeafc9c3" width="300"/></td>
  </tr>
</table>

- `REVIEWED` ID로 바로 조회하므로 탐색 범위 축소, 처리 속도 향상
- `User`, `Plan` 노드 함께 조회 x. 쿼리 단순화 및 처리량 감소
- 전체 노드 중에서 필요한 관계 하나만 접근해 DB 부하 감소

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

- `Plan` ID로 바로 조회하므로 탐색 범위 축소, 처리 속도 향상
- `User`, `Plan` 노드 함께 조회하지 않아 쿼리 구조 단순화 및 처리량 감소
- 전체 `User` 노드 스캔 없이 필요한 관계만 탐색해 DB 부하 감소
- 인덱스를 활용한 `Plan` 탐색으로 불필요한 필터 연산 제거
- 관계 탐색 방향 최적화로 조회 효율성 증가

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

- 5,001개 전체 `Plan` 노드를 탐색하던 과정 생략
- `Filter` 연산 없이 바로 결과 도출, 조건 필터 비용 감소
- 1,231개 결과를 동일하게 내면서도 1,200회 이상 접근 감소