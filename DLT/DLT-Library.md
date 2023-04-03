# DLT Library

## How to use

```cpp
DLT_DECLARE_CONTEXT(con_exa1);
DLT_REGISTER_APP("EXA1", "First Example");
DLT_REGISTER_CONTEXT(con_exa1, "CON", "First context");
DLT_LOG(con_exa1, DLT_LOG_INFO, DLT_STRING("Hello world!"));
```

## Code detail
* [[Register application|DLT-Register-application]]
* [[Register context|DLT-Register-Context]]

## Detail information
* [[Data Packet to Deamon|Packet_Lib_to_Daemon]]
