this page describes how the library (should) function on a technical level

### workflow diagram:
```mermaid
graph TD;
    API("API")

    A[/SendMessage function call/]
    API --> A
    B("token based instant send queue")
    C("medium speed queue (class B)")
    D("bulk queue (class C)")
    A-->B;
    A-->C;
    A-->D;
    E(["B:C = 2:1 relationship"])
    C & D --> E
    F("DRR based scheduler")
    E --> F
    G[\socket handler threads/]
    B --> G
    F --> G
    H[/sockets\]
    G --> H
    I[\Recieve message callback\]
    H --> I
    I --> API
```