## HTML Attributes
> __필수__
* _ng-hotkey_: 해당 엘리먼트에서 __NgHotkey__ 를 사용한다는 선언. __(No Assignment Operator)__
* _ng-hk-def_: 단축키와 함수를 등록.

> __선택적__
* _ng-hk-args_: 함수에서 받을 파라미터 설정.
* _ng-hk-prevent_: [Event.preventDefault](https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault) 설정 __(No Assignment Operator)__
* _ng-hk-stop_: [Event.stopPropagatoin](https://developer.mozilla.org/en-US/docs/Web/API/Event/stopPropagation) 설정 __(No Assignment Operator)__

> __html__
```
<ANY
    ng-hotkey
    ng-hk-def = "단축키 설정 객체"
    ng-hk-args = "함수에서 사용할 파라미터 설정"
    ng-hk-prevent
    ng-hk-stop
>
```