# Async-signal-safe functions

Async-signal-safe functions : interrupt된 코드에 영향을 주지 않는 코드 <br>
ex) printf는 safe하지 않기 때문에, printf가 실행되는 중에 signal handler에서 printf하면 섞여버림

따라서 Signal handler에는 safe한 function만 사용해야 함

출처 : https://hyoeun-log.tistory.com/entry/SP-async-signal-safe <br>
safe한 function 목록 <br>
![그림](http://pds21.egloos.com/pds/201608/28/86/c0216286_57c1d08cb63cc.png)
