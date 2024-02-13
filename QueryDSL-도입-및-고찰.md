# 🤔 QueryDSL
우선 DSL이란 Domain Specific Language의 약자로, 특정 영역에 특화된 언어이다. 즉, `QueryDSL`이란 Query 생성에 특화된 언어이자 프레임워크이다.<br>
위 문장에서 유추할 수 있는 정보는 Query문을 직접 생성할 수 있다는 점이다. 그럼 필요성의 이유를 따져보자.

```java
List<Event> findAllByEventIdListAndUserIdAndGroupId(long userId, long groupId, List<Long> eventIdList);
```
서버 코드 중 Event 도메인을 `eventIdList, userId, groupId`를 통해 조회하는 메서드이다.<br>

```java
List<Event> findAllByEventIdListAndUserIdAndGroupIdAndStatus(long userId, long groupId, List<Long> eventIdList, Status status);
```
조건을 추가해서 삭제되지 않은 `Event`만 조회하고 싶은 경우 위처럼 변경이 가능하다.
<br>
다만 생각해보면 삭제된 `Event`를 조회하는 플로우는 존재하지 않으므로 `Status`는 `ACTIVE` 고정값으로 전달된다.

이제부터 **조건이 추가될 수록** 메서드 길이도 길어지며 전달되는 인자 개수 등 수도 없이 복잡해질 수 있다.<br>
필요한 데이터만 불러오려면 검색 조건이 포함된 Query문을 직접 만들어서 조회하는 `JPQL`의 선택지가 있다.

```java
@Query("SELECT e FROM Event e " +
        "WHERE e.group.id = :groupId " +
        "AND e.user.id = :userId " +
        "AND e.id IN (:eventIdList) " +
        "AND e.status = 'ACTIVE'")
List<Event> findAllByEventIdList(@Param("groupId") long groupId, @Param("eventIdList") List<Long> eventIdList);
```
`JPA`에서 지원하는 `JPQL` 사용 시, 직접 Query문을 만들어서 조건을 통해 조회가 가능해진다.<br>
하지만, 해당 Query문은 문자열에 불과하다. 즉 Query문의 문법 오류를 파악하지 못 하며 직접적인 메서드 호출 시 문법 오류를 파악할 수 있으며,<br>
`@Query` 어노테이션을 활용해도 프로그램을 시작해야 문법적인 오류를 확인 가능하다는 단점이 존재한다.