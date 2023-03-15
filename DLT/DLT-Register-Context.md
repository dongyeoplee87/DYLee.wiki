# MACRO
* DLT_REGISTER_CONTEXT(CONTEXT, CONTEXTID, DESCRIPTION)
* DLT_REGISTER_CONTEXT_LL_TS(CONTEXT, CONTEXTID, DESCRIPTION, LOGLEVEL, TRACESTATUS) 
* DLT_REGISTER_CONTEXT_LLCCB(CONTEXT, CONTEXTID, DESCRIPTION, CBK)
* DLT_UNREGISTER_CONTEXT(CONTEXT)

# Code detail
## dlt_user.c
* [dlt_register_context_ll_ts_llccb](https://github.com/COVESA/dlt-daemon/blob/master/src/lib/dlt_user.c#L1304)
    - DltContext *handle : 
    - const char *contextid, : 
    - const char *description, : 
    - int loglevel, : [DLT Log level](https://github.com/COVESA/dlt-daemon/blob/master/doc/dlt_for_developers.md#The-use-of-Log-Levels). default : DLT_USER_LOG_LEVEL_NOT_SET
    - int tracestatus, : 
    - void (*dlt_log_level_changed_callback)(char context_id[DLT_ID_SIZE], uint8_t log_level, uint8_t trace_status))

