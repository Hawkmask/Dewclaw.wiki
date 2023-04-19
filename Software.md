```mermaid
graph TD
    A[Setup] -->|initialize variables| B(Sample and get envelop)
    B -->|sample sensor values| C{Filter}
    C -->|apply simple filter| D[movingMean]
    D -->|apply moving average filter| E[getEnv]
    E -->|compute output value| F{Compare to old output value}
    F -->|Within range| G{Compare to ancient output value}
    G -->|Within range| H[Set output value]
    H -->|Set servo value| I[Write servo]
    I -->|Delay| B
    F -->|Out of range| J[Keep old output value]
    J -->|Set servo value| I
```