## 문제점
로컬에서 잘 돌아가던 mapbox가 배포한 뒤에 로딩이 안되는 문제 발생!
## 원인
배포시 babel을 이용하여 번들링 하는 경우에 문제가 발생 할 수 있다고 [mapbox 안내문서](https://docs.mapbox.com/mapbox-gl-js/guides/install/#transpiling)에 나와있다.
## 해결방법
안내 문서에 쓰여있는 해결 방법은 총 세가지이며 우리는 첫 번째 방식으로 문제를 해결 하였다. (나머지 해결 방식은 위의 링크를 확인 하세요)

`>0.2%, not dead, not ie 11, not chrome < 51, not safari < 10`
### OR
`defaults, not ie 11`

두가지중 하나로 browserlist를 제한하는 것을
`package.json`파일 혹은 `.browserslistrc` 파일에 추가하면 된다.

