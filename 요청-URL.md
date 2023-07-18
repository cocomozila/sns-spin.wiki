## 사용자 (Member)
### 회원가입✔️✔️
엔드포인트: POST /api/members/signup

### 로그인✔️✔️
엔드포인트: POST /api/members/login

### 로그아웃✔️✔️
엔드포인트: POST /api/members/logout

### 아이디 찾기✔️✔️
엔드포인트: POST /api/members/find-account

### 비밀번호 찾기✔️✔️
엔드포인트: POST /api/members/find-password

### 프로필 보기
엔드포인트: PUT /api/members/{userId}

### 내 프로필 수정
엔드포인트: PUT /api/members/{userId}/edit

### 비밀번호 수정✔️✔️
엔드포인트: PUT /api/members/change-password

### 사용자 검색
엔드포인트: GET /api/members/search

### 회원탈퇴✔️
엔드포인트: DELETE /api/members/delete-account

## 게시물 (Post)

### 피드 조회 (팔로우한 사용자들의 Post 최신순 조회)
엔드포인트: GET /api/posts/feed

### 피드 새로고침
엔드포인트: GET /api/posts/refresh-feed

### Post 작성✔️✔️
엔드포인트: POST /api/posts/upload

### Post 삭제✔️✔️
엔드포인트: DELETE /api/posts/{postId}

### Post 수정✔️✔️
엔드포인트: PUT /api/posts/{postId}

### Post 좋아요
엔드포인트: POST /api/posts/:postId/like

### Post 좋아요 취소
엔드포인트: DELETE /api/posts/:postId/like

### Post에 사진 첨부
엔드포인트: POST /api/posts/:postId/attach-photo

## 팔로우

### 사용자 팔로우✔️✔️
엔드포인트: POST /api/follows/:userId/follow

### 사용자 팔로우 취소✔️✔️
엔드포인트: DELETE /api/follows/:userId/unfollow

### 팔로워 목록 조회✔️✔️
엔드포인트: GET /api/follows/followers

## 알람

### 팔로우 추가
엔드포인트: POST /api/alarms/follow

### 좋아요 추가
엔드포인트: POST /api/alarms/like

### 팔로우 취소
엔드포인트: DELETE /api/alarms/follow

### 좋아요 취소
엔드포인트: DELETE /api/alarms/like