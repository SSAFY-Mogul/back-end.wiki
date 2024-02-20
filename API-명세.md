# Webtoon APIs
+ GET - /api/webtoon
    + 웹툰 탭의 메인페이지
    + 웹툰 인기순
    + parameters
        + pno : 가져올 데이터의 페이지 번호
        + count : 메인페이지에 담길(한 페이지의)데이터 갯수
+ GET - /api/webtoon/{webtoon-id}
    + 웹툰의 상세 조회 페이지
    + 관련 리뷰, 관련 서재 포함
    + path variables
        + webtoon-id : 상세 조회할 웹툰의 아이디
    + parameters
        + pno : 가져올 리뷰 또는 서재 데이터의 페이지 번호
        + count : 가져올 리뷰 또는 서재 데이터의 갯수
+ GET - /api/webtoon/all
    + 웹툰 리스트 모두 보기 페이지
    + 웹툰 제목순
    + parameters
        + pno : 가져올 데이터의 페이지 번호
        + count : 가져올 데이터의 갯수
+ GET - /api/webtoon/all/{genre}
    + 웹툰 장르별 리스트 보기 페이지
    + 웹툰 제목순
    + path variables
        + genre : 조회할 장르명 텍스트로
    + parameters
        + pno : 가져올 데이터의 페이지 번호
        + count : 가져올 데이터의 갯수
+ GET - /api/webtoon/tag-search/{tag-id}
    + 웹툰 태그별 보기 페이지
    + 웹툰 제목순
    + path variables
         + tag-id : 조회할 태그의 아이디(식별자) 값
    + parameters
        + pno : 가져올 데이터의 페이지 번호
        + count : 가져올 데이터의 갯수
+ GET - /api/webtoon/{webtoon-id}/like
    + 웹툰에 좋아요가 눌렸는지 확인
    + path variables
         + webtoon-id : 좋아요가 눌린 웹툰의 아이디(식별자) 값
+ POST - /api/webtoon/{webtoon-id}/like
    + 웹툰에 좋아요 누르기
    + path variables
         + webtoon-id : 좋아요가 눌린 웹툰의 아이디(식별자) 값
+ DELETE - /api/webtoon/{webtoon-id}/like
    + 웹툰에 좋아요 취소
    + path variables
         + webtoon-id : 좋아요를 취소할 웹툰의 아이디(식별자) 값

# Review APIs
# Library APIs
# Chatting APIs