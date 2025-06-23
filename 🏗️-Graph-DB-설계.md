## Graph DB Schema
![image](https://github.com/user-attachments/assets/c3726895-31d8-4b6f-8975-96b7fae9a1d1)
<html><head></head><body>

노드 타입 | 설명 | 주요 속성 예시
-- | -- | --
`User` | 서비스 이용자 | `id`, `age`, `gender`, `createdAt`
`Plan` | 통신 요금제 | `id`, `name`, `mobileDataLimit'
`BundledBenefit` | 요금제에 포함된 묶음 혜택 | `id`, `name`, `choice`(선택 가능 개수)
`SingleBenefit` | 요금제에 포함된 단일 혜택 | `id`, `name`, `subscript`, `benefitType`

관계 타입 | 시작 노드 → 끝 노드 | 설명 | 속성 예시
-- | -- | -- | --
`SUBSCRIBED` | `User → Plan` | 사용자가 구독한 요금제 | `createdAt`
`REVIEWED` | `User → Plan` | 사용자가 리뷰를 남긴 요금제 | `point`, `comment`, `createdAt`
`HAS_BENEFIT` | `Plan → BundledBenefit` | 요금제가 포함하는 묶음 혜택 | 없음
`INCLUDED` | `BundledBenefit → SingleBenefit` | 묶음 혜택에 속한 단일 혜택 | 없음

## Relational DB 대비 Graph DB의 이점
### 도메인 구조와 데이터 간 관계의 직관적 표현
- `User → SUBSCRIBED → Plan`, `Plan → HAS_BENEFIT → Benefit` 등 관계 자체가 1급 객체
- 설계 단계에서 실세계의 개념을 그대로 모델링 가능

### 관계 중심 쿼리 성능의 극대화
- JOIN이 많은 RDB에 비해, 노드-관계 기반 탐색은 $O(1)$ ~ $O(logN)$ 수준으로 빠름
- 사용자 → 리뷰한 요금제 → 혜택 등 깊은 관계 탐색에 최적화

### RDB에 비해 데이터 모델 변경이 유연
- 스키마가 고정되지 않아 새로운 관계/노드 추가 시 마이그레이션 부담 완화
- 예: `HAS_USED`, `VIEWED`, `LIKED` 등 새로운 관계를 손쉽게 추가 가능

### AI, 벡터 검색과의 높은 연계성
- 그래프 연결 구조를 기반으로 유사 요금제 추천, RAG(LLM 연계)에 활용 가능
- 벡터 DB와 연계하여 임베딩 기반의 유사도 탐색 + 구조 기반 관계 탐색 동시 지원

### Cypher 쿼리 언어의 간결함
- 복잡한 SQL JOIN 문에 비해 Cypher는 관계 흐름 그대로 읽히는 선언형 쿼리 구조
```
MATCH (u:User)-[:SUBSCRIBED]->(p:Plan)-[:HAS_BENEFIT]->(b:Benefit)
WHERE u.id = $userId
RETURN p.name, b.name
```