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
       subgraph js folder
          lib
          load
          state
          storage
          system
          UI
       end
```

- **lib** subfolder includes custom application modules.
- **load** subfolder includes loaders and post-load stages.
- **state** subfolder includes modules for dynamically adding/getting state from the running application.
- **storage** subfolder includes custom data presets.
- **system** subfolder includes initialization context and application render logic.
- **UI** subfolder includes user interface events and handlers.

***

- Subfolder **lib**:

```mermaid
   flowchart LR
       subgraph lib
          3D
          abstractions
          applied
          browser
          collection
          controls
          db
          helpers
          init
          loaders
          resize
          sorters
       end
```

- **3D** contains custom 3D abstractions: camera, materials, lighting, raycaster, scaler, etc.
- **abstractions** contains custom scene-workspace abstractions: workspace, user, models, notes, restorer, etc.
- **applied** contains applied code for each module: algorithms, math, DOMs, etc.
- **browser** contains applied code for the browser: post request, local storage, url parser.
- **collection** contains scene collection abstraction for the scene items: models, textures, images, etc.
- **controls** contains intermediate layers which includes enabling/disable/changing the state of a module.
- **db** contains the logic for database requests.
- **helpers** contains reusables functions: math operations, DOMs opeartions, calculations, etc.
- **init** contains initialization logic for: models, menu sections.
- **loaders** contains custom additional layers for basic loaders.
- **resize** contains global screen resize logic

***

- Subfolder **load**:

```mermaid
   flowchart LR
       subgraph load
          loaders
          stages
       end
```

- **loaders** contains loaders for each type of load: basic, share, restore, etc.
- **stages** contains consistent module execution when all data is loaded.

***

- Subfolder **state**:

```mermaid
   flowchart LR
       subgraph state
          accessors
          export
          state.js
       end
```

- **accessors** contains modules for setting/getting the current app state. 
- **export** contains build logic for exporting the current app state further.
- **state.js** file which contains the global state structure of scenes.

***

- Subfolder **storage**:

```mermaid
   flowchart LR
       subgraph storage
          assets
          info
          onload
          dom.js
       end
```

- **assets** contains descriptions for assets: materials, etc.
- **info** contains descriptions for the models in the models menu.
- **onload** contains descriptions for models loading: url, settings, additional data.
- **dom.js** is a global file which include all DOM elements.

***

- Subfolder **system**:

```mermaid
   flowchart LR
       subgraph system
          init
          presets.js
          render.js
          system.js
       end
```

- **init** contains the first files that are imported when app is started.
- **presets.js** contains basic presets for system modules: camera, controls, lightings, etc.
- **render.js** contains the render logic for the app.
- **system.js** contains system module initialization: camera, controls, lightings, etc.

***

- Subfolder **UI**:

```mermaid
   flowchart LR
       subgraph UI
          auth
          leftpanel
          rightpanel
          toppanel
          workspace
       end
```

- **auth** contains user logic: sign-in/out, registartion, authentication, etc.
- **leftpanel** contains logic responsible for the leftpanel.
- **rightpanel** contains logic responsible for the rightpanel. 
- **toppanel** contains logic responsible for the toppanel.
- **workspace** contains logic responsible for the workspace.
