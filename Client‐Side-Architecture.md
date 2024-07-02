- The **Client-Side** structure:

```mermaid
   flowchart LR
       subgraph Client
          assets
          css
          dependencies
          js
       end
```

- **assets** is the base folder containing project assets such as images, fonts, models, textures
- **css** is the base folder containing UI styles
- **dependencies** is the base folder containing dependencies such as three.js library and relative files
- **js** is the base folder containing main project logic

***

- **JS folder** structure:

```mermaid
   flowchart LR
       subgraph JS Folder
          lib
          load
          state
          storage
          system
          UI
       end

       click lib "#lib_folder"
```

- **lib** folder:

```mermaid
   flowchart LR
       subgraph lib
          3D
          abstractions
          applied
          browser
          collection
       end
       id "lib_folder"
```

