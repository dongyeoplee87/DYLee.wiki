# Original link : [github](https://github.com/COVESA/dlt-daemon/blob/master/doc/dlt_for_developers.md#how-to-dlt-for-developers)
# Summary
## How to use
```make
find_package(automotive-dlt REQUIRED)
target_link_libraries(my app PRIVATE Genivi::dot)
```
```c
#include <dlt/dlt.h>

DLT_DECLARE_CONTEXT(ctx); /* declare context */

int main()
{
	DLT_REGISTER_APP("TAPP", "Test Application for Logging");

	DLT_REGISTER_CONTEXT(ctx, "TES1", "Test Context for Logging");

	/* … */

	DLT_LOG(ctx, DLT_LOG_ERROR, DLT_CSTRING("This is an error"));

	/* … */

	DLT_UNREGISTER_CONTEXT(ctx);
	DLT_UNREGISTER_APP();
	return 0;
}
```

## General rules for logging / DLT
* Logging은 Error case에 집중
* 너무 잦은 호출은 지양 : 잦은 주기로 monitoring 해야 하는 경우 critical한 상황에서만 로깅
* 여러 줄의 잦은 메세지 보다 한 줄의 긴 로그가 더 좋음 (DLT header = 20 bytes)
* 로그로 이상한 짓(ASCII art, graph) 금지
* child process에서 실행시키지 말 것
    - [[Async-signal-safe functions|Async-signal-safe-functions]]이 아니기 떄문

## Log level
### Type of log level
* DLT_LOG_FATAL : fatal system error
* DLT_LOG_ERROR : error on correct functionality
* DLT_LOG_WARN : correct behavior cannot be ensured
* DLT_LOG_INFO : high level understanding
* DLT_LOG_DEBUG : detailed debugging information
* DLT_LOG_VERBOSE : verbose debugging information

### Setting log level
* dlt-daemon side : ``ContextLogLevel`` in ``/etc/dlt.conf``
    * Context가 등록 될 때 적용 됨
* 환경변수 ``DLT_INITIAL_LOG_LEVEL``
    * application당 default log level 설정 가능 : [github](https://github.com/COVESA/dlt-daemon/blob/master/doc/dlt_for_developers.md#initial-log-level)
* APP 본인이 등록
    - ``DLT_REGISTER_CONTEXT_LL_TS(...)`` macro 사용 가능
* DLT viewer같은 client가 runtime중 변경 가능

## DLT Library runtime configuration
* Initial log level : 환경변수 or MACRO
* Local print mode
    - DLT message를 console로 출력
> export DLT_LOCAL_PRINT_MODE=FORCE_ON
* Library buffer size
    - 처음엔 최소 크기로 초기화 되는데 필요에 따라 최대 크기까지 설정 됨
    - DLT Daemon으로 flush되면 다시 최소 크기로 변경 됨
    - ``DLT_USER_BUFFER_MIN / DLT_USER_BUFFER_MAX / DLT_USER_BUFFER_STEP``

## DLT API Usage
* Application register 전에 로그를 보내면 loss날 수 있으니 최대한 빨리 호출하도록 가이드
* App/Context register 함수는 async함
* Context는 하나의 c/cpp file에 ``DLT_DECLARE_CONTEXT(...)``로 선언
* 다른 파일에서 선언된 context를 가져오려면 ``DLT_IMPORT_CONTEXT(...)``


 