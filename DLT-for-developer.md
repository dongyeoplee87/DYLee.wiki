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

## General rules for logging
* Logging은 Error case에 집중
* 너무 잦은 호출은 지양 : 잦은 주기로 monitoring 해야 하는 경우 critical한 상황에서만 로깅
* 여러 줄의 잦은 메세지 보다 한 줄의 긴 로그가 더 좋음 (DLT header = 20 bytes)
* 로그로 이상한 짓(ASCII art, graph) 금지

## Log level
### Type of log level
* DLT_LOG_FATAL : fatal system error
* DLT_LOG_ERROR : error on correct functionality
* DLT_LOG_WARN : correct behavior cannot be ensured
* DLT_LOG_INFO : high level understanding
* DLT_LOG_DEBUG : detailed debugging information
* DLT_LOG_VERBOSE : verbose debugging information

### Setting log level
* dlt-daemon side : *ContextLogLevel* in /etc/dlt.conf
    * Context가 등록 될 때 적용 됨
* 환경변수 *DLT_INITIAL_LOG_LEVEL*
    * application당 default log level 설정 가능 : (link)[https://github.com/COVESA/dlt-daemon/blob/master/doc/dlt_for_developers.md#initial-log-level]



 