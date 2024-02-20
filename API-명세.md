# Webtoon APIs
#### GET - /api/webtoon
+ 웹툰 탭의 메인페이지
+ 웹툰 인기순
+ parameters
    + pno : 가져올 데이터의 페이지 번호
    + count : 메인페이지에 담길(한 페이지의)데이터 갯수
#### GET - /api/webtoon/{webtoon-id}
+ 웹툰의 상세 조회 페이지
+ 관련 리뷰, 관련 서재 포함
+ path variables
    + webtoon-id : 상세 조회할 웹툰의 아이디
+ parameters
    + pno : 가져올 리뷰 또는 서재 데이터의 페이지 번호
    + count : 가져올 리뷰 또는 서재 데이터의 갯수
#### GET - /api/webtoon/all
+ 웹툰 리스트 모두 보기 페이지
+ 웹툰 제목순
+ parameters
    + pno : 가져올 데이터의 페이지 번호
    + count : 가져올 데이터의 갯수
#### GET - /api/webtoon/all/{genre}
+ 웹툰 장르별 리스트 보기 페이지
+ 웹툰 제목순
+ path variables
    + genre : 조회할 장르명 텍스트로
+ parameters
    + pno : 가져올 데이터의 페이지 번호
    + count : 가져올 데이터의 갯수
#### GET - /api/webtoon/tag-search/{tag-id}
+ 웹툰 태그별 보기 페이지
+ 웹툰 제목순
+ path variables
    + tag-id : 조회할 태그의 아이디(식별자) 값
+ parameters
    + pno : 가져올 데이터의 페이지 번호
    + count : 가져올 데이터의 갯수
#### GET - /api/webtoon/{webtoon-id}/like
+ 웹툰에 좋아요가 눌렸는지 확인
+ path variables
     + webtoon-id : 좋아요가 눌린 웹툰의 아이디(식별자) 값
#### POST - /api/webtoon/{webtoon-id}/like
+ 웹툰에 좋아요 누르기
+ path variables
     + webtoon-id : 좋아요가 눌린 웹툰의 아이디(식별자) 값
#### DELETE - /api/webtoon/{webtoon-id}/like
+ 웹툰에 좋아요 취소
+ path variables
     + webtoon-id : 좋아요를 취소할 웹툰의 아이디(식별자) 값
<br/>
<br/>
<br/>
<br/>

# Review APIs
#### GET - /api/reivew/{webtoon-id}
+ 특정웹툰에 달린 리뷰 전체 조회
+ path variables
     + webtoon-id : 조회할 리뷰들이 달린 웹툰의 아이디(식별자) 값
+ parameters
     + pno : 가져올 데이터의 페이지 번호
         + count : 가져올 데이터의 갯수
#### POST - /api/review/{webtoon-id}
+ 리뷰 작성
+ path variables
     + webtoon-id : 리뷰가 작성된 웹툰의 아이디(식별자) 값
+ request body
     + title : 리뷰 제목
     + content : 리뷰 내용
     + drawingScore : 작화 평점
     + storyScore : 스토리 평점
     + directingScore : 연출 평점
#### DELETE - /api/review/{review-id}
+ 리뷰 삭제
+ path variable
     + review-id : 삭제할 리뷰 아이디(식별자) 값
### PATCH - /api/review/{review-id}
+ 리뷰 수정
+ path variable
     + review-id : 수정할 리뷰의 아이디(식별자) 값
+ request body
     + title : 리뷰 제목
     + content : 리뷰 내용
     + drawingScore : 작화 평점
     + storyScore : 스토리 평점
     + directingScore : 연출 평점
#### 
<br/>
<br/>
<br/>
<br/>

# Library APIs
<br/>
<br/>
<br/>
<br/>

# Chatting APIs
<br/>
<br/>
<br/>
<br/>