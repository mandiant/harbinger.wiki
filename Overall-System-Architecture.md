
## Overall System Architecture

### Related Pages

Related topics: [Data Model and Flow](Data-Model-and-Flow), [Deployment and Configuration](Deployment-and-Configuration)

<details>
<summary>Relevant source files</summary>

- [Taskfile.yml](Taskfile.yml)
- [ansible/roles/harbinger/tasks/main.yaml](ansible/roles/harbinger/tasks/main.yaml)
- [harbinger/src/harbinger/proto/v1/messages_pb2.py](harbinger/src/harbinger/proto/v1/messages_pb2.py)
- [go/proto/v1/messages_grpc.pb.go](go/proto/v1/messages_grpc.pb.go)
- [harbinger/src/harbinger/database/router.py](harbinger/src/harbinger/database/router.py)
- [harbinger/src/harbinger/job_templates/router.py](harbinger/src/harbinger/job_templates/router.py)
- [harbinger/src/harbinger/connectors/base.py](harbinger/src/harbinger/connectors/base.py)
- [go/cmd/mythic_go/main.go](go/cmd/mythic_go/main.go)
- [harbinger/src/harbinger/worker/activities.py](harbinger/src/harbinger/worker/activities.py)
- [harbinger/src/harbinger/job_templates/schemas.py](harbinger/src/harbinger/job_templates/schemas.py)
- [go/pkg/base_worker/structs.go](go/pkg/base_worker/structs.go)
</details>

# Overall System Architecture

Harbinger is designed as a distributed system for managing C2 frameworks and offensive operations. Its architecture separates concerns into distinct components, primarily a Python-based backend API, a Temporal worker for workflow orchestration, and Go-based connectors that interface with various C2 servers. Communication between core services is standardized using gRPC and Protocol Buffers. The system leverages multiple databases to store operational data and relationships.

The system facilitates the creation and execution of "playbooks" and "jobs," which define sequences of C2 commands and actions. It processes C2 output, manages file uploads/downloads, and provides an interface for users to interact with implants and proxies. The modular design allows for extensibility, particularly through the addition of new C2 connectors.

## Core Components

The Harbinger system is composed of several key components that interact to provide its functionality. These components are often deployed as separate services or containers, enabling scalability and resilience.

### API Server

The API server, built with FastAPI, serves as the primary interface for users and the frontend application. It exposes RESTful endpoints for managing various entities within the system, including playbooks, C2 implants, tasks, and file operations. It relies on dependency injection for database sessions and user authentication.
Sources: [harbinger/src/harbinger/database/router.py:32-34](), [harbinger/src/harbinger/job_templates/router.py:27-29]()

Key API endpoints include:

| Endpoint Path        | HTTP Method | Description                                      | Tags                                     |
| :------------------- | :---------- | :----------------------------------------------- | :--------------------------------------- |
| `/playbooks/`        | `GET`       | Lists playbook templates.                        | `proxy_jobs`, `crud`                     |
| `/playbooks/filters` | `GET`       | Retrieves filters for playbook templates.        | `proxy_jobs`, `crud`                     |
| `/{c2_type}/`        | `GET`       | Lists job templates for a specific C2 type.      | `proxy_jobs`, `crud`                     |
| `/playbooks/{uuid}/schema` | `GET` | Retrieves schema for a specific playbook.        | `proxy_jobs`, `crud`                     |
Sources: [harbinger/src/harbinger/job_templates/router.py:35-71]()

```python
# harbinger/src/harbinger/job_templates/router.py
@router.get(
    "/playbooks/",
    response_model=Page[schemas.PlaybookTemplateView],
    tags=["proxy_jobs", "crud"],
)
async def playbook_templates(
    filters: filters.PlaybookTemplateFilter = FilterDepends(filters.PlaybookTemplateFilter),
    user: models.User = Depends(current_active_user),
    db: AsyncSession = Depends(get_db),
):
    return await crud.get_chain_templates_paged(db, filters)
```
Sources: [harbinger/src/harbinger/job_templates/router.py:35-46]()

### Temporal Worker

The Temporal worker is responsible for orchestrating long-running and complex operations, such as executing multi-step playbooks, parsing large files, and creating summaries. It runs workflows and activities, ensuring the reliable execution of tasks even in the face of failures.
Sources: [harbinger/src/harbinger/database/router.py:29-30](), [harbinger/src/harbinger/worker/activities.py:36]()

Common workflows initiated by the API server include:

*   `RunPlaybook`
*   `RunC2Job`
*   `ParseFile`
*   `CreateTimeline`
*   `SyncAll`
*   `CreateSummaries`
*   `CreateC2ImplantSuggestion`
*   `CreateDomainSuggestion`
*   `CreateFileSuggestion`
*   `CreateChecklist`
*   `PlaybookDetectionRisk`
*   `PrivEscSuggestions`
Sources: [harbinger/src/harbinger/database/router.py:29-41]()

```python
# harbinger/src/harbinger/worker/activities.py
@activity.defn
async def get_playbook(playbook_id: str) -> None | schemas.ProxyChain:
    playbook = await crud.get_playbook(playbook_id)
    result = None
    if playbook:
        result = schemas.ProxyChain.model_validate(playbook)
    return result
```
Sources: [harbinger/src/harbinger/worker/activities.py:65-71]()

### Connectors

Connectors are external services, typically written in Go, that bridge Harbinger with specific C2 frameworks (e.g., Mythic). They implement the `HarbingerClient` gRPC interface to communicate with the main Harbinger backend. Connectors are responsible for:
*   Receiving tasks from Harbinger.
*   Translating Harbinger tasks into C2-specific commands.
*   Sending C2 command output, implant details, and proxy information back to Harbinger.
Sources: [harbinger/src/harbinger/connectors/base.py:53-54](), [go/cmd/mythic_go/main.go:120-121]()

The `MythicBridge` in the `go/cmd/mythic_go` module is an example of a connector. It reads tasks, callbacks, and proxies from Mythic's channels and sends them to the Harbinger backend via gRPC calls like `SaveImplant`, `SaveTaskOutput`, and `SaveProxy`.
Sources: [go/cmd/mythic_go/main.go:120-165](), [go/cmd/mythic_go/main.go:167-183](), [go/cmd/mythic_go/main.go:185-197]()

```go
// go/cmd/mythic_go/main.go
func (m *MythicBridge) read_callbacks(ctx context.Context) {
	for {
		select {
		case msg := <-m.callbackChannel:
			m.HarbingerClient.SaveImplant(ctx, &messagesv1.ImplantRequest{
				C2ServerId:   m.C2ServerID,
				InternalId:   fmt.Sprintf("%d", msg.Id),
				C2Type:       "mythic",
				PayloadType:  msg.Payload.Payloadtype.Name,
				Hostname:     msg.Host,
				Description:  msg.Description,
				Os:           msg.Os,
				Pid:          int32(msg.Pid),
				Architecture: msg.Architecture,
				Process:      msg.Process_Name,
				Username:     msg.User,
				Ip:           msg.Ip,
				ExternalIp:   msg.External_Ip,
				Domain:       msg.Domain,
				LastCheckin:  msg.Last_Checkin,
			})
		case <-ctx.Done():
			return
		}
	}
}
```
Sources: [go/cmd/mythic_go/main.go:167-197]()

### Databases

Harbinger utilizes multiple database technologies for different data storage needs:

*   **PostgreSQL:** The primary relational database for structured data, managed via SQLAlchemy. It stores core entities like C2 implants, tasks, playbooks, users, and various metadata.
*   **Neo4j:** A graph database used for storing and querying relationships between entities, such as proxy chains and network graphs.
*   **Redis:** Employed for caching, session management (via `fastapi_users`), and potentially as a message broker or for temporary data storage.
Sources: [harbinger/src/harbinger/database/router.py:27](), [harbinger/src/harbinger/connectors/base.py:46](), [harbinger/src/harbinger/worker/activities.py:35]()

### Frontend

The frontend application, built with Quasar, provides the user interface for interacting with the Harbinger backend. It consumes the RESTful APIs exposed by the API server.
Sources: [Taskfile.yml:16-18]()

## Communication Layer (gRPC & Protobuf)

Inter-service communication within Harbinger, particularly between the Python backend and Go connectors, is built upon gRPC and Protocol Buffers (Protobuf). This provides a language-agnostic, high-performance communication mechanism.

### Protobuf Messages and Services

The core data structures and RPC methods are defined in `v1/messages.proto`. This single source of truth is used to generate client and server stubs for both Python and Go.
Sources: [harbinger/src/harbinger/proto/v1/messages_pb2.py:27-28](), [go/proto/v1/messages_grpc.pb.go:16-17]()

Key message types include:

*   `ImplantRequest`: Details about a C2 implant.
*   `ProxyRequest`: Information about a network proxy.
*   `FileRequest`: Metadata for file operations.
*   `TaskRequest`: Information about a C2 task.
*   `TaskOutputRequest`: Output from a C2 task, including processes and file lists.
*   `SettingsRequest`: Request for C2 server settings.
Sources: [harbinger/src/harbinger/proto/v1/messages_pb2.py:44-2266]()

The `Harbinger` gRPC service defines the RPC methods that components can call:

| RPC Method        | Input Message           | Output Message          | Description                                    |
| :---------------- | :---------------------- | :---------------------- | :--------------------------------------------- |
| `Ping`            | `PingRequest`           | `PingResponse`          | Basic connectivity check.                      |
| `SaveImplant`     | `ImplantRequest`        | `ImplantResponse`       | Saves C2 implant details.                      |
| `SaveProxy`       | `ProxyRequest`          | `ProxyResponse`         | Saves proxy information.                       |
| `SaveFile`        | `FileRequest`           | `FileResponse`          | Saves file metadata.                           |
| `C2TaskStatus`    | `C2TaskStatusRequest`   | `C2TaskStatusResponse`  | Updates C2 task status.                        |
| `GetSettings`     | `SettingsRequest`       | `SettingsResponse`      | Retrieves C2 server settings.                  |
| `SaveTask`        | `TaskRequest`           | `TaskResponse`          | Saves C2 task details.                         |
| `SaveTaskOutput`  | `TaskOutputRequest`     | `TaskOutputResponse`    | Saves output from a C2 task.                   |
| `CheckFileExists` | `FileExistsRequest`     | `FileExistsResponse`    | Checks if a file exists.                       |
| `UploadFile`      | `UploadFileRequest`     | `UploadFileResponse`    | Streams file data to the server.               |
| `DownloadFile`    | `DownloadFileRequest`   | `DownloadFileResponse`  | Streams file data from the server.             |
| `SetC2ServerStatus` | `C2ServerStatusRequest` | `C2ServerStatusResponse` | Sets the status of a C2 server.              |
Sources: [go/proto/v1/messages_grpc.pb.go:27-40](), [go/proto/v1/messages_grpc.pb.go:44-55]()

### gRPC Communication Flow

The Python backend uses `harbinger.proto.v1.messages_pb2_grpc.HarbingerStub` to make gRPC calls, while Go connectors use `messagesv1.HarbingerClient`. This ensures type-safe and efficient communication.
Sources: [harbinger/src/harbinger/connectors/base.py:53-54](), [go/proto/v1/messages_grpc.pb.go:42]()

Here is a sequence diagram illustrating a typical gRPC interaction for saving task output:

```mermaid
sequenceDiagram
    participant Connector as Go Connector
    participant HarbingerAPI as Harbinger API (gRPC Server)
    participant Database as PostgreSQL/Neo4j

    Connector->>HarbingerAPI: SaveTaskOutput(TaskOutputRequest)
    activate HarbingerAPI
    Note over HarbingerAPI: Process output data
    HarbingerAPI->>Database: Save Task Output
    activate Database
    Database-->>HarbingerAPI: Confirmation
    deactivate Database
    HarbingerAPI-->>Connector: TaskOutputResponse
    deactivate HarbingerAPI
```
Sources: [go/cmd/mythic_go/main.go:120-165](), [harbinger/src/harbinger/connectors/base.py:53-54]()

## Job and Playbook Execution Flow

The execution of jobs and playbooks involves coordination between the API, Temporal worker, and connectors.

```mermaid
graph TD
    User[User Interface] --> API[Harbinger API]
    API --> TemporalWorkflow[Temporal Workflow (e.g., RunPlaybook)]
    TemporalWorkflow --> TemporalActivity[Temporal Activity (e.g., RunC2Job)]
    TemporalActivity --> GRPCServer[Harbinger gRPC Server]
    GRPCServer --> Connector[Go Connector (e.g., MythicBridge)]
    Connector --> C2Framework[C2 Framework]
    C2Framework --> Implant[Implant on Target]
    Implant --> C2Framework: Command Output
    C2Framework --> Connector: C2 Output
    Connector --> GRPCServer: SaveTaskOutput / SaveImplant
    GRPCServer --> OutputParser[Output Parser (Python)]
    OutputParser --> Database[Databases]
    Database --> API: Data for UI
    API --> User: Status Updates
```
Sources: [harbinger/src/harbinger/database/router.py:29-41](), [harbinger/src/harbinger/worker/activities.py:36](), [harbinger/src/harbinger/connectors/base.py:53-54](), [go/cmd/mythic_go/main.go:120-197](), [harbinger/src/harbinger/worker/output.py:46-47]()

1.  **Initiation:** A user or automated process initiates a job or playbook via the FastAPI.
2.  **Workflow Trigger:** The API server triggers a Temporal Workflow (e.g., `RunPlaybook` or `RunC2Job`).
3.  **Activity Execution:** The Temporal Workflow executes various activities, which might involve fetching job templates, resolving arguments, and interacting with the gRPC server.
4.  **Connector Interaction:** Activities use a gRPC client (`harbinger.worker.client.get_client`) to send commands to the Harbinger gRPC server. The gRPC server then routes these commands to the appropriate Go connector.
5.  **C2 Framework & Implant:** The Go connector translates the command for its specific C2 framework, which then sends it to the implant on the target system.
6.  **Output & Status Return:** The implant's output and any status updates (e.g., new implants, proxy status) are sent back through the C2 framework to the Go connector.
7.  **Data Ingestion:** The Go connector sends this information back to the Harbinger gRPC server using methods like `SaveTaskOutput` or `SaveImplant`.
8.  **Output Parsing:** The Python backend includes `OutputParser` classes that analyze the received C2 output (e.g., `LsOutputParser`, `KerberosOutputParser`) to extract structured data and enrich the database.
Sources: [harbinger/src/harbinger/worker/output.py:46-47](), [harbinger/src/harbinger/worker/activities.py:36]()
9.  **Database Storage:** The parsed data is then stored in the PostgreSQL and/or Neo4j databases.

## Data Models and Schemas

Harbinger uses Pydantic models for Python-side data validation and serialization (especially for the FastAPI and database interactions) and Protocol Buffers for cross-language communication. Go structs are used internally by the Go connectors.

### Pydantic Schemas

Pydantic models define the structure of data throughout the Python application, including API request/response bodies and database models.
Sources: [harbinger/src/harbinger/database/schemas.py:102-103](), [harbinger/src/harbinger/job_templates/schemas.py:31-32]()

Example `Arguments` schema used for job templates:

```python
# harbinger/src/harbinger/job_templates/schemas.py
class Arguments(BaseModel):
    command: str = ""
    folder: str = ""
    path: str = ""
    sleep: int = 0
    jitter: int = 0
    remotename: str = ""
    host: str = ""
    arguments_str: str = ""
    source: str = ""
    destination: str = ""
    action: str = ""
    port: int = 0
    filename: str = ""
    powershell: str = ""
    tcp: bool = False
    udp: bool = False
    ipv4: bool = False
    ipv6: bool = False
    listening: bool = False
    pid: int = 0
    force: bool = False
    reghive: str = ""
    regkey: str = ""
    recurse: bool = False
    value: str = ""
    data: str = ""
    task_id: str = ""
    url: str = ""
```
Sources: [harbinger/src/harbinger/job_templates/schemas.py:31-59]()

Other significant Pydantic schemas include:

| Schema Name        | Description                                       |
| :----------------- | :------------------------------------------------ |
| `C2Implant`        | Represents a C2 implant.                          |
| `C2Task`           | Represents a task issued to a C2 implant.         |
| `Proxy`            | Represents a network proxy.                       |
| `File`             | Represents a file managed by Harbinger.           |
| `PlaybookTemplateView` | A view for playbook templates.                 |
| `HarbingerYaml`    | Schema for parsing Harbinger YAML configuration.  |
Sources: [harbinger/src/harbinger/database/schemas.py:157-190]()

### Go Structs

Go connectors use specific structs to represent data before marshaling them into Protobuf messages for communication with the Harbinger backend.
Sources: [go/pkg/base_worker/structs.go:20-21]()

Example `FileResponse` struct:

```go
// go/pkg/base_worker/structs.go
type FileResponse struct {
	Host         string      `json:"host"`
	IsFile       bool        `json:"is_file"`
	Success      bool        `json:"success"`
	Permissions  struct{}    `json:"-"`
	AccessTime   int64       `json:"access_time"`
	CreationTime int64       `json:"creation_time"`
	ModifyTime   int64       `json:"modify_time"`
	Size         int64       `json:"size"`
	Name         string      `json:"name"`
	ParentPath   string      `json:"parent_path"`
	Files        []FileEntry `json:"files"`
}
```
Sources: [go/pkg/base_worker/structs.go:34-45]()

## Deployment and Build Process

The project uses `Taskfile.yml` for common development and build tasks and Ansible for deployment automation, including Docker container builds.

### Taskfile Commands

`Taskfile.yml` defines commands for running various components locally and generating Protobuf code.
Sources: [Taskfile.yml:1-35]()

```yaml
# Taskfile.yml
tasks:
  frontend:
    dir:  "{{ .ROOT_DIR }}/harbinger/interface"
    cmds:
      - quasar dev

  uvicorn:
    env:
      DEV_MODE: 1
      COOKIE_SAMESITE: 'lax'
    dir: "{{ .ROOT_DIR }}/harbinger"
    cmds: 
      - uvicorn harbinger.config.app:app --host 0.0.0.0

  protoc:
    cmds:
      - python -m grpc_tools.protoc -Iproto --python_out=harbinger/src/harbinger/proto --pyi_out=harbinger/src/harbinger/proto --grpc_python_out=harbinger/src/harbinger/proto/ proto/v1/messages.proto
      - sed -i 's/^from v1 import/from . import/' harbinger/src/harbinger/proto/v1/*_grpc.py
      - protoc --proto_path=proto --go_out=go/proto --go_opt=paths=source_relative --go-grpc_out=go/proto --go-grpc_opt=paths=source_relative proto/v1/messages.proto
```
Sources: [Taskfile.yml:13-25](), [Taskfile.yml:36-40]()

### Docker Container Builds

Ansible roles automate the building of Docker images for different Harbinger components.
Sources: [ansible/roles/harbinger/tasks/main.yaml:57-81]()

```yaml
# ansible/roles/harbinger/tasks/main.yaml
- name: Build proxy container
  community.docker.docker_image:
    name: "harbinger_proxy:latest"
    source: build
    force_source: true
    build:
      dockerfile: "Dockerfile.proxy"
      path: /opt/harbinger_build/harbinger/
      args: "{{ harbinger_docker_build_args }}"

- name: Build harbinger container
  community.docker.docker_image:
    name: "harbinger:latest"
    source: build
    force_source: true
    build:
      dockerfile: "Dockerfile"
      path: /opt/harbinger_build/harbinger/
      args: "{{ harbinger_docker_build_args }}"

- name: Build harbinger mythic container
  community.docker.docker_image:
    name: "harbinger_mythic:latest"
    source: build
    force_source: true
    build:
      dockerfile: "Dockerfile.mythic"
      path: /opt/harbinger_build/go/
      args: "{{ harbinger_docker_build_args }}"
```
Sources: [ansible/roles/harbinger/tasks/main.yaml:57-81]()

This build process creates distinct images for the proxy, the main Harbinger backend, and the Mythic connector, reflecting the modular nature of the system.

## Conclusion

The Harbinger system architecture is characterized by its distributed and modular design, leveraging Python for the core API and workflow orchestration, Go for high-performance connectors, and gRPC/Protobuf for robust inter-service communication. The use of multiple databases (PostgreSQL, Neo4j, Redis) allows for specialized data storage, while Temporal ensures reliable execution of complex operations. This architecture supports a flexible and extensible platform for C2 framework management.
