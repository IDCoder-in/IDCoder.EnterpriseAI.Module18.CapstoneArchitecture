# Lab 11 – Designing Deployment and Monitoring Architecture

## 1. Context

The platform must deploy as containers, expose health checks, and emit logs, metrics, and traces. Alerts fire when order reads fail or RAG latency rises.

## 2. Goal

Create a .NET 10 console application named `DeploymentMonitoringLab`.

The application must print the deployment units, health path, and the signals used to monitor `ORD-1001` traffic.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the deployment and monitoring design

```mermaid
flowchart LR
    Pipeline --> Registry
    Registry --> Api[Order API]
    Registry --> Mcp[MCP server]
    Api --> Monitor[Logs metrics traces]
```

| Unit | Runtime |
| --- | --- |
| Order API | container |
| MCP server | container |
| Admin dashboard | static files or container |
| SQL, Redis, vector index | managed or container services |

Signals: request count, p95 latency, error rate, token usage, approval failures. Health path: `/health`. Correlation ID: `X-Correlation-Id`.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module18\Lab11
cd C:\LearnPath\Module18\Lab11
dotnet new console -n DeploymentMonitoringLab -f net10.0
cd DeploymentMonitoringLab
```

### Step 3 – Replace Program.cs

```csharp
Console.WriteLine("Unit: OrderApi");
Console.WriteLine("Unit: McpServer");
Console.WriteLine("Unit: AdminDashboard");
Console.WriteLine("HealthPath: /health");
Console.WriteLine("Signal: RequestCount");
Console.WriteLine("Signal: P95Latency");
Console.WriteLine("Signal: ErrorRate");
Console.WriteLine("Signal: TokenUsage");
Console.WriteLine("CorrelationHeader: X-Correlation-Id");
Console.WriteLine("Sample: ORD-1001 32.08");
```

### Step 4 – Build

```powershell
dotnet build
```

## 5. Execution

```powershell
dotnet run
```

## 6. Expected Output

```text
Unit: OrderApi
Unit: McpServer
Unit: AdminDashboard
HealthPath: /health
Signal: RequestCount
Signal: P95Latency
Signal: ErrorRate
Signal: TokenUsage
CorrelationHeader: X-Correlation-Id
Sample: ORD-1001 32.08
```

## 7. Verification

1. Confirm the three deployment units are printed.
2. Confirm `/health` and `X-Correlation-Id` are printed.
3. Confirm the sample line contains `32.08`.
