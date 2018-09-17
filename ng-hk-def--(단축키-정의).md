## ng-hk-def (단축키 정의)
HTML Element에 사용할 단축키(Hotkey), 연결된 함수([Function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function))와 마스킹 키(\[_ctrl_ | _shift_ | _all_ \])를 설정한다.
단축키 정의에 해당하는 문자열은 큰따옴표(")와 작은따옴표(') 모두를 지원한다.

> __javascript class__
```
/**
 * @param {string} hokey 단축키
 * @param {functio} callback 연결된 함수. nullable
 * @param {string} masking 설정. [ctrl|shift|alll]
 */
function NgHotKey(hotkey, callback, masking){
    ...
}
```
> __html__
```
<ANY
    ...
    ng-hotkey
    ng-hk-def = 'new NgHotkey("enter", "send")'
    ...
>
```    
    
> __단축키__

키보드 문자를 사용 (긴 내용은 줄임), [키보드 코드표](https://github.com/parkjunhong/open-commons-nghotkey/blob/master/js/keyboard_char_to_code.csv)의 __Abbr.__ 사용

> __함수__

단축키와 연결할 함수의 __이름__ 을 설정한다. 단순히 함수 이름을 설정함으로써 HMTL Element와 연결된 [__Angular JS__](https://angularjs.org/)의 [_$scope_](https://docs.angularjs.org/api/ng/type/$rootScope.Scope) 에 등록된 함수(이하 scope 함수)를 사용할 수 있고, 접근자(_global::_)를 이용하여 전역적으로 정의된 global 함수도 모두 사용할 수 있다.

* scope 함수: '함수이름' 사용   
    ```
    <ANY
        ...
        ng-hotkey
        ng-hk-def = 'new NgHotkey("X", "send")'
        ...
    >
    ```
  
* global 함수: _global::_'함수이름' 사용
    ```
    <ANY
        ...
        ng-hotkey
        ng-hk-def = 'new NgHotkey("X", "global::send")'
        ...
    >
    ```
    
> __마스킹__

아래 3개 중에 하나를 입력하거나 입력하지 않음.
* _ctrl_: **_Ctrl_** 키 설정
* _shift_: **_Shift_** 키 설정
* _all_: **_Ctrl_** + **_Shift_** 키 설정
* 입력하지 않음: 설정하지 않음.