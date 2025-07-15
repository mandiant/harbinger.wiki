
## Extending Harbinger Custom Connectors

### Related Pages

Related topics: [Overall System Architecture](Overall-System-Architecture)

<details>
<summary>Relevant source files</summary>

- [go/cmd/mythic_go/main.go](https://github.com/mandiant/harbinger/blob/main/go/cmd/mythic_go/main.go)
- [go/pkg/base_worker/structs.go](https://github.com/mandiant/harbinger/blob/main/go/pkg/base_worker/structs.go)
- [go/cmd/mythic_go/apollo.go](https://github.com/mandiant/harbinger/blob/main/go/cmd/mythic_go/apollo.go)
- [go/proto/v1/messages_grpc.pb.go](https://github.com/mandiant/harbinger/blob/main/go/proto/v1/messages_grpc.pb.go)
- [harbinger/src/harbinger/connectors/base.py](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/connectors/base.py)
</details>

# Extending Harbinger: Custom Connectors

Harbinger's modular architecture is designed for extensibility, allowing operators to integrate various Command and Control (C2) frameworks by developing custom connectors. These connectors act as a bridge between the Harbinger core system and the specific C2 framework, translating tasks and data between them. This guide outlines the process of creating a new custom connector, using the existing Mythic connector as a reference.

Connectors are typically written in Go and communicate with the Harbinger backend via gRPC. They are responsible for polling the C2 framework for new data (e.g., implants, task outputs), converting it into Harbinger's Protobuf message format, and sending it to the Harbinger gRPC server.

## Connector Responsibilities

A custom connector must perform the following key functions:

1.  **Establish gRPC Connection:** Connect to the Harbinger gRPC server to enable communication.
2.  **Implement C2 Framework Logic:** Interact with the target C2 framework's API or database to retrieve operational data.
3.  **Data Translation:** Convert the C2 framework's data models into Harbinger's gRPC message formats (e.g., `ImplantRequest`, `TaskOutputRequest`).
4.  **Send Data to Harbinger:** Use the gRPC client to send the translated data to the Harbinger server.
5.  **Task Building (Optional):** If the C2 framework requires specific task formatting, the connector may need to build tasks before they are sent to the C2 server.

## Developing a Go-based Connector

The following sections provide a step-by-step guide to developing a custom Go connector, with examples from the Mythic connector (`go/cmd/mythic_go/main.go`).

### 1. Project Setup

Create a new Go project for your connector. You will need to import Harbinger's Protobuf definitions to interact with the gRPC server.

```
go get github.com/mandiant/harbinger/go/proto/v1
```

### 2. Main Application Structure

The main application file for your connector should handle configuration, establish the gRPC connection, and start the main processing logic.

```go
// main.go for your custom connector
package main

import (
    "context"
    "log"
    // ... other imports
    "google.golang.org/grpc"
    messagesv1 "github.com/mandiant/harbinger/go/proto/v1"
)

type CustomConnector struct {
    HarbingerClient messagesv1.HarbingerClient
    // ... other fields for C2 framework interaction
}

func main() {
    // 1. Load configuration (e.g., from environment variables or a config file)
    
    // 2. Establish gRPC connection to Harbinger
    conn, err := grpc.Dial("harbinger-grpc:50051", grpc.WithInsecure())
    if err != nil {
        log.Fatalf("did not connect: %v", err)
    }
    defer conn.Close()
    
    client := messagesv1.NewHarbingerClient(conn)

    // 3. Initialize your connector struct
    connector := &CustomConnector{
        HarbingerClient: client,
        // ... initialize other fields
    }

    // 4. Start the main processing loop
    ctx := context.Background()
    go connector.pollC2Framework(ctx)

    // ... wait for termination signal
}
```

### 3. Polling the C2 Framework

The core of the connector is the logic that polls the C2 framework for new data. This is typically done in a continuous loop within a goroutine.

The Mythic connector, for example, has separate goroutines for reading callbacks (implants), task outputs, and proxies from Mythic's data channels.

```go
// go/cmd/mythic_go/main.go
func (m *MythicBridge) read_callbacks(ctx context.Context) {
	for {
		select {
		case msg := <-m.callbackChannel:
			// Convert Mythic callback to Harbinger ImplantRequest
			implantReq := &messagesv1.ImplantRequest{
				C2ServerId:   m.C2ServerID,
				InternalId:   fmt.Sprintf("%d", msg.Id),
				// ... other fields
			}
			// Send to Harbinger
			m.HarbingerClient.SaveImplant(ctx, implantReq)
		case <-ctx.Done():
			return
		}
	}
}
```
Sources: [go/cmd/mythic_go/main.go:167-197](https://github.com/mandiant/harbinger/blob/main/go/cmd/mythic_go/main.go#L167-L197)

Your custom connector will need to implement similar logic to fetch data from your target C2 framework and convert it to the appropriate Harbinger Protobuf message.

### 4. Data Translation

A crucial step is translating the data models from your C2 framework into Harbinger's Protobuf messages. Harbinger's messages are defined in `go/proto/v1/messages.pb.go`.

Key messages to implement include:
- `ImplantRequest`: For new or updated implants.
- `TaskOutputRequest`: For output from executed tasks.
- `ProxyRequest`: For SOCKS or other proxy information.
- `FileRequest`: For file metadata.

You will need to map the fields from your C2's data structures to the fields in these Protobuf messages.

### 5. Task Building (Optional)

Some C2 frameworks may require tasks to be formatted in a specific way. Harbinger's `base_worker` package provides structs and interfaces for building tasks. The `BuildApolloTask` function in `go/cmd/mythic_go/apollo.go` is an excellent example of how to translate Harbinger's generic job arguments into a C2-specific format.

```go
// go/cmd/mythic_go/apollo.go
func BuildApolloTask(job base_worker.RunJob, file_ids []base_worker.InputFile) ([]base_worker.Task, error) {
	input_arguments := base_worker.HarbingerArguments{}
	err := json.Unmarshal([]byte(job.C2Job.Arguments), &input_arguments)
	// ... error handling ...

	command := job.C2Job.Command
	arguments := ""

	switch command {
	case "ps":
		// ... build 'ps' task for Apollo
	case "ls":
		arguments = input_arguments.Path
	// ... other cases
	}

	return []base_worker.Task{{Command: command, Arguments: arguments}}, nil
}
```
Sources: [go/cmd/mythic_go/apollo.go:42-106](https://github.com/mandiant/harbinger/blob/main/go/cmd/mythic_go/apollo.go#L42-L106)

Your connector may need a similar function to build tasks for your target C2 framework, which can then be sent to the C2 server for execution.

## Harbinger gRPC Service

The Harbinger gRPC service interface, which your connector will interact with, is defined in `go/proto/v1/messages_grpc.pb.go`.

```go
// go/proto/v1/messages_grpc.pb.go
type HarbingerClient interface {
	SaveImplant(ctx context.Context, in *ImplantRequest, opts ...grpc.CallOption) (*ImplantResponse, error)
	SaveProxy(ctx context.Context, in *ProxyRequest, opts ...grpc.CallOption) (*ProxyResponse, error)
	SaveFile(ctx context.Context, in *FileRequest, opts ...grpc.CallOption) (*FileResponse, error)
	SaveTaskOutput(ctx context.Context, in *TaskOutputRequest, opts ...grpc.CallOption) (*TaskOutputResponse, error)
	// ... other methods
}
```
Sources: [go/proto/v1/messages_grpc.pb.go:56-72](https://github.com/mandiant/harbinger/blob/main/go/proto/v1/messages_grpc.pb.go#L56-L72)

Your connector will use the `HarbingerClient` to call these methods on the Harbinger server, sending the translated data from your C2 framework.

## Python-side Integration

On the Python side, Harbinger uses a `Connector` class defined in `harbinger/src/harbinger/connectors/base.py` to manage interactions with gRPC-based connectors. While you may not need to modify the Python code for a new Go-based connector, understanding this class can be helpful.

```python
# harbinger/src/harbinger/connectors/base.py
class Connector:
    def __init__(self, host: str, port: int = 50051):
        self.channel = grpc.aio.insecure_channel(f"{host}:{port}")
        self.stub = messages_pb2_grpc.HarbingerStub(self.channel)
    
    # ... methods for interacting with the gRPC service
```
Sources: [harbinger/src/harbinger/connectors/base.py:32-54](https://github.com/mandiant/harbinger/blob/main/harbinger/src/harbinger/connectors/base.py#L32-L54)

This class is used by the Harbinger backend to send tasks to connectors and receive data from them.

## Conclusion

Extending Harbinger with a custom connector for a new C2 framework is a straightforward process thanks to its modular, gRPC-based architecture. By following the pattern of the existing Mythic connector, developers can create a robust bridge between Harbinger and their C2 framework of choice, enabling seamless integration and enhancing their operational capabilities. The key steps involve setting up a Go project, implementing the C2 polling and data translation logic, and using the Harbinger gRPC client to communicate with the core system.
