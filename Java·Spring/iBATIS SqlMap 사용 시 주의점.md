# iBATIS SqlMap 사용 시 주의점

> 분류: Java·Spring · 최근 갱신: 2026-12-29

## 한 줄 요약
iBATIS 2(SqlMap)에서 `resultClass`가 없는 `<select>`는 항상 null을 돌려주고, Map 파라미터의 키는 대소문자를 구분하며, CDATA 안의 주석은 SQL에 그대로 들어간다.

## 내용
### `resultClass`/`resultMap` 없는 `<select>`는 null
- `<select id="..." parameterClass="Map">`처럼 결과 매핑이 없으면, `SqlExecutor.handleResults`가 시작 부분에서 결과 매핑이 없는 경우 행 읽기를 통째로 건너뛴다. DB에 값이 있어도 `queryForObject`는 null이다.
- 오류가 나지 않아서, 받은 값을 화면에서 쓰지 않는 동안은 아무도 모른다. 단일 값 조회에는 `resultClass="String"`(또는 `int`, `java.lang.Integer`)을 꼭 적는다.

### `resultClass` 자동 매핑은 밑줄 이름을 맞춰 주지 않는다
- `resultClass`에 클래스를 주면 컬럼 이름과 속성 이름이 같을 때만(대소문자는 무시) 값이 들어간다. `USERID` → `userId`는 되지만 `GROUP_ID` → `groupId`는 밑줄 때문에 다른 이름이라 들어가지 않는다.
- 속성이 `int`면 오류 없이 0으로 남는다. 실제 값이 0인 환경에서는 우연히 맞아 드러나지 않고, 0이 아닌 환경에서만 이후 UPDATE가 0건이 되는 식으로 나타난다. 작업 큐라면 상태도 시도 횟수도 바뀌지 않아 같은 작업을 끝없이 다시 집는다.
- 해결은 `GROUP_ID AS groupId`처럼 별칭을 주거나 `resultMap`을 쓰는 것이다. 식별자는 `Integer`로 두면 빠졌을 때 null로 드러난다. 시험 데이터는 0이나 1 같은 기본값이 아닌 번호로 만든다.

### Map 파라미터 키는 대소문자를 구분
- SQL이 `#ITEMID#`를 쓰는데 Java가 `map.put("itemID", ...)`로 넣으면 값이 null로 바인딩된다. UPDATE라면 0건 갱신, SELECT라면 0건 조회이고 역시 오류는 없다.
- 키 이름은 SQL 쪽을 기준으로 맞추거나 상수로 공유한다. 한쪽만 고치면(예: 분기 조건만 고쳐서 실제로 실행되게 만들면) 이번에는 0건 갱신이 조용히 실행된다. 두 문제가 겹쳐 있을 수 있다.
- DB별로 매퍼 파일이 따로 있으면 더 잘 생긴다. Java에서 키 이름(`userId` → `USER_ID`)을 바꾸면서 매퍼 하나에서만 바꾸기를 빠뜨리면, 그 DB를 쓰는 사이트에서만 개수가 0이 되거나 사용자 설정이 무시된다. 조건이 null과 비교되면 거짓이 되므로 결과는 "0건" 또는 "기본값으로 동작"으로 보인다.
- 찾을 때는 Java의 `put("키")`와 매퍼의 `#키#`를 쿼리 id 단위로 기계적으로 대조한다. 변경 전 커밋과 지금 코드에 각각 돌려 새로 생긴 불일치만 고르면 오래된 잡음이 빠진다. 다만 도우미 메소드 안에서 `put`하는 경우는 단순 대조가 놓치므로 오탐인지 직접 확인한다.

### `isEqual`의 비교값이 들어올 수 없는 값이면 블록이 죽는다
- `<isEqual property="userType" compareValue="XX">`처럼 서비스가 넣지 않는 값(예: 서비스는 A·B만 넣음)과 비교하면 그 블록은 누구에게도 붙지 않는다. 오류도 없어서 조건이 꺼진 것을 알아채기 어렵다.
- 이런 방식으로 조건을 일부러 끄는 경우가 있다. 되살릴 때는 그 블록이 쓰는 파라미터 키를 모든 호출부가 넣는지 먼저 대조한다. 꺼져 있는 동안 빠뜨린 호출부는 드러나지 않기 때문이다.

### CDATA 안에 쓴 주석은 SQL 문자열이 된다
- `<![CDATA[ ... ]]>` 안에 XML 주석(`<!-- -->`)을 넣으면 그대로 SQL 문자열에 섞여 DB 문법 오류가 난다. 설명은 `<insert>`·`<select>` 태그 바깥(위)에 XML 주석으로 쓰거나, SQL 주석(`--`, `/* */`)을 쓴다.

### 파라미터 유무에 따른 기본값
- 고정값으로 넣던 컬럼을 파라미터로 바꿀 때 기존 호출처를 모두 고치기 어려우면 `<isNotEmpty property="flag">#flag#</isNotEmpty><isEmpty property="flag">'Y'</isEmpty>`처럼 분기하면 기존 호출은 예전과 같이 동작한다.
- `<isEqual property="flag" compareValue="1">`로 SET 절을 조립하는 쿼리는, 어떤 값에도 맞지 않는 파라미터가 오면 `SET` 뒤가 비어 문법 오류가 난다. 호출 전에 값 범위를 좁힌다.

### IN 절에 긴 목록 넘기기
- `#list[]#` 로 IN 절을 만들 때 Oracle은 한 IN 절에 1000개까지만 허용한다(`ORA-01795`). 목록을 500개 정도로 잘라 여러 번 실행한다.

### 동적 분기마다 결과 열이 다르면 순서에 따라 실패한다(remapResults)
- `resultClass`를 쓰는 `<select>`는 처음 실행한 결과의 열 구성을 기억해 두고 다음 실행에서도 그 매핑을 쓴다(자동 매핑 캐시). `<isEqual>` 등으로 갈래가 나뉘고 갈래마다 SELECT 열이 다르면, 어느 갈래가 먼저 실행됐느냐에 따라 나중 갈래가 "없는 열" 오류로 실패한다.
- 서버를 띄운 뒤 첫 요청 순서에 따라 재현되거나 안 되므로 "가끔 안 된다"로 보이고, 화면이 오류를 console에만 찍으면 버튼이 반응하지 않는 것처럼 보인다.
- 해결은 둘 중 하나: 모든 갈래가 같은 열(이름·개수)을 돌려주게 맞추기(빈 값은 `1 AS thread_no`, `NULL AS parent_id`처럼 채움), 또는 `remapResults="true"`로 매번 열을 다시 읽게 하기(조금 느려짐). 갈래가 언어·상태·DB별로 곱해지면 한 갈래만 고쳐 다른 순서로 같은 오류가 남기 쉬우니 갈래 전부를 대조한다.

## 핵심 코드
### 1) 단일 값 조회의 `resultClass`, 파라미터 유무에 따른 기본값
```xml
<!-- 설명 주석은 태그 바깥에 -->
<select id="getFlag" parameterClass="Map" resultClass="String">
    SELECT flag FROM config_item WHERE item_key = #itemKey#
</select>

<insert id="insertShare" parameterClass="Map">
    INSERT INTO file_share (item_id, seq, shared_yn)
    VALUES (#itemId#, #seq#,
        <isNotEmpty property="sharedYn">#sharedYn#</isNotEmpty>
        <isEmpty property="sharedYn">'Y'</isEmpty>)
</insert>
```

### 2) CDATA 안에서는 SQL 주석만
```xml
<!-- 설명은 여기(태그 바깥)에 XML 주석으로 -->
<select id="getStatus" parameterClass="java.util.Map" resultClass="java.lang.String">
<![CDATA[
    /* CDATA 안에는 SQL 주석만 쓴다 */
    SELECT status FROM orders WHERE order_id = #orderId# AND amount < #limit#
]]>
</select>
```

### 3) Map 키를 상수로 공유하고 0건을 로그로 남기기
```java
private static final String KEY_ORDER_ID = "orderId";   // SQL의 #orderId#와 글자 단위로 같게

Map<String, Object> param = new HashMap<>();
param.put(KEY_ORDER_ID, orderId);
String status = (String) sqlMapClient.queryForObject("getStatus", param);
int updated = sqlMapClient.update("updateStatus", param);
if (updated == 0) {
    log.warn("0 rows updated: {}", param);   // 키 이름 불일치·조건 불일치 의심
}
```

### 4) SET 절 조립과 IN 절 목록
```xml
<update id="updateStatus" parameterClass="java.util.Map">
    UPDATE orders
    <dynamic prepend="SET">
        <isEqual property="mode" compareValue="1" prepend=",">status = 'A'</isEqual>
        <isEqual property="mode" compareValue="2" prepend=",">status = 'B'</isEqual>
    </dynamic>
    WHERE order_id = #orderId#
</update>

<update id="markSent" parameterClass="java.util.Map">
    UPDATE orders SET send_flag = 'Y'
     WHERE order_id IN
    <iterate property="idList" open="(" close=")" conjunction=",">
        #idList[]#
    </iterate>
</update>
```
`mode`가 1·2가 아니면 `SET`이 비어 문법 오류이므로 호출 전에 값 범위를 확인한다.

### 5) IN 절 목록을 잘라 여러 번 실행
```java
// IN 절 분할
for (int i = 0; i < ids.size(); i += 500) {
    map.put("idList", ids.subList(i, Math.min(i + 500, ids.size())));
    dao.update("markSent", map);
}
```

### 6) 갈래마다 결과 열 맞추기(또는 remapResults)
```xml
<!-- 방법 A: remapResults로 매번 열 구성을 다시 읽음 -->
<select id="getComments" parameterClass="Map" resultClass="CommentVO" remapResults="true">
    <isEqual property="state" compareValue="DONE">
        SELECT comment_text, writer_name, 1 AS thread_no, item_id AS parent_id
          FROM done_comments WHERE item_id = #itemId#
    </isEqual>
    <isNotEqual property="state" compareValue="DONE">
        SELECT comment_text, writer_name, thread_no, item_id AS parent_id
          FROM live_comments WHERE item_id = #itemId#
    </isNotEqual>
</select>
<!-- 방법 B: remapResults 없이 쓰려면 모든 갈래(언어별 CASE 갈래 포함)가 같은 열 이름·개수를 돌려주게 맞춘다 -->
```

### 7) 밑줄 컬럼은 별칭으로 속성 이름에 맞추기
```xml
<select id="findReadyJobs" resultClass="JobVO">
    SELECT job_id AS jobId, group_id AS groupId, status
      FROM job_queue
     WHERE status = 'READY'
</select>
```

## 주의할 점
- 위 문제들은 전부 "예외 없이 null 또는 0건"이다. 점검할 때는 쿼리 정의에 `resultClass`가 있는지, SQL의 `#키#`와 Java의 `put` 키가 글자 단위로 같은지 기계적으로 대조한다.
- XML 파싱이 통과했다는 것과 SQL이 DB에서 실행된다는 것은 다르다. 실제 DB에서 돌려보기 전에는 "확인됨"으로 적지 않는다.

## 참고
- iBATIS 2 Data Mapper Developer Guide: Result Maps, Parameter Maps, Dynamic SQL
- Oracle: ORA-01795 maximum number of expressions in a list
