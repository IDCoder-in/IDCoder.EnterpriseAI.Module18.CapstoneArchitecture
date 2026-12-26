# Lab 04 – Designing the Overall System Architecture

## 1. Context

The platform needs a single picture before implementation. Clients reach a gateway. The gateway routes to identity, orders, documents, RAG, agents, and MCP. Shared services provide cache, database, and audit.

## 2. Goal

Create a .NET 10 console application named `SystemArchitectureLab`.

The application must print the major platform components and the `ORD-1001` sample total.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the architecture

```mermaid
flowchart LR
    Ui[Admin dashboard] --> Gateway
    Client[API client] --> Gateway
    Gateway --> Identity
    Gateway --> Orders
    Gateway --> Documents
    Gateway --> Rag
    Gateway --> Agents
    Agents --> Mcp
    Orders --> Sql[(SQL)]
    Documents --> Blob[(Blob)]
    Rag --> Vector[(Vector index)]
    Orders --> Redis[(Redis)]
```

| Component | Responsibility |
| --- | --- |
| Gateway | authentication, routing, rate limits |
| Identity | tenants and tokens |
| Orders | `ORD-1001` and totals |
| Documents | packing-note ingestion |
| RAG | grounded answers |
| Agents | multi-step work and approval |
| MCP | enterprise tools |

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module18\Lab04
cd C:\LearnPath\Module18\Lab04
dotnet new console -n SystemArchitectureLab -f net10.0
cd SystemArchitectureLab
```

### Step 3 – Replace Program.cs

```csharp
string[] components = ["Gateway", "Identity", "Orders", "Documents", "RAG", "Agents", "MCP", "SQL", "Redis", "Blob", "VectorIndex"];
foreach (string component in components)
{
    Console.WriteLine($"Component: {component}");
}

Console.WriteLine("Sample: ORD-1001 32.08");
Console.WriteLine($"ComponentCount: {components.Length}");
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
Component: Gateway
Component: Identity
Component: Orders
Component: Documents
Component: RAG
Component: Agents
Component: MCP
Component: SQL
Component: Redis
Component: Blob
Component: VectorIndex
Sample: ORD-1001 32.08
ComponentCount: 11
```

## 7. Verification

1. Confirm Gateway, Orders, RAG, Agents, and MCP are printed.
2. Confirm the sample total is `32.08`.
3. Confirm the component count is 11.
