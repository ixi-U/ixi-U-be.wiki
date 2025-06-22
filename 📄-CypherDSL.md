# 📍 CypherDSL이란?

> Java 코드로 Cypher 쿼리를 타입 안전하게 생성할 수 있는 라이브러리

</aside>

→ JPA의 **QueryDSL**과 비슷하다!

**쿼리 문자열을 직접 다루지 않아도 되므로**, 쿼리 오류를 컴파일 타임에 잡을 수 있음

# 📁 기본 구조

```java
import org.neo4j.cypherdsl.core.*;

Node person = Cypher.node("Person").named("p");
Statement statement = Cypher.match(person)
    .returning(person.property("name"))
    .build();
```

위에서 CypherDSL로 작성한 `statement` 를 Cypher 쿼리로 변환하면 아래와 같다.

```java
MATCH (p:Person)
RETURN p.name
```

# 📄 주요 구성 요소

## 1. 노드 생성

```java
Node n = Cypher.node("Label1").named("alias");
```

- Label: 노드의 라벨
- alias: 이 노드의 별칭

## 2. 관계(Relationship) 생성

```java
Relationship r = person.relationshipTo(company, "WORKS_AT");
```

## 3. **패턴 매칭 (MATCH)**

```java
Cypher.match(person)
```

- Cypher의 MATCH 절에 해당
- 패턴을 지정하고 이어서 `.where(…)` , `.returning(…)` 등을 붙일 수 있음

## 4. 조건절 (WHERE)

```java
.where(person.property("age").gt(literalOf(30)))
```

- 비교: `.gt()` , `.lt()` , `.gte()` , `.lte()` , `.eq()` , `.isNull()` , `.isNotNull()`  등
- 논리 연산: `.and()` , `.or()` , `.not()`

## 5. RETURN 절

```java
.returning(person.property("name"))
```

## 6. 정렬 (ORDER BY)

```java
.orderBy(person.property("age").desending())
```

## 7. LIMIT / SKIP

```java
.limit(10).skip(20)
```

## **8. CREATE / MERGE**

```java
Cypher.create(person)
Cypher.merge(person)
```

## 🔎 예제: 프로젝트 관련 요금제 쿼리

```java
 Node p = Cypher.node("Plan").named("p");
 Node b = Cypher.node("SingleBenefit").named("b");
 Relationship relationship = p.relationshipTo(b, "HAS_BENEFIT");

 Statement statement = Cypher.match(p)
								.where(condition)
                .optionalMatch(relationship)
                .with(p, Cypher.collect(Cypher.mapOf(
                        "id", b.property("id"),
                        "name", b.property("name"),
                        "description", b.property("description")
                )).as("singleBenefits"))
                .returning(
                        p.property("id").as("id"),
                        p.property("name").as("name"),
                        p.property("mobileDataLimitMb").as("mobileDataLimitMb"),
                        p.property("sharedMobileDataLimitMb").as("sharedMobileDataLimitMb"),
                        p.property("callLimitMinutes").as("callLimitMinutes"),
                        p.property("messageLimit").as("messageLimit"),
                        p.property("monthlyPrice").as("monthlyPrice"),
                        p.property("priority").as("priority"),
                        Cypher.name("singleBenefits")
                )
                .orderBy(planSortOption.getOrder() == SortOrder.ASC
                                ? p.property(planSortOption.getField()).ascending()
                                : p.property(planSortOption.getField()).descending(),
                        p.property("id").ascending())
                .limit(limit + 1)
                .build();

List<PlanSummaryDto> content = neo4jTemplate.findAll(statement, params, 
								PlanSummaryDto.class);
```

위의 CypherDSL을 Cypher 쿼리로 변환하면 아래와 같다.

```java
MATCH (p:Plan)
WHERE ...
OPTIONAL MATCH (p)-[:HAS_BENEFIT]->(b:SingleBenefit)
WITH p, collect({id: b.id, name: b.name, description: b.description}) AS singleBenefits
RETURN p.id AS id, p.name AS name, ..., singleBenefits
ORDER BY p.monthlyPrice ASC, p.id ASC
LIMIT 11
```

## OPTIONAL MATCH

```java
.optionalMatch(relationship)
```

- OPTIONAL MATCH는 관계가 없는 경우에도 노드가 결과에 포함되도록 함

## WITH

```java
.with(p, Cypher.collect(Cypher.mapOf(
        "id", b.property("id"),
        "name", b.property("name"),
        "description", b.property("description")
)).as("singleBenefits"))
```

- Plan과 연결된 모든 SingleBenefit를 **Map 형태로 묶고 리스트로 수집**
- singleBenefits라는 이름으로 리스트 반환
- 결과는 다음과 같이 나옴

```json
{
  "id": "plan-1",
  "name": "Plan A",
  "singleBenefits": [
    { "id": "b1", "name": "혜택1", "description": "..." },
    { "id": "b2", "name": "혜택2", "description": "..." }
  ]
}
```

> **주의! CypherDSL에서 .with() 절에서 바로 DTO로 매핑할 수 없음!!**

## **neo4jTemplate.findAll(statement, params, PlanSummaryDto.class);**

```java
List<PlanSummaryDto> content = neo4jTemplate.findAll(statement, params, 
								PlanSummaryDto.class);
```

- 작성한 쿼리(Statement)를 실행
- params: 바인딩할 파라미터가 들어 있는 Map
- 결과를 PlanSummaryDto로 자동 매핑