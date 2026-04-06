# Integration Map

How components connect and what data flows between them.

### Web2-frontend-scaffold --> Http-api

- **Source**: Web2-frontend-scaffold (`e98f1938`)
  - Output ports: Frontend App (config)
- **Target**: Http-api (`f5315e31`)
  - Input ports: Request Input (config)

### Http-api --> Transform

- **Source**: Http-api (`f5315e31`)
  - Output ports: Response (config)
- **Target**: Transform (`203432f1`)
  - Input ports: Input (config)

### Transform --> If-else

- **Source**: Transform (`203432f1`)
  - Output ports: Output (config)
- **Target**: If-else (`baea516d`)
  - Input ports: Input (config)

### If-else --> Email-smtp

- **Source**: If-else (`baea516d`)
  - Output ports: True Branch (config), False Branch (config)
- **Target**: Email-smtp (`2e6d0992`)
  - Input ports: Trigger (config)

### Web2-frontend-scaffold --> Variable-store

- **Source**: Web2-frontend-scaffold (`e98f1938`)
  - Output ports: Frontend App (config)
- **Target**: Variable-store (`6c806055`)
  - Input ports: Set Value (config)

### Variable-store --> Delay-timer

- **Source**: Variable-store (`6c806055`)
  - Output ports: Value (config)
- **Target**: Delay-timer (`92ae7e02`)
  - Input ports: Input (config)

### Delay-timer --> Loop-iterator

- **Source**: Delay-timer (`92ae7e02`)
  - Output ports: After Delay (config)
- **Target**: Loop-iterator (`339d5990`)
  - Input ports: Input (config)
