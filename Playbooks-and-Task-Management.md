## Playbooks and Task Management

### Related Pages

Related topics: [Extending Harbinger Playbook and Output Templating](Extending-Harbinger-Playbook-and-Output-Templating.md), [File and Output Parsing](File-and-Output-Parsing.md)

<details>
<summary>Relevant source files</summary>

- [harbinger/src/harbinger/job_templates/router.py](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/job_templates/router.py)
- [harbinger/src/harbinger/job_templates/schemas.py](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/job_templates/schemas.py)
- [harbinger/src/harbinger/worker/activities.py](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/worker/activities.py)
- [harbinger/src/harbinger/database/router.py](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/database/router.py)
- [harbinger/src/harbinger/job_templates/c2/base.py](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/job_templates/c2/base.py)
- [harbinger/src/harbinger/job_templates/proxy/base.py](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/job_templates/proxy/base.py)
- [harbinger/src/harbinger/database/schemas.py](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/database/schemas.py)
- [go/cmd/mythic_go/apollo.go](https://github.com/mandiant/harbinger/blob/main/go/cmd/mythic_go/apollo.go)

</details>

# Playbooks and Task Management

Playbooks are a core feature of Harbinger, enabling the automation and orchestration of red team operations. A playbook is a sequence of jobs that are executed on one or more C2 implants. This allows for the creation of reusable and complex operational workflows that can be consistently applied across different engagements. Task management is the process of creating, executing, and monitoring the individual jobs within a playbook.

## Playbook Structure

Playbooks are defined as templates, which can be instantiated with specific arguments for a given operation. The structure of a playbook is defined by a series of steps, where each step is a job to be executed.

### Playbook and Job Schemas

The data structures for playbooks and jobs are defined as Pydantic schemas in `harbinger/src/harbinger/job_templates/schemas.py`.

The `PlaybookTemplate` schema defines the overall structure of a playbook template.

```python
# harbinger/src/harbinger/job_templates/schemas.py
class PlaybookTemplate(BaseModel):
    name: str
    description: str
    c2_server_type: str
    steps: list[C2Job | ProxyJob]
```

Each step in a playbook is either a `C2Job` or a `ProxyJob`, which are defined in `harbinger/src/harbinger/job_templates/c2/base.py` and `harbinger/src/harbinger/job_templates/proxy/base.py` respectively.

A conceptual diagram of the playbook structure:
```mermaid
graph TD
    PlaybookTemplate --> C2Job
    PlaybookTemplate --> ProxyJob
    C2Job --> Arguments
    ProxyJob --> Arguments
```

## Task Execution Workflow

The execution of a playbook is managed by a Temporal workflow, typically `RunPlaybook`. This workflow iterates through the steps of the playbook and initiates a `RunC2Job` or `RunProxyJob` workflow for each step.

The overall workflow for playbook execution:
```mermaid
sequenceDiagram
    participant User
    participant API
    participant RunPlaybookWorkflow as RunPlaybook Workflow
    participant RunC2JobWorkflow as RunC2Job Workflow
    participant C2_Connector as C2 Connector

    User->>API: Execute Playbook
    API->>RunPlaybookWorkflow: Start Workflow
    RunPlaybookWorkflow->>RunPlaybookWorkflow: For each step in playbook
    RunPlaybookWorkflow->>RunC2JobWorkflow: Start Job Workflow
    RunC2JobWorkflow->>C2_Connector: Send Task
    C2_Connector-->>RunC2JobWorkflow: Task Result
    RunC2JobWorkflow-->>RunPlaybookWorkflow: Job Complete
    RunPlaybookWorkflow-->>API: Playbook Complete
    API-->>User: Status Update
```

### API Endpoints for Playbooks

The Harbinger API provides endpoints for managing playbook templates, which are defined in `harbinger/src/harbinger/job_templates/router.py`.

| Endpoint Path        | HTTP Method | Description                                      |
| :------------------- | :---------- | :----------------------------------------------- |
| `/playbooks/`        | `GET`       | Lists all available playbook templates.          |
| `/playbooks/{uuid}`  | `GET`       | Retrieves a specific playbook template by its ID.|
| `/playbooks/`        | `POST`      | Creates a new playbook template.                 |

These endpoints allow users to create, retrieve, and manage the playbooks that drive their operations.

## Task Management

Task management involves the lifecycle of individual jobs within a playbook. When a job is executed, a `C2Task` object is created in the database to track its status.

### C2Task Schema

The `C2Task` schema in `harbinger/src/harbinger/database/schemas.py` defines the data model for a task.

| Field Name       | Type     | Description                                |
| :--------------- | :------- | :----------------------------------------- |
| `internal_id`    | `string` | The internal ID of the task from the C2.   |
| `c2_implant_id`  | `string` | The ID of the implant the task is for.     |
| `command`        | `string` | The command to be executed.                |
| `arguments`      | `string` | The arguments for the command.             |
| `status`         | `string` | The status of the task (e.g., running, completed). |
| `time_created`   | `string` | The timestamp when the task was created.   |

### Task Status Updates

As a task is executed by the C2 implant, the C2 connector sends status updates back to the Harbinger backend via the `C2TaskStatus` gRPC method. These updates are then reflected in the `C2Task` database entry and visible in the UI.

## Conclusion

Playbooks and task management are fundamental to Harbinger's automation capabilities. By defining reusable playbook templates and leveraging Temporal workflows for reliable execution, Harbinger provides a powerful and flexible system for orchestrating complex red team operations. The structured approach to task management ensures that operators have full visibility into the status and results of their actions.