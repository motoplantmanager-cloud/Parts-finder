# 모토플랜트 파츠 파인더

혼다·야마하 8개 기종(23개 세대)의 순정 부품과 타이어 규격을 **기종 → 세대/연식 → 분류 → 도면(부품 전개도) → 품목** 순으로 찾아, **스마트스토어 상품 페이지로 바로 장바구니 담기**까지 이어 주는 정적 웹페이지입니다.

- 배포 주소: https://parts.motoissue.shop/ (저장소: https://github.com/motoplantmanager-cloud/Parts-finder)
- 811개 품번 → 스마트스토어 상품 링크 (`data.js`의 `storeByPn`)
- `타이어` 탭 v2: 23개 세대 순정 규격 + 스마트스토어 판매 타이어 29종 매칭 (`tires.js`의 `FORZA_TIRES`)
- 외부 서버·API 없이 정적 파일만으로 동작합니다 (GitHub Pages 그대로 배포 가능)

## 구성

| 경로 | 내용 |
| --- | --- |
| `index.html` | 화면·스타일·스크립트 전부 (단일 파일) |
| `data.js` | 부품 카탈로그 데이터 (`window.FORZA_DATA`) |
| `tires.js` | 타이어 탭 데이터 — 세대별 순정 규격·판매 타이어 매칭 (`window.FORZA_TIRES`) |
| `CNAME` | GitHub Pages 커스텀 도메인 (`parts.motoissue.shop`) |
| `assets/models/` | 기종 대표 실사 사진 8종 |
| `assets/sprites/` | 도면 스프라이트·스마트스토어 상품 썸네일 스프라이트 |
| `assets/fiche/` | 포르자 350 도면 이미지 |
| `.nojekyll` | GitHub Pages의 Jekyll 처리 건너뛰기 |

## 링크 동작

- `스마트스토어 장바구니 담기 →`, `스마트스토어 상품 보기 →`, 상품 썸네일 → 각 상품의 `https://smartstore.naver.com/motoplant/products/{id}` (새 탭, `target="_blank" rel="noopener"`)
- `네이버 장바구니에서 주문하기 →` → `https://shopping.naver.com/cart` (새 탭)
- 담은 부품(체크리스트)은 브라우저 `localStorage`(`mf_pick:*`, `mf_done:*`)에만 저장됩니다.

## 배포

이 폴더는 `main` 브랜치로 `git init` 되어 있고, 원격 `origin`이 `https://github.com/motoplantmanager-cloud/Parts-finder.git`로 설정되어 있습니다.
2026-12-22 `main` 브랜치 푸시 완료. GitHub 저장소 **Settings → Pages → Build and deployment → Source: `Deploy from a branch` → Branch: `main` / `/ (root)` → Save**만 켜면 사이트가 열립니다.

```bash
# 이후 수정 시
git add -A && git commit -m "..." && git push
```
