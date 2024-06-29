- **Cloud servers are used on AWS EC2**
   - Basic project architecture scheme:

```mermaid
flowchart LR
  subgraph AWS
    direction TB
    subgraph Base Server[id1]
        D[Node.js]
    end
    subgraph DB Server
        direction TB
        Adonis --> MySQL[id2]
    end
  end

outside --> [id1]
```
