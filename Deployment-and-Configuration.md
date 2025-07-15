
## Deployment and Configuration

### Related Pages

Related topics: [Overall System Architecture](Overall-System-Architecture)

<details>
<summary>Relevant source files</summary>

- [ansible/roles/harbinger/tasks/main.yaml](https://github.com/mandiant/harbinger/blob/main/ansible/roles/harbinger/tasks/main.yaml)
- [ansible/complete.harbinger.yaml](https://github.com/mandiant/harbinger/blob/main/ansible/complete.harbinger.yaml)
- [Taskfile.yml](https://github.com/mandiant/harbinger/blob/main/Taskfile.yml)
- [harbinger/src/harbinger/database/router.py](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/database/router.py)
- [harbinger/src/harbinger/worker/activities.py](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/worker/activities.py)
- [harbinger/src/harbinger/proto/v1/messages_pb2.py](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/proto/v1/messages_pb2.py)
- [harbinger/src/harbinger/worker/files/utils.py](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/worker/files/utils.py)
- [harbinger/src/harbinger/database/schemas.py](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/database/schemas.py)
</details>

# Deployment and Configuration

The Harbinger project provides a robust framework for managing C2 operations, requiring specific deployment and configuration steps to establish its operational environment. This document outlines the process for deploying Harbinger components, including container builds, service orchestration, and initial user setup, primarily leveraging Ansible and Docker. It also details key configuration aspects, such as environment variables and YAML-based playbook definitions, which are integral to customizing the platform's behavior and integrating various C2 frameworks. The system's architecture relies on distinct services (web, worker, gRPC) that communicate using defined protobuf messages and interact with a PostgreSQL database.

## Deployment Process

Harbinger's deployment is primarily managed through Ansible playbooks, which automate the installation of prerequisites, configuration file generation, Docker image building, and service orchestration using Docker Compose.

### Ansible-Driven Deployment

The `ansible/complete.harbinger.yaml` playbook orchestrates the entire deployment by including the `harbinger` role. This role handles the creation of necessary directories, installation of Python `pip3` and Docker, uploading configuration templates, synchronizing source repositories, building Docker images, starting services, and creating initial users.
Sources: [ansible/complete.harbinger.yaml:1-36](https://github.com/mandiant/harbinger/blob/main/ansible/complete.harbinger.yaml#L1-L36), [ansible/roles/harbinger/tasks/main.yaml:1-96](https://github.com/mandiant/harbinger/blob/main/ansible/roles/harbinger/tasks/main.yaml#L1-L96)

A high-level overview of the Ansible deployment flow:

```mermaid
graph TD
    A[Start Ansible Playbook] --> B{Check Distribution};
    B -- Kali --> C[Install Docker on Kali];
    B -- Other OS --> D[Install Docker via geerlingguy.docker];
    C --> E[Upload Config Templates];
    D --> E;
    E --> F[Sync Harbinger Repo];
    F --> G[Sync Go Repo];
    G --> H[Create Temporal Deploy YAML];
    H --> I[Build Proxy Container];
    I --> J[Build Harbinger Container];
    J --> K[Build Mythic Container];
    K --> L[Start Harbinger Services];
    L --> M[Create Users];
    M --> N[Process Harbinger Files];
    N --> O[End Deployment];
```
Sources: [ansible/complete.harbinger.yaml:38-66](https://github.com/mandiant/harbinger/blob/main/ansible/complete.harbinger.yaml#L38-L66), [ansible/roles/harbinger/tasks/main.yaml:1-96](https://github.com/mandiant/harbinger/blob/main/ansible/roles/harbinger/tasks/main.yaml#L1-L96)

### Configuration File Uploads

Ansible templates are used to generate various configuration files and environment variables, which are then placed in the `{{ installation_path }}/deploy/` directory. These files include settings for PostgreSQL, tmate, proxy, Redis, and the main server, as well as the `docker-compose.yml` file for service orchestration.

| File Name          | Description                                     | Source Template      | Destination Path                                  |
| :----------------- | :---------------------------------------------- | :------------------- | :------------------------------------------------ |
| `postgres.env`     | PostgreSQL database environment variables       | `postgres.env.j2`    | `{{ installation_path }}/deploy/postgres.env`     |
| `tmate.env`        | Tmate environment variables                     | `tmate.env.j2`       | `{{ installation_path }}/deploy/tmate.env`        |
| `proxy.env`        | Proxy service environment variables             | `proxy.env.j2`       | `{{ installation_path }}/deploy/proxy.env`        |
| `redis.conf`       | Redis server configuration                      | `redis.conf.j2`      | `{{ installation_path }}/deploy/redis.conf`       |
| `redis.env`        | Redis environment variables                     | `redis.env.j2`       | `{{ installation_path }}/deploy/redis.env`        |
| `server.env`       | Main server environment variables               | `server.env.j2`      | `{{ installation_path }}/deploy/server.env`       |
| `docker-compose.yml` | Docker Compose orchestration file               | `docker-compose.yml.j2` | `{{ installation_path }}/docker-compose.yml`      |
| `deploy.yaml`      | Temporal dynamic configuration                  | `deploy.yaml`        | `{{ installation_path }}/deploy/dynamicconfig/deploy.yaml` |
Sources: [ansible/roles/harbinger/tasks/main.yaml:3-37](https://github.com/mandiant/harbinger/blob/main/ansible/roles/harbinger/tasks/main.yaml#L3-L37)

Example of configuration template upload:
```yaml
# ansible/roles/harbinger/tasks/main.yaml
- name: Upload postgres configuration template
  template:
    src: postgres.env.j2
    dest: "{{ installation_path }}/deploy/postgres.env"
```
Sources: [ansible/roles/harbinger/tasks/main.yaml:3-5](https://github.com/mandiant/harbinger/blob/main/ansible/roles/harbinger/tasks/main.yaml#L3-L5)

### Docker Image Builds

The Ansible role builds three primary Docker images: `harbinger_proxy`, `harbinger`, and `harbinger_mythic`. These images are built from specific Dockerfiles within the synchronized repositories.

| Image Name         | Dockerfile        | Build Path                           |
| :----------------- | :---------------- | :----------------------------------- |
| `harbinger_proxy`  | `Dockerfile.proxy`| `/opt/harbinger_build/harbinger/`    |
| `harbinger`        | `Dockerfile`      | `/opt/harbinger_build/harbinger/`    |
| `harbinger_mythic` | `Dockerfile.mythic`| `/opt/harbinger_build/go/`           |
Sources: [ansible/roles/harbinger/tasks/main.yaml:45-66](https://github.com/mandiant/harbinger/blob/main/ansible/roles/harbinger/tasks/main.yaml#L45-L66)

Example of Docker image build task:
```yaml
# ansible/roles/harbinger/tasks/main.yaml
- name: Build harbinger container
  community.docker.docker_image:
    name: "harbinger:latest"
    source: build
    force_source: true
    build:
      dockerfile: "Dockerfile"
      path: /opt/harbinger_build/harbinger/
      args: "{{ harbinger_docker_build_args }}"
```
Sources: [ansible/roles/harbinger/tasks/main.yaml:56-63](https://github.com/mandiant/harbinger/blob/main/ansible/roles/harbinger/tasks/main.yaml#L56-L63)

### Service Orchestration and User Creation

After building the images, `docker-compose_v2` starts the Harbinger services using the generated `docker-compose.yml` file. Following service startup, initial users are created using the `harbinger_create_user` command executed within the `harbinger-web-1` container.
Sources: [ansible/roles/harbinger/tasks/main.yaml:68-80](https://github.com/mandiant/harbinger/blob/main/ansible/roles/harbinger/tasks/main.yaml#L68-L80)

```yaml
# ansible/roles/harbinger/tasks/main.yaml
- name: Start harbinger
  community.docker.docker_compose_v2:
    project_src: "{{ installation_path }}"
    project_name: harbinger
    state: present

- name: Create users
  community.docker.docker_container_exec:
    container: harbinger-web-1
    argv:
    - harbinger_create_user
    - --username
    - "{{ item }}"
    - --password
    - "{{ harbinger_password }}"
  loop: "{{ harbinger_users }}"
```
Sources: [ansible/roles/harbinger/tasks/main.yaml:68-80](https://github.com/mandiant/harbinger/blob/main/ansible/roles/harbinger/tasks/main.yaml#L68-L80)

## Core Components and Services

The Harbinger system is composed of several interconnected services that handle different aspects of its functionality.

### Web Application (Uvicorn)

The primary web application and API server is run using Uvicorn. This component serves the FastAPI application, providing API endpoints for managing playbooks, job templates, and database entities.
Sources: [Taskfile.yml:16-21](https://github.com/mandiant/harbinger/blob/main/Taskfile.yml#L16-L21), [harbinger/src/harbinger/job_templates/router.py:22-68](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/job_templates/router.py#L22-L68), [harbinger/src/harbinger/database/router.py:53-61](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/database/router.py#L53-L61)

The `Taskfile.yml` defines commands to run the Uvicorn server:
```yaml
# Taskfile.yml
  uvicorn:
    env:
      DEV_MODE: 1
      COOKIE_SAMESITE: 'lax'
    dir: "{{ .ROOT_DIR }}/harbinger"
    cmds:
      - uvicorn harbinger.config.app:app --host 0.0.0.0

  uvicorn/reload:
    env:
      DEV_MODE: 1
      COOKIE_SAMESITE: 'lax'
    dir: "{{ .ROOT_DIR }}/harbinger"
    cmds:
      - uvicorn harbinger.config.app:app --host 0.0.0.0 --reload
```
Sources: [Taskfile.yml:16-29](https://github.com/mandiant/harbinger/blob/main/Taskfile.yml#L16-L29)

Key API endpoints exposed by the web application include:

| Endpoint Path          | Description                                     | Tags                 | Response Model                     | Source File                               |
| :--------------------- | :---------------------------------------------- | :------------------- | :--------------------------------- | :---------------------------------------- |
| `/playbooks/`          | Retrieves paged list of playbook templates      | `proxy_jobs`, `crud` | `Page[schemas.PlaybookTemplateView]` | [harbinger/src/harbinger/job_templates/router.py:22-29](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/job_templates/router.py#L22-L29) |
| `/playbooks/filters`   | Retrieves filters for playbook templates        | `proxy_jobs`, `crud` | `list[schemas.Filter]`             | [harbinger/src/harbinger/job_templates/router.py:31-38](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/job_templates/router.py#L31-L38) |
| `/{c2_type}/`          | Retrieves job templates based on C2 type        | `proxy_jobs`, `crud` | `TemplateList`                     | [harbinger/src/harbinger/job_templates/router.py:41-50](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/job_templates/router.py#L41-L50) |
| `/domains/`            | Retrieves paged list of domains                 | `crud`, `domains`    | `Page[schemas.Domain]`             | [harbinger/src/harbinger/database/router.py:53-61](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/database/router.py#L53-L61) |
Sources: [harbinger/src/harbinger/job_templates/router.py:22-50](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/job_templates/router.py#L22-L50), [harbinger/src/harbinger/database/router.py:53-61](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/database/router.py#L53-L61)

### Worker Service

The worker service, typically run via `harbinger_worker` or `harbinger_docker_worker`, executes long-running tasks and workflows, often interacting with the database and file storage. These tasks are defined as Temporal activities.
Sources: [Taskfile.yml:31-39](https://github.com/mandiant/harbinger/blob/main/Taskfile.yml#L31-L39), [harbinger/src/harbinger/worker/activities.py:44-121](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/worker/activities.py#L44-L121)

Key activities performed by the worker include:

*   `get_playbook`: Retrieves a playbook from the database.
*   `get_playbook_steps`: Fetches steps associated with a playbook.
*   `get_c2_implant`: Retrieves C2 implant details.
*   `process_harbinger_yaml`: Parses and processes Harbinger YAML configurations, creating or updating C2 server types, C2 implants, and playbook templates.
*   `parse_ccache`: Parses Kerberos credential cache files.
*   File operations: `upload_file` and `download_file`.
Sources: [harbinger/src/harbinger/worker/activities.py:44-121](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/worker/activities.py#L44-L121), [harbinger/src/harbinger/worker/files/utils.py:65-71](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/worker/files/utils.py#L65-L71), [harbinger/src/harbinger/worker/output.py:75-76](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/worker/output.py#L75-L76)

The `OutputParser` abstract base class defines the interface for parsing various outputs, including a `match` method to determine if a parser is applicable and a `parse` method to process the output.
Sources: [harbinger/src/harbinger/worker/output.py:46-64](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/worker/output.py#L46-L64)

```mermaid
classDiagram
    class OutputParser {
        +list~str~ needle
        +list~str~ labels
        +__init__(db: AsyncSession)
        +match(text: str) bool
        +parse(text: str, ...) void
        +process_file(file_id: str) void
    }
```
Sources: [harbinger/src/harbinger/worker/output.py:46-64](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/worker/output.py#L46-L64)

### gRPC Service

The `harbinger_grpc` service handles inter-service communication, particularly between Python components and Go-based C2 framework integrations (like Apollo). This communication relies on Protocol Buffers for defining messages and services.
Sources: [Taskfile.yml:41-43](https://github.com/mandiant/harbinger/blob/main/Taskfile.yml#L41-L43), [harbinger/src/harbinger/proto/v1/messages_pb2.py:1-351](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/proto/v1/messages_pb2.py#L1-L351), [go/proto/v1/messages.pb.go:1-316](https://github.com/mandiant/harbinger/blob/main/go/proto/v1/messages.pb.go#L1-L316)

The `Taskfile.yml` includes commands for generating protobuf code for both Python and Go:
```yaml
# Taskfile.yml
  protoc:
    cmds:
      - python -m grpc_tools.protoc -Iproto --python_out=harbinger/src/harbinger/proto --pyi_out=harbinger/src/harbinger/proto --grpc_python_out=harbinger/src/harbinger/proto/ proto/v1/messages.proto
      - sed -i 's/^from v1 import/from . import/' harbinger/src/harbinger/proto/v1/*_grpc.py
      - protoc --proto_path=proto --go_out=go/proto --go_opt=paths=source_relative --go-grpc_out=go/proto --go-grpc_opt=paths=source_relative proto/v1/messages.proto
```
Sources: [Taskfile.yml:45-49](https://github.com/mandiant/harbinger/blob/main/Taskfile.yml#L45-L49)

Key messages defined in `v1/messages.proto` and used for gRPC communication include:

*   `ImplantRequest`: For saving C2 implant details.
*   `ProxyRequest`: For saving proxy information.
*   `FileRequest`: For saving file metadata.
*   `C2TaskStatusRequest`: For updating C2 task status.
*   `TaskOutputRequest`: For saving task output, including processes and file lists.
Sources: [harbinger/src/harbinger/proto/v1/messages_pb2.py:77-83](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/proto/v1/messages_pb2.py#L77-L83), [harbinger/src/harbinger/proto/v1/messages_pb2.py:1982-2266](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/proto/v1/messages_pb2.py#L1982-L2266)
