## 1. Query Parameter

`/users?id=123  # 아이디가 123인 사용자를 가져온다.`

그럼 서버로 부터 id 변수를 얻을 수 있다. 이것이 Query String이 동작하는 방식이다.

## 2. Path Variable

`/users/123  # 아이디가 123인 사용자를 가져온다.`

이 경우에, 123 을 서버단에 전달한다. 경로를 변수로서 사용하는 것이다.

## 3. Path Variable과 Query Parameter를 각각 언제 사용해야 하는가?

만약 어떤 resource를 식별하고 싶으면 Path Variable을 사용하고,

정렬이나 필터링을 한다면 Query Parameter를 사용하는 것이 Best Practice이다.

    /users  # 사용자 목록을 가져온다.
    /users?occupation=programer  # 프로그래머인 사용자 목록을 가져온다.
    /users/123  # 아이디가 123인 사용자를 가져온다.

또한, 기본적인 CRUD 기능을 위해서 또 다른 URL이나 query parameter를 정의할 필요는 없다.

대신 원하는 기능에 맞게 HTTP 메소드를 바꾸어야 한다.

    /users [GET] # 사용자 목록을 가져온다.
    /users [POST] # 새로운 사용자를 생성한다.
    /users/123 [PUT] # 사용자를 갱신한다.
    /users/123 [DELETE] # 사용자를 삭제한다.

출처 : https://ryan-han.com/post/translated/pathvariable_queryparam/