처음에 EventManager 와 ReminderManage를 모두 각각 선언하여
사용하였습니다.

<img src="https://i.imgur.com/UVSEOxV.png" width=300>

같은 객체를 공유해도 되는데, 이렇게 매번 객체를 만들어 사용하니 메모리가 많이 든다고 생각했습니다. 

그리고 결정적으로 

수정, 삭제를 할 때, 같은 EventStore 를 사용하고 있지 않아서, 수정 삭제 할 수 없는 오류가 생겼습니다. 

그래서 의존성 주입을 통해서, 최상위에서부터 객체를 내려주는 방식으로 변경하였습니다. 

<img src="https://i.imgur.com/AfuMl66.png" width=300>