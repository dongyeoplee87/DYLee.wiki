# Verbose vs Non-verbose

Refernce : [github](https://github.com/COVESA/dlt-daemon/blob/master/doc/dlt_for_developers.md#logging-command)

두 모드의 차이점
1. 사용하는 API가 다름
    - Verbose :
    ```
    DLT_LOG(ctx, DLT_LOG_INFO, DLT_STRING("ID: "), DLT_UINT32(123));
    ```
    - Non-Verbose :
    ```
    DLT_LOG_ID(ctx, DLT_LOG_INFO, 42 /* unique message ID */, DLT_STRING("ID: "),
            DLT_UINT32(123));
    ```

2. 데이터 패킷이 다름
    - Verbose : 모든 Log message가 담겨 있음
    - Non-verbose : Unique ID와 가변데이터만 담겨 있음 -> 해석은 Viewer에서 사전에 합의된 정보로 함(Statefulness)
    - [참고자료](https://github.com/COVESA/dlt-viewer/blob/master/doc/dlt_viewer_user_manual.pdf)