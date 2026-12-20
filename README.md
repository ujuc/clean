# Clean Theme

마음에 드는 것이 없어서 하나 만듬


## Using framework

* https://fontawesome.com/
* https://getbootstrap.com/
* [medium-zoom 1.1.0](https://github.com/francoischalifour/medium-zoom) (MIT)

## 본문 이미지 확대

[글 상세 템플릿](templates/article.html)에서 `.article-text` 안에 확대할 이미지가 있을 때만 medium-zoom을 불러온다. 링크나 버튼 안의 이미지와 `.icon` 이미지는 제외한다. 개별 이미지는 `<img data-no-zoom ...>`으로 제외할 수 있다.

화면 여백은 24px, 배경은 검정(불투명도 85%)이다. 다시 클릭하거나 Esc를 누르거나 40px 넘게 스크롤하면 닫힌다.

### medium-zoom 업그레이드

1. [릴리스 노트](https://github.com/francoischalifour/medium-zoom/releases)를 확인하고 임시 디렉터리에서 `npm pack medium-zoom@새버전 --ignore-scripts`로 배포본을 받는다. 새버전은 실제 버전 번호로 바꾼다.
2. 압축을 풀어 `package/dist/medium-zoom.min.js`를 `static/js/medium-zoom-새버전.min.js`로 복사하고, `package/LICENSE`로 [라이선스](static/js/medium-zoom-LICENSE.txt)를 갱신한다. 별도 npm 빌드는 필요 없다.
3. `templates/article.html`의 `script.src`와 이 문서의 버전을 함께 바꾸고 이전 버전 JS 파일을 제거한다.
4. 블로그 루트에서 `uv run cli preview`를 실행한다. 2022년과 2023년 회고에서 HTML과 Markdown 이미지의 확대·닫기를 확인하고, 대상 이미지가 없는 글에서는 JS 요청이 없는지 확인한다.
5. 테마를 먼저 커밋하고 푸시한 뒤 블로그 저장소에서 `clean` 서브모듈 참조를 갱신한다.

## Demo

* [me blog](https://ujuc.github.io)
