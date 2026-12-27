# PLAYHUB

여러 웹 게임을 한곳에서 실행할 수 있는 개인 게임 허브입니다.

- 배포 주소: https://yuni2013.github.io/playhub/
- 저장소: https://github.com/Yuni2013/playhub
- 메인 파일: `index.html`

## 현재 등록된 게임

| 표시 이름 | 게임 주소 |
|---|---|
| 감자 | https://yuni2013.github.io/potato/ |
| 카메라 게임 | https://yuni2013.github.io/camera/ |
| RUN | https://yuni2013.github.io/run/ |
| Fire | https://yuni2013.github.io/fire/ |
| 버튼을 누르세요! | https://yuni2013.github.io/button/ |
| Rogue | https://yuni2013.github.io/rogue/ |
| Yacht | https://yuni2013.github.io/yacht/ |

## 게임 추가하는 방법

1. `index.html` 파일에서 `<section class="grid" id="game-grid">`를 찾습니다.
2. 그 안에 있는 게임 카드(`<a class="card" ...>`) 하나를 복사합니다.
3. 복사한 카드의 아래 항목을 새 게임에 맞게 수정합니다.
   - `href`: 새 게임의 실제 주소
   - `data-name`: 검색에 사용할 이름과 별칭
   - `GAME 08`: 카드에 표시할 게임 번호
   - `<h3>`: 화면에 표시할 게임 이름
   - `<p class="card-desc">`: 짧은 게임 설명
4. 저장하고 GitHub에 커밋하면 GitHub Pages가 사이트를 업데이트합니다.

예시:

```html
<a class="card" href="https://example.com/game/" target="_blank"
   rel="noopener noreferrer" data-name="새 게임 new game">
  <div class="card-top"><span class="game-no">GAME 08</span></div>
  <div>
    <h3>새 게임</h3>
    <p class="card-desc">새 게임 설명</p>
  </div>
  <div class="card-bottom"><span class="play">PLAY&nbsp; ↗</span></div>
</a>
```

## 게임 이름 변경하기

게임 카드의 `<h3>` 내용을 바꾸면 화면에 표시되는 이름이 바뀝니다. 검색에서도 새 이름으로 찾을 수 있도록 같은 카드의 `data-name` 값도 함께 수정하세요.

## 검색 기능

페이지 아래쪽 JavaScript의 `updateGames()` 함수가 검색을 처리합니다.

- 검색어와 각 카드의 `data-name` 및 카드 텍스트를 비교합니다.
- 일치하는 카드만 표시합니다.
- 결과 개수를 갱신합니다.
- 일치하는 게임이 없으면 안내 문구를 표시합니다.

게임을 추가하거나 이름을 바꿀 때 검색 코드를 수정할 필요는 없습니다. 카드의 `data-name`만 올바르게 작성하면 됩니다.

## 주요 파일

- `index.html`: 페이지 구조, 디자인(CSS), 게임 목록, 검색 기능이 들어 있는 메인 파일.
- `README.md`: 프로젝트 설명과 수정 방법을 정리한 문서.

## 디자인 구성

- 상단 헤더: PLAYHUB 로고, LIBRARY 이동 링크, 검색창
- 메인 배너: 사이트 안내 및 게임 목록 이동
- 게임 라이브러리: 게임 카드 목록
- 반응형 레이아웃: 화면 크기에 따라 카드 열 수 조정
