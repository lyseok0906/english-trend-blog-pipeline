# 칼 글(WP 207, knife-on-a-plane-tsa) 표 세로형 재구성안 (2026-12-04, 아직 게시 반영 전)

상태: 비공개 미리보기만 확인함(브라우저에서 DOM 교체, 저장·게시 없음). 사용자 확인 후 WP 207 본문에 반영.

## 변경 내용
- 가로 5열 표 1개(Page / TSA: carry-on bags / TSA: checked bags / What the page adds / Page date) → 세로형 표 1개. 페이지별로 제목 행(예: Knives) 아래에 4개 항목 행(항목명 | 값).
- 셀 문장·날짜·인용 따옴표는 원문 그대로. 원래 머리글 "Page"는 제목 행이 대신하므로 사라지고, 나머지 34개 셀 텍스트는 모두 그대로 유지(검증함).
- 표 앞 제목 "The six pages in one table"(앵커 `the-six-pages-in-one-table`)과 표 밖 본문·도식·alt는 변경 없음. 표가 하나로 유지되므로 제목도 그대로 정확함.
- 320px 미리보기: 가로 스크롤 없음(표 폭 260/260).

## 함께 필요한 공통 CSS 한 줄 묶음(스니펫 "Stateside - table readability"에 추가 예정)
```css
.wp-block-post-content .wp-block-table.ss-stacked tbody th{font-weight:500;text-align:left;vertical-align:top;color:#4a5558;width:34%}
.wp-block-post-content .wp-block-table.ss-stacked tbody th[colspan]{background:#F1F6F6;color:#1f3d40;font-weight:600;border-bottom:2px solid #2F5D62;width:auto}
```
공개 59페이지 확인 결과 6개 글(tsa-holiday-food-carry-on, usps-redelivery-how-it-works, usps-refund-how-it-works, usps-tracking-status-what-it-means, usps-holiday-shipping-deadlines-2026, first-day-of-winter-2026)이 표 본문에 `th`(행 머리글)를 쓰므로, 영향을 주지 않도록 규칙을 `ss-stacked` 클래스가 붙은 표에만 적용한다. 표 블록에 `"className":"ss-stacked"`를 추가하고 figure 클래스를 `wp-block-table ss-stacked`로 한다.

## 반영할 표 블록 마크업(원문 raw 기준, 직선 따옴표)
```html
<!-- wp:table {"className":"ss-stacked","hasFixedLayout":false,"style":{"typography":{"fontSize":"clamp(11px, 3.2vw, 18px)"}}} -->
<figure style="font-size:clamp(11px, 3.2vw, 18px)" class="wp-block-table ss-stacked"><table><tbody><tr><th colspan="2">Knives</th></tr><tr><th scope="row">TSA: carry-on bags</th><td>No</td></tr><tr><th scope="row">TSA: checked bags</th><td>Yes</td></tr><tr><th scope="row">What the page adds</th><td>Exception as written: "rounded-blades, blunt edges without serration/teeth such as butter knives, or plastic cutlery"; sharp objects in checked bags should be sheathed or securely wrapped</td></tr><tr><th scope="row">Page date</th><td>September 14, 2023</td></tr><tr><th colspan="2">Pocket Knife</th></tr><tr><th scope="row">TSA: carry-on bags</th><td>No</td></tr><tr><th scope="row">TSA: checked bags</th><td>Yes</td></tr><tr><th scope="row">What the page adds</th><td>In general, sharp objects are prohibited in carry-on baggage; pack them in checked baggage</td></tr><tr><th scope="row">Page date</th><td>June 12, 2017</td></tr><tr><th colspan="2">Swiss Army Knife</th></tr><tr><th scope="row">TSA: carry-on bags</th><td>No</td></tr><tr><th scope="row">TSA: checked bags</th><td>Yes</td></tr><tr><th scope="row">What the page adds</th><td>Except for plastic or round-bladed butter knives; sharp objects in checked bags should be sheathed or securely wrapped</td></tr><tr><th scope="row">Page date</th><td>August 22, 2017</td></tr><tr><th colspan="2">Utility Knives/Knife</th></tr><tr><th scope="row">TSA: carry-on bags</th><td>No</td></tr><tr><th scope="row">TSA: checked bags</th><td>Yes</td></tr><tr><th scope="row">What the page adds</th><td>Required to be placed in checked bags with or without blades; sharp objects in checked bags should be sheathed or securely wrapped</td></tr><tr><th scope="row">Page date</th><td>May 3, 2023</td></tr><tr><th colspan="2">Meat Cleavers</th></tr><tr><th scope="row">TSA: carry-on bags</th><td>No</td></tr><tr><th scope="row">TSA: checked bags</th><td>Yes</td></tr><tr><th scope="row">What the page adds</th><td>Sharp objects in checked bags should be sheathed or securely wrapped</td></tr><tr><th scope="row">Page date</th><td>May 4, 2017</td></tr><tr><th colspan="2">Utensils</th></tr><tr><th scope="row">TSA: carry-on bags</th><td>Yes (header, for utensils as a category)</td></tr><tr><th scope="row">TSA: checked bags</th><td>Yes (header, for utensils as a category)</td></tr><tr><th scope="row">What the page adds</th><td>The text says knives, except for plastic or round-bladed butter knives, are not allowed in carry-on bags</td></tr><tr><th scope="row">Page date</th><td>May 23, 2017</td></tr></tbody></table></figure>
<!-- /wp:table -->
```

## 롤백
- 반영 직전 WP 207의 개정 이력 260번(2026-12-03 19:39:55, 현재 공개 내용과 동일)이 복원 기준. 반영 후 문제가 있으면 이 개정으로 복원하거나 위 원문 표로 되돌린 뒤 LiteSpeed 캐시를 비운다.
- 반영 후 확인: 로그아웃 상태 320/375/PC, 표 셀 텍스트 34개 일치, 가로 넘침 없음, 에디터에서 블록 오류 없음.
