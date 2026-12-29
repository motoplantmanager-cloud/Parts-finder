# 모토플랜트 파츠 파인더 (parts.motoissue.shop)

`https://parts.motoissue.shop/` 는 이제 **모토이슈샵(자사몰) 1클릭 장바구니 버전** `https://motoissue.shop/parts.html` 으로 자동 이동합니다.

- `index.html` — 즉시 리다이렉트 페이지 (`meta refresh` + `window.location.replace` + 버튼 링크)
- `_backup_ss_index_1229.html` — 2026-12-29 이전 스마트스토어 체크리스트 버전 index.html 백업
- `data.js`, `tires.js`, `assets/` — 이전 공개 웹 버전 자산(보존)
- `CNAME` — `parts.motoissue.shop` · `.nojekyll` 유지

## 링크 동작 (2026-12-29부터)
- `https://parts.motoissue.shop/` → `https://motoissue.shop/parts.html` 자동 이동 (자사몰 `/exec/front/order/basket/` 1클릭 담기)
