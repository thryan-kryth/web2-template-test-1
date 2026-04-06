# Architecture

## Dependency Graph

```mermaid
graph TD
  e98f1938["Web2-frontend-scaffold (web2-frontend-scaffold)"]
  f5315e31["Http-api (http-api)"]
  6c806055["Variable-store (variable-store)"]
  203432f1["Transform (transform)"]
  92ae7e02["Delay-timer (delay-timer)"]
  baea516d["If-else (if-else)"]
  339d5990["Loop-iterator (loop-iterator)"]
  2e6d0992["Email-smtp (email-smtp)"]
  e98f1938 --> f5315e31
  f5315e31 --> 203432f1
  203432f1 --> baea516d
  baea516d --> 2e6d0992
  e98f1938 --> 6c806055
  6c806055 --> 92ae7e02
  92ae7e02 --> 339d5990
```

## Execution / Implementation Order

1. **Web2-frontend-scaffold** (`e98f1938`)
2. **Http-api** (`f5315e31`)
3. **Variable-store** (`6c806055`)
4. **Transform** (`203432f1`)
5. **Delay-timer** (`92ae7e02`)
6. **If-else** (`baea516d`)
7. **Loop-iterator** (`339d5990`)
8. **Email-smtp** (`2e6d0992`)
