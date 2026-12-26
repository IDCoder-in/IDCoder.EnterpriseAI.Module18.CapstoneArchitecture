# Lab 03 – Creating Functional and Non-Functional Requirements

## 1. Context

User stories become testable requirements. Functional requirements describe platform behavior. Non-functional requirements describe security, isolation, latency, and operability.

## 2. Goal

Create a .NET 10 console application named `CapstoneRequirementsLab`.

The application must print functional and non-functional requirements for the Enterprise AI Operations Platform.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the requirements

**Functional**

- FR-1 Authenticate a tenant user.
- FR-2 Return `ORD-1001` total `32.08` for Northwind Retail.
- FR-3 Ingest a packing note and make it searchable.
- FR-4 Answer a RAG question with a citation.
- FR-5 Call an MCP order tool from an agent.
- FR-6 Require approval before a refund completes.

**Non-functional**

- NFR-1 Tenant isolation on every query.
- NFR-2 Cached order read p95 at most 200 ms.
- NFR-3 Audit approval and tool calls.
- NFR-4 No secrets in source control.
- NFR-5 Health endpoint for each API.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module18\Lab03
cd C:\LearnPath\Module18\Lab03
dotnet new console -n CapstoneRequirementsLab -f net10.0
cd CapstoneRequirementsLab
```

### Step 3 – Replace Program.cs

```csharp
string[] functional =
[
    "FR-1 Authenticate a tenant user",
    "FR-2 Return ORD-1001 total 32.08",
    "FR-3 Ingest a packing note",
    "FR-4 Answer a RAG question with a citation",
    "FR-5 Call an MCP order tool",
    "FR-6 Require refund approval"
];

string[] nonFunctional =
[
    "NFR-1 Tenant isolation",
    "NFR-2 Cached order read p95 <= 200 ms",
    "NFR-3 Audit approvals and tool calls",
    "NFR-4 No secrets in source control",
    "NFR-5 Health endpoint"
];

foreach (string item in functional) Console.WriteLine(item);
foreach (string item in nonFunctional) Console.WriteLine(item);
Console.WriteLine($"FunctionalCount: {functional.Length}");
Console.WriteLine($"NonFunctionalCount: {nonFunctional.Length}");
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
FR-1 Authenticate a tenant user
FR-2 Return ORD-1001 total 32.08
FR-3 Ingest a packing note
FR-4 Answer a RAG question with a citation
FR-5 Call an MCP order tool
FR-6 Require refund approval
NFR-1 Tenant isolation
NFR-2 Cached order read p95 <= 200 ms
NFR-3 Audit approvals and tool calls
NFR-4 No secrets in source control
NFR-5 Health endpoint
FunctionalCount: 6
NonFunctionalCount: 5
```

## 7. Verification

1. Confirm FR-2 contains `ORD-1001` and `32.08`.
2. Confirm tenant isolation is listed.
3. Confirm both counts are greater than three.
