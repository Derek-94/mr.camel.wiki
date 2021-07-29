## Git

- AngularJS Git Commit Message Convention을 사용한다 (조금 간소화시켜서 사용).

    ```
    {type}({scope}): {subject}
    {BLANK LINE}
    {body}
    ```

- type
    - feat - 기능 개발
    - fix - 버그 수정
    - docs - 문서화
    - style - 코드 포메팅, 세미콜론 처리와 같은 스타일 부분
    - refactor - 코드 수정
    - test - 테스트 코드 추가
        - 만약 코드 추가와 테스트 코드 추가가 같이 이뤄지는 경우 feat으로 작성
    - chore - 코드의 변경이 이뤄지지 않는 작업
- scope
    - 코드 작업이 영향을 미치는 모듈, 범위
        - 예시 : article, comment ...
- blank line
    - 커밋 제목과 본문 사이에 공백 한 줄을 추가
    - Git은 이 공백 한 줄로 제목과 본문을 구분함
- body
    - 커밋에 관련된 내용을 입력
- 예제 1

    ```
    feat(article/body): 게시글 본문 컴포넌트 개발

    - 게시글 본문과 관련된 props 처리
    - 게시글 본문 레이아웃 작성
    ```

- 예제 2

    ```
    refactor(article/comment): 게시글 댓글 노출 레이아웃 수정

    - 댓글 노출 레이아웃 수정
    ```
### 예시 이미지

![image](https://user-images.githubusercontent.com/52649378/127495904-bb42762a-47dd-4bc7-b1ce-7bb5d4abb13c.png)