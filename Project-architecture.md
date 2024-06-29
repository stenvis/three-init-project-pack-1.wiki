- **Cloud servers are used on AWS EC2**
   - Basic project architecture scheme:

```mermaid
flowchart LR
  subgraph AWS
    direction BT
    subgraph Base Server
        D[Node.js]
        end
    subgraph DB Server
        direction TB
        MySQL --> AdonisJS
    end
  end
```
