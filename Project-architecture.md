- **Cloud servers are used on AWS EC2**
   - Basic project architecture scheme:

```mermaid
flowchart LR
  subgraph AWS
    direction TB
    subgraph Main Server
        direction RL
        i1 -->f1
    end
    subgraph Database Server
        direction BT
        i2 -->f2
    end
  end
```
