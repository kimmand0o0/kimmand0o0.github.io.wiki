## _[million.js](https://million.dev/)를 이용해 React의 랜더링 속도를 향상시킵니다._

> 프로스페이스에서 속도와 성능 최적화가 중요한 이유는?

프로스페이스는 많은 탭과 앱을 통합하는 게 목적입니다.<br/>
때문에 빠른 이동과 반응이 중요하며, 성능 최적화라는 중요한 키워드를 가지고 있습니다.

million.js는 React Component를 HOC([Higher Order Component](https://ko.legacy.reactjs.org/docs/higher-order-components.html))로 감싸는 것만으로 렌더링 속도를 최대 70% 향상시키는 virtual DOM 라이브러리 입니다. <br/>
[(렌더링 속도 벤치마크 : krausest/js-framework-benchmark)](https://krausest.github.io/js-framework-benchmark/2023/table_chrome_112.0.5615.49.html)

### _프로스페이스 앱 실행 시 속도 개선_

컴포넌트의 렌더링이 적게는 45%에서 최대 100%까지 빨라진 것을 볼 수 있습니다.

![](https://velog.velcdn.com/images/maeran_dev_u/post/6cc07ad6-73c8-4895-ba47-61cf80f538c5/image.png)

million.js에서는 Spread attribute를 지원하지 않아 경고 문구가 포함 되었습니다. [(공식문서)](https://million.dev/docs/manual-mode/block.en-US#spread-attributeschildren)

### _앱 내에서는 실제로 얼마나 차이가 날까?_

프로스페이스 앱을 이용하여 같은 페이지를 랜더링 해보았습니다.

million.js는 [reconciliation](https://ko.legacy.reactjs.org/docs/reconciliation.html)을 사용하지 않기 때문에 node 개수에 영향을 받지 않고 변경된 부분만 DOM 업데이트를 진행합니다.

때문에 같은 조건에서 시작한 랜더링일 경우 완료 속도가 65% 가량 감소한 것을 확인할 수 있습니다.

| **without millon** | <img style='width:400px' src='https://velog.velcdn.com/images/maeran_dev_u/post/964acffd-1f5c-4ae7-8d1e-d3195aac441a/image.png' alt='millon 사용 전'> |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **with millon**    | <img style='width:400px' src='https://velog.velcdn.com/images/maeran_dev_u/post/748b1d83-a548-4b9a-a5d9-fb1e5573bdc1/image.png' alt='millon 사용 후'> |

### _문제는 없었을까?_

millon.js가 자동으로 제공하는 `<slot/>` 때문에 이벤트 버블링의 순서가 꼬이는 문제가 발생하였습니다. [(이슈 링크)](https://github.com/dev-jakga/prospace-desktop/pull/4)<br/>
onMouseDown() 메서드를 이용해 버블링을 막아주어 일시적으로 해결하고, millon.js가 v3.0.0 버전에서 slot을 삭제하며 해결 될 것으로 확인 되었습니다.
