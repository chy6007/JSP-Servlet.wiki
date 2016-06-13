#목표
연관어를 입력할 수 있는 페이지를 만들고 입력된 연관어를 DB 테이블에 등록한다. 등록 시 JDBC Transaction을 적용 한다.

#시나리오
1. 사용자가 브라우저에 http://localhost:8080/JSP-Servlet/register/associated-word.jsp 를 입력 한다. 
2. 서버는 이름 하나와 연관어 두개를 입력 받을 수 있는 웹 페이지를 보여 준다.
3. 사용자는 이름을 'Robert C. Martin'을 입력 하고 연관어 두개에 각각 'Clean Code', 'SOLID'를 입력 하고 '제출' 버튼을 누른다. 
4. 서버는 입력된 값을 person_associcate_word 테이블에 삽입 하고, 성공적으로 처리되었다면 '정상 처리되었습니다'라는 화면을 보여 준다.

#시스템 요구 사항
- 작업 중 오류 발생시 작업 중이었던 DB 작업은 취소(Rollback) 되어야 한다.

