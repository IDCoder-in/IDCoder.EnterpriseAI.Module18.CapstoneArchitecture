# Lab 09 – Designing MCP Integrations

## 1. Context

Agents should call enterprise tools through MCP instead of embedding every integration in the prompt. The platform hosts an order MCP server with tools, resources, and prompts.

## 2. Goal

Create a .NET 10 console application named `CapstoneMcpDesignLab`.

The application must print the MCP server, the `get_order_total` tool, and the `ORD-1001` resource.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the MCP design

| Capability | Name | Result |
| --- | --- | --- |
| Tool | `get_order_total` | `32.08` for `ORD-1001` |
| Resource | `order://ORD-1001` | order JSON |
| Prompt | `summarize_order` | grounded summary |

The MCP HTTP endpoint requires a bearer token. Warehouse roles cannot call refund tools.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module18\Lab09
cd C:\LearnPath\Module18\Lab09
dotnet new console -n CapstoneMcpDesignLab -f net10.0
cd CapstoneMcpDesignLab
```

### Step 3 – Replace Program.cs

```csharp
Console.WriteLine("Server: OrderMcp");
Console.WriteLine("Tool: get_order_total");
Console.WriteLine("Resource: order://ORD-1001");
Console.WriteLine("Prompt: summarize_order");
Console.WriteLine("Auth: Bearer");
Console.WriteLine("SampleTotal: 32.08");
Console.WriteLine("WarehouseRefundAllowed: False");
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
Server: OrderMcp
Tool: get_order_total
Resource: order://ORD-1001
Prompt: summarize_order
Auth: Bearer
SampleTotal: 32.08
WarehouseRefundAllowed: False
```

## 7. Verification

1. Confirm the tool, resource, and prompt are printed.
2. Confirm the sample total is `32.08`.
3. Confirm warehouse refund is not allowed.
