# open-commons-nghotkey
[__Angular JS__](https://angularjs.org/) '__Hotkey__' Directive.

* since: 2018-09-14
* current version: 0.2.2-snapshot
* author: fafanmama@naver.com

## 개요
__NgHotkey__ directive를 이용해서 특정 키보드 키와 함수를 연결할 수 있다.

```
<ANY
    ng-hotkey
    ng-hk-def = "단축키 설정 객체"
    ng-hk-args = "함수에서 사용할 파라미터 설정"
    ng-hk-prevent
    ng-hk-stop
    ng-hk-close
    ng-hk-close-args
>
```