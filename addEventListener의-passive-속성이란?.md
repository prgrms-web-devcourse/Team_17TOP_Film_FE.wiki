## 만나게 된 문제

![Untitled](https://user-images.githubusercontent.com/70435257/145057659-0282eb83-d24d-4da5-9883-44fec8add82c.png)

모달컴포넌트를 만들던 도중 위와 같은 에러에 직면하게 되었다.

해석을 해보자면 이벤트가 passive로서 다뤄지기때문에 preventDefault를 할 수 없다는 뜻이다.  

## addEventListener의 속성

addEventListener는 대상에 지정한 이벤트가 들어올 경우 호출할 함수를 등록하는 메서드이다.

addEventListener에서는 세번쨰 인자를 넣어줄 수 있는데 EventListenerOptions를 설정할 수 있다.

이때 EventListerOptions의 속성 중하나가 passive이다.

## 화면을 그리는 과정을 알아보자

화면은 DOM과 CSSOM, render Tree를 거쳐 layout, paint를 한 다음 composite를 수행하게 된다. 

`컴포지터 스레드`는 넘겨받은 layout tree에 따라 composite를 수행하여 실제로 화면에 그리게 된다.

위의 렌더링 파이프라인 중 paint까지는 메인 스레드에서 처리하고 commposite는 `컴포지터 스레드`에서 처리하게 된다.

`만약 레이아웃이나 페인트에 영향을 주지 않는 경우` reflow, repaint 모두 발생하지 않고 composite작업만 수행하면 되는데 이때엔 컴포지터 스레드가 메인 스레드의 처리를 기다리지 않고 바로 처리할 수 있기 때문에 성능이 매우 좋다.

js에서 메인 스레드에 이벤트를 넘기고 렌더링 파이프라인에 따라 layout, paint를 거쳐 composite를 하는것이 원래의 동작이다.

## 그래서 passive: true는 뭘까?

passive: ture의 진정한 의미는 이벤트를 받는 컴포지터 스레드에 해당 이벤트가 메인 스레드의 처리를 기다리지 않고 바로 composite를 수행해도 된다는 힌트를 주는것이다. 

즉, 컴포지터 스레드는 원래의 동작대로 이벤트를 메인 스레드에 넘기기는 하지만 처리를 기다리지 않고 바로 composite를 수행한다. ( 스크롤 이벤트를 받아 새 프레임을 바로 합성할 수 있다는 것이다.)

## 에러가 나는 이유

따라서 에러가 나는 이유는 무엇일까?

passive: true일 경우 컴포지터 스레드가 메인 스레드의 처리를 기다리지 않고 바로 합성해야 하지만, e.preventDefault()는 스크롤을 막고 메인 스레드에서 처리를 해야 하는 메서드이기 때문이다. 

때문에 preventDefault를 할 수 없다는 에러가 나는것이다.

## 변경사항

chrome 55+ 부터는 window, document, document.body를 대상으로한 touchstart, touchmove에 대해서는 passive의 default속성이 true로 변경되었다.

따라서 나는 passive: false를 통해 에러를 수정하였다.