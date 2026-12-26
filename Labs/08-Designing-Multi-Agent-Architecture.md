# Lab 08 – Designing the Multi-Agent Architecture

## 1. Context

Order operations need more than one agent. A supervisor routes work to billing, warehouse, and fulfilment specialists. Refunds pause for approval.

## 2. Goal

Create a .NET 10 console application named `CapstoneAgentDesignLab`.

The application must print the supervisor and specialists, plus the approval rule for `ORD-1001`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the multi-agent architecture

```mermaid
flowchart LR
    Supervisor --> Billing
    Supervisor --> Warehouse
    Supervisor --> Fulfilment
    Billing --> Approval
```

| Agent | Duty |
| --- | --- |
| Supervisor | route `ORD-1001` |
| Billing | return `32.08` |
| Warehouse | return `WH-NORTH` |
| Fulfilment | complete packing after approval |

Shared state stores `orderId`, `total`, and `approvalStatus`.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module18\Lab08
cd C:\LearnPath\Module18\Lab08
dotnet new console -n CapstoneAgentDesignLab -f net10.0
cd CapstoneAgentDesignLab
```

### Step 3 – Replace Program.cs

```csharp
Console.WriteLine("Agent: Supervisor");
Console.WriteLine("Agent: Billing");
Console.WriteLine("Agent: Warehouse");
Console.WriteLine("Agent: Fulfilment");
Console.WriteLine("State: ORD-1001 32.08 WH-NORTH");
Console.WriteLine("RefundRequiresApproval: True");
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
Agent: Supervisor
Agent: Billing
Agent: Warehouse
Agent: Fulfilment
State: ORD-1001 32.08 WH-NORTH
RefundRequiresApproval: True
```

## 7. Verification

1. Confirm the four agents are printed.
2. Confirm shared state contains `32.08`.
3. Confirm refund approval is required.
