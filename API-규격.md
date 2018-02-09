# 기본적인 구조
[http://meetup.toast.com/posts/92](http://meetup.toast.com/posts/92) 이걸 참조합시당
1. 앞에 /api/를 붙인다.
2. URI는 소문자를 사용한다.
3. 맨 뒤에는 slash(/)를 붙이지 않는다.

# User

## User information
```
POST   /api/user                          [v]회원가입
GET    /api/user/{user-id}                유저 정보
POST   /api/user/{user-id}                유저 정보 수정
DELETE /api/user/{user-id}                회원 탈퇴
GET    /api/users                         회원 목록
```
## Auth
```
POST   /api/auth/login                    [v]로그인 토큰 발급
POST   /api/user/new-password             [ ]새 비밀번호 발급
```
# Club
```
GET    /api/club/list            [v]모든 동아리 목록 
GET    /api/club/{post-id}       [ ]특정 동아리 정보 가져오기
POST   /api/club                 [ ]동아리 생성
PUT    /api/club/{post-id}       [ ]동아리 정보 수정
DELETE /api/club/{post-id}       [ ]동아리 삭제
```

# Post
```
GET    /api/post                 모든 포스트 읽기 (최근 10개만)
GET    /api/post/{post-id}       특정 포스트 읽기
POST   /api/post                 포스트 생성
PUT    /api/post/{post-id}       포스트 수정
DELETE /api/post/{post-id}       포스트 삭제
```
# Notice
```
GET    /api/notice                   [v]최근 10개 공지사항 읽기
GET    /api/notice/{notice-id}       [v]특정 공지사항 읽기
POST   /api/notice                   [v]공지사항 생성
PUT    /api/notice/{notice-id}       [ ]공지사항 수정
DELETE /api/notice/{notice-id}       [ ]공지사항 삭제
GET    /api/notice/list              [ ]크기와 페이지에 따른 공지사항 목록 읽기
```
# Admin
우선 Flask에 어드민 모듈이 있는지 확인해보고, 있으면 그걸 이용합시다.
굳이 미리 만들 필요는 없는듯