- **Cloud servers are used on AWS EC2**
   - Basic project architecture scheme:

```mermaid
flowchart LR
  subgraph AWS
    direction TB
    subgraph B1
        direction RL
        i1 -->f1
    end
    subgraph B2
        direction BT
        i2 -->f2
    end
  end
```
