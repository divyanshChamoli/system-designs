# Technical Architecture:
```mermaid
graph TD
    subgraph "Browser/Client"
        Frontend["React Frontend<br/>(TanStack Router + Query)"]
        AuthContext["Auth Context<br/>(JWT Token Management)"]
        SocketClient["Socket.io Client"]
        APIClient["Axios API Client"]
    end

    subgraph "Node.js Backend Server"
        subgraph "Express API Layer"
            Express["Express Server<br/>(HTTP + CORS)"]
            AdminRoutes["/api/admin<br/>(Login/Auth)"]
            CommandRoutes["/api/commands<br/>(CRUD)"]
            PageRoutes["/api/pages<br/>(CRUD)"]
            ZodValidator["Zod Middleware<br/>(Request Validation)"]
        end

        subgraph "WebSocket Layer"
            SocketIO["Socket.IO Server"]
            DispatchHandler["dispatch-command<br/>Event Handler"]
        end

        subgraph "Controllers"
            CommandController["Command Controller"]
            PageController["Page Controller"]
        end

        subgraph "Database Layer"
            MongoDB[(MongoDB)]
            CommandModel["Command Model<br/>(name, protocol, settings)"]
            PageModel["Page Model<br/>(sections → commandListGroups → commands)"]
        end

        subgraph "Protocol Abstraction Layer"
            ProtocolLoader["Protocol Loader<br/>(Dynamic Import)"]
            ProtocolDispatcher["Protocol Dispatcher"]
            AdapterRegistry["Adapter Registry<br/>(Map<string, Adapter>)"]
            
            subgraph "Protocol Adapters"
                OSCAdapter["OSC Adapter<br/>(osc.js UDPPort)"]
                UDPAdapter["UDP Adapter<br/>(dgram Socket)"]
                DMXAdapter["DMX Adapter<br/>(dmxnet ArtNet)"]
            end
        end
    end

    subgraph "External Devices"
        ExhibitCPU["Exhibit CPUs<br/>(OSC Receivers)"]
        LightingSystem["Lighting Systems<br/>(UDP Receivers)"]
        DMXFixtures["DMX Fixtures<br/>(ArtNet Receivers)"]
    end

    %% Frontend Connections
    Frontend --> AuthContext
    Frontend --> SocketClient
    Frontend --> APIClient

    %% API Flow
    APIClient -- "REST HTTP" --> Express
    Express --> AdminRoutes
    Express --> CommandRoutes
    Express --> PageRoutes

    AdminRoutes --> ZodValidator
    CommandRoutes --> ZodValidator
    PageRoutes --> ZodValidator

    CommandRoutes --> CommandController
    PageRoutes --> PageController

    CommandController --> CommandModel
    PageController --> PageModel
    PageController --> CommandModel

    CommandModel --> MongoDB
    PageModel --> MongoDB

    %% Socket Flow
    SocketClient <-- "Real-time Events" --> SocketIO
    SocketIO --> DispatchHandler
    DispatchHandler -- "Fetch Commands" --> CommandModel
    DispatchHandler --> ProtocolDispatcher

    %% Protocol Flow
    ProtocolLoader -- "Load at Startup" --> AdapterRegistry
    ProtocolDispatcher -- "Get Adapter" --> AdapterRegistry
    AdapterRegistry --> OSCAdapter
    AdapterRegistry --> UDPAdapter
    AdapterRegistry --> DMXAdapter

    %% Device Communication
    OSCAdapter -- "OSC over UDP" --> ExhibitCPU
    UDPAdapter -- "Raw UDP Messages" --> LightingSystem
    DMXAdapter -- "ArtNet Protocol" --> DMXFixtures

    %% Styling
    %% classDef frontend fill:#61dafb,stroke:#333,color:#000
    %% classDef backend fill:#ff6b6b,stroke:#333,color:#fff
    %% classDef database fill:#4db33d,stroke:#333,color:#fff
    %% classDef protocol fill:#68a063,stroke:#333,color:#fff
    %% classDef device fill:#ffd93d,stroke:#333,color:#000
    %% classDef socket fill:#9b59b6,stroke:#333,color:#fff

    class Frontend,AuthContext,SocketClient,APIClient frontend
    class Express,AdminRoutes,CommandRoutes,PageRoutes,ZodValidator,CommandController,PageController backend
    class MongoDB,CommandModel,PageModel database
    class ProtocolLoader,ProtocolDispatcher,AdapterRegistry,OSCAdapter,UDPAdapter,DMXAdapter protocol
    class ExhibitCPU,LightingSystem,DMXFixtures device
    class SocketIO,DispatchHandler socket
```

---
## Tech Used
- Frontend: React.js, Typescript, Tailwindcss, Shadcn, Tanstack Router, Tanstack Query, Socket.io
- Backend: Nodejs, Typescript, Express.js, Mongodb, Socket.io 

