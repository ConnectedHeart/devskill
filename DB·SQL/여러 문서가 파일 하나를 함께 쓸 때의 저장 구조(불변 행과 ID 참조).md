# 여러 문서가 파일 하나를 함께 쓸 때의 저장 구조(불변 행과 ID 참조)

> 분류: DB·SQL · 최근 갱신: 2026-12-24

## 한 줄 요약
문서가 복사되어도 파일은 하나만 둘 때, 파일 정보 행을 문서 상태에 따라 옮기면 나중 문서에서 파일이 사라진다. 파일 행은 옮기지도 고치지도 않고, 문서는 파일 ID만 갖게 한다.

## 내용
### 문제가 생기는 구조
- 진행 중 테이블과 완료 테이블이 나뉘어 있고, 완료할 때 파일 행을 진행 쪽에서 완료 쪽으로 옮긴다(INSERT 후 DELETE).
- 문서를 복사하면 파일 ID는 그대로 복사되지만 파일 행은 하나뿐이다.
- 먼저 완료된 문서가 행을 가져가고, 나중에 완료되는 문서는 행을 찾지 못한다. 오류로 막지 않으면 파일만 빠진 채 정상 완료로 보인다.

### 두 가지 해결 방법

| 방법 | 장점 | 단점 |
|---|---|---|
| 문서를 복사할 때마다 파일 행도 복사(경로는 같은 파일) | 기존 구조를 유지 | 복사 흐름이 하나 늘 때마다 빠뜨릴 수 있음 |
| 파일 전용 테이블 + ID 참조 | 복사·이동 코드가 필요 없음 | 권한, 정리, ID 위조 검사를 새로 정해야 함 |

### ID 참조 방식의 규칙
1. 파일 행은 문서가 진행 중이든 완료됐든 같은 자리에 둔다.
2. 저장한 파일은 고치지 않는다. 바꾸면 새 ID로 추가하고 그 문서의 참조만 바꾼다. 다른 문서는 영향을 받지 않는다.
3. ID는 UUID로 만든다. 조직마다 따로 매기는 번호는 조직을 넘어 전달될 때 겹칠 수 있다.
4. 내려받기 권한은 파일을 처음 올린 문서가 아니라 **지금 보고 있는 문서**로 판정한다. 그 문서가 정말 그 파일 ID를 갖고 있는지도 확인한다.
5. 문서를 지우면 참조만 없앤다. 파일은 참조가 하나도 없을 때 별도 작업으로 정리한다.

### 저장할 때의 검사
- 요청에 담긴 파일 ID를 그대로 믿으면 남의 파일을 붙일 수 있다. 본인이 올린 파일이거나, DB에 저장된 원본 문서가 이미 참조하는 파일일 때만 허용한다. 원본 문서 번호도 요청 값이 아니라 DB 값을 쓴다.
- 바뀐 항목만 검사한다. 전부 검사하면 규칙이 생기기 전의 옛 데이터 때문에 정상 처리가 막힌다.
- 여러 건을 저장할 때는 모두 검사한 뒤 저장을 시작한다. 저장 도중의 거부는 예외로 던진다. 실패 값을 돌려주고 정상 종료하면 트랜잭션이 커밋되어 앞서 저장한 값이 남는다.

## 핵심 코드
### 1) 테이블과 참조
```sql
CREATE TABLE file_body (
  file_id      CHAR(32)     NOT NULL PRIMARY KEY,  -- UUID에서 '-'를 뺀 값
  file_name    VARCHAR(255) NOT NULL,              -- 내려받을 때 쓸 원래 이름
  file_path    VARCHAR(500) NOT NULL,
  uploader_id  VARCHAR(50)  NOT NULL,
  created_date DATETIME     NOT NULL
);
-- 문서는 ID만 가진다. 문서를 복사하면 이 값만 복사된다.
ALTER TABLE document_item ADD COLUMN file_id CHAR(32) NULL;
CREATE INDEX ix_document_item_file ON document_item (file_id);  -- 정리 작업의 참조 확인용
```

### 2) 모두 검사한 뒤 저장하고, 거부는 예외로
```java
@Transactional(rollbackFor = Exception.class)
public void saveItems(String docId, List<Item> items, String userId) throws Exception {
    Map<String, Item> saved = findSavedItems(docId);
    for (Item item : items) {                       // 1) 저장 전에 모두 검사
        if (isChanged(item, saved) && !canUseFile(docId, item.getFileId(), userId)) {
            throw new IllegalStateException("file not allowed");
        }
    }
    for (Item item : items) {                       // 2) 저장. return false 대신 예외를 던져야 롤백된다
        itemDao.save(docId, item);
    }
}
```

### 3) 참조 없는 파일 정리: 한 건씩 잠그고 다시 확인
```java
for (String fileId : fileDao.findOldUnreferencedIds(30)) {     // 올린 지 30일이 지난 후보
    transactionTemplate.execute(status -> {                    // 건마다 트랜잭션을 따로 연다
        fileDao.lockById(fileId);                              // SELECT ... FOR UPDATE
        if (fileDao.countReferences(fileId) == 0) {            // 잠근 뒤 다시 확인
            if (deleteMode) fileDao.deleteById(fileId);
            else log.info("unused file: {}", fileId);          // 처음에는 기록만 한다
        }
        return null;
    });
}
```

### 4) 문서를 뒤지지 않고 지우기: 사용 표시
작성 창을 저장하지 않고 닫을 때 바로 지우고 싶다면, 참조를 세는 대신 "한 번이라도 저장됐는지"만 기록한다. 문서가 많아져도 느려지지 않고, 판단이 틀려도 파일이 남는 쪽으로만 틀린다.
```sql
ALTER TABLE file_body ADD COLUMN used_flag CHAR(1) NULL;  -- 올릴 때 'N', 저장되면 'Y'(되돌리지 않음)

-- 문서를 저장하는 트랜잭션 안에서. 0건이면 이미 지워진 파일인지 확인하고 저장을 거부한다
UPDATE file_body SET used_flag = 'Y' WHERE file_id = ? AND (used_flag IS NULL OR used_flag <> 'Y');

-- 창을 닫을 때. 조건을 DELETE에 넣어 확인과 삭제 사이의 틈을 없앤다. 1건 지워졌을 때만 실제 파일도 지운다
DELETE FROM file_body WHERE file_id = ? AND uploader_id = ? AND used_flag = 'N';
```
```javascript
// 창이 닫히는 중에는 동기 요청이 막히므로 sendBeacon을 쓴다
window.addEventListener("pagehide", function () {
    if (!saved && newFileIds.length) {
        navigator.sendBeacon("/api/files/discard", new URLSearchParams({ ids: newFileIds.join(",") }));
    }
});
```

## 주의할 점
- 사용 표시 방식은 저장됐다가 문서에서 빠진 파일, 브라우저가 강제 종료된 창의 파일을 지우지 못한다. 용량보다 오삭제가 더 큰 문제일 때 고른다. 표시 열을 추가하기 전의 행은 비워 두고 지우지 않는다.
- 정리 작업의 잠금이 효과가 있으려면, 참조를 저장하는 쪽도 같은 파일 행을 먼저 잠가야 한다. 한쪽만 잠그면 확인과 삭제 사이에 참조가 생길 수 있다.
- 정리 작업은 마지막에 켠다. 참조를 저장하는 곳이 하나라도 빠져 있으면 쓰고 있는 파일을 지운다. 처음에는 대상만 기록하고 건수와 걸린 시간을 확인한다.
- 공용 내려받기 주소가 따로 있으면 그쪽에서 이 파일들을 거부해야 한다. 그러지 않으면 교체하거나 취소한 파일도 경로만 알면 받을 수 있다.
- 파일을 지우는 코드가 저장된 경로를 그대로 지우는지 확인한다. 여러 문서가 같은 경로를 쓰면 한 문서의 삭제가 다른 문서의 파일을 없앤다.
- 구조를 바꾸기 전에 만든 데이터를 변환할지, 옛 ID도 계속 읽을지 먼저 정한다.
