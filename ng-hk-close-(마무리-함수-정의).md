## ng-hk-close (마무리 함수 정의)
HTML Element에 사용할 단축키(Hotkey)에 연결된 함수([Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function))가 종료한 후에 실행되는 함수.

> __html__
```
<ANY
    ...
    ng-hotkey
    ng-hk-close = 'send'
    ...
>
```    
    
> __함수__

마지막에 실행할 함수의 __이름__ 을 설정한다. 단순히 함수 이름을 설정함으로써 HMTL Element와 연결된 [__Angular JS__](https://angularjs.org/)의 [_$scope_](https://docs.angularjs.org/api/ng/type/$rootScope.Scope) 에 등록된 함수(이하 scope 함수)를 사용할 수 있고, 접근자(_global::_)를 이용하여 전역적으로 정의된 global 함수도 모두 사용할 수 있다.

* scope 함수
    ```
    <ANY
        ...
        ng-hotkey
        ng-hk-close = "send"
        ...
    >
    ```
  
* global 함수
    ```
    <ANY
        ...
        ng-hotkey
        ng-hk-close = 'global::send'
        ...
    >
    ```  