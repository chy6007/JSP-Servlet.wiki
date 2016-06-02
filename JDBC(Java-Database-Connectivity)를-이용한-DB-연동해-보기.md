# 목표
PersonAssocicateWordService 클래스의 연관어 부분을 DB에서 조회 하는 것으로 변경 한다.

```java
String[] associatedWord = {"카네기 메론 대학교", "썬 마이크로 시스템", "Java", "Coffee", "Google"};
```

# 제약 조건
- JDBC를 사용
- SQLite(https://www.sqlite.org/) 사용
- DB 테이블은 하나만 생성
 - 테이블명 
    - person_associcate_word
 - 컬럼
    - name, word
 - 테이블 데이터 샘플

name | word 
--- | ---
yoo | java
yoo | python
yoo | design pattern
yoo | spring 
yoo | javascript

