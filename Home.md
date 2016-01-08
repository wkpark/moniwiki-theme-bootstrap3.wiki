모니위키용 부트스트랩 3 테마
==========================

최종 목표
--------
* 모니위키 랜더링 코드 분리

현재 목표
--------
* 모니위키 CSS 작업 단순화
* 모니위키 테마 작업을 좀 더 쉽게 하기 위해서
* 현재 모니위키 랜더링

왜 부트스트랩3인가
----------------
부트스트랩4가 아닌 부트스트랩3를 선택한 이유는 부트스트랩3는 현재 가장 안정적인 버전이기 때문입니다.

작업 내용
--------
* 현재 가장 완성도가 높은 paper 테마 + 리그베다위키 테마를 바탕으로 작업
* 리그베다위키 지협적인 코드를 모두 분리.
* 가장 최신의 CSS를 모니위키 코드에 반영하기 쉽도록 개편

작업 진도
--------
* 예전 CSS 코드를 `less/moniwiki.less`로 lesstify
* 정리되지 않은 legacy CSS코드는 `compat.css`로 옮기고, 천천히 `less/moniwiki.less` 옮김
* 색상 등등에 대한 테마가 가능한 코드는 `less/moniwiki-theme.less`로 분리
* 색상 코드는 `less/moniwiki-vars.less`로

테마 옵션
--------
`theme.php`에 정의되어 있는 테마 변수. 재정의 하려고 하면 `theme.php`를 직접 고치거나 `local.php`를 만들어서 재정의.
* `$_use_sidebar`: 사이드바 사용 여부 (기본값 1)
* `$_use_sharebuttons`: 트위터, 페이스북, pinterest 쉐어 아이콘 (기본값 1)
* `$_use_scrollbuttons`: 우하단 스크롤버튼 켜기 (기본값 1)
* `icon.php`: 아이콘 재정의 (모든 기본 아이콘을 `glyphicon`으로 바꾼 샘플 파일 `icon.php.sample` 참조)
  * `theme.php`에는 `create` 및 `attach` 아이콘만 재정의되어 있음.

기타 모니위키 관련
----------------
부트스트랩 테마는 테마 타입이 `$_newtheme=2`로 정의되어 있습니다.
* `$_newtheme` 값이 지정되지 않은 오래된 테마
* `$_newtheme=1`로 지정된 대부분의 테마
* `$_newtheme=2`로 지정된 테마는 HTML의 `<head>`를 모두 제어가 가능한 저수준의 테마.
  * `send_header()`를 통해서 기본 HTTP 헤더 및 `<head>` 값을 뿌려준다.
  * `$_newtheme=2`인 경우에는 `<head>`값을 뿌려주는 대신에 `$formatter->head_html` 값에 `<head>`값이 세팅이 된다.
  * `header.php`에서 `$formatter->head_html`값을 사용한다.
  * 모니위키 1.2.6 개발판 버전부터는 `$formatter->head_html` 및 `$formatter->css_html`도 함께 세팅이 된다.