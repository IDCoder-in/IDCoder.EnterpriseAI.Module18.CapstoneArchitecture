# Lab 10 – Designing Security and Authorization

## 1. Context

The platform is multi-tenant. Authentication proves who the caller is. Authorization decides which tenant data and which actions that caller may use.

## 2. Goal

Create a .NET 10 console application named `SecurityDesignLab`.

The application must print the roles, show that a Northwind clerk can read `ORD-1001`, and show that a warehouse role cannot approve a refund.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the security design

| Role | Allowed |
| --- | --- |
| Clerk | read orders for the token tenant |
| Warehouse | read warehouse status |
| Approver | approve refunds |
| Admin | manage tenant users and documents |

Rules:

- Tokens carry `tenantId` and `role`.
- Every query filters by token tenant.
- Secrets come from environment variables or a vault, never from source.
- MCP refund tools require the Approver role.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module18\Lab10
cd C:\LearnPath\Module18\Lab10
dotnet new console -n SecurityDesignLab -f net10.0
cd SecurityDesignLab
```

### Step 3 – Replace Program.cs

```csharp
Console.WriteLine("Role: Clerk");
Console.WriteLine("Role: Warehouse");
Console.WriteLine("Role: Approver");
Console.WriteLine("Role: Admin");

string clerkTenant = "northwind";
string orderTenant = "northwind";
bool clerkCanRead = clerkTenant == orderTenant;
bool warehouseCanApprove = false;

Console.WriteLine($"ClerkReadsOrd1001: {clerkCanRead} 32.08");
Console.WriteLine($"WarehouseCanApprove: {warehouseCanApprove}");
Console.WriteLine("SecretSource: environment-or-vault");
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
Role: Clerk
Role: Warehouse
Role: Approver
Role: Admin
ClerkReadsOrd1001: True 32.08
WarehouseCanApprove: False
SecretSource: environment-or-vault
```

## 7. Verification

1. Confirm the four roles are printed.
2. Confirm the clerk can read `32.08`.
3. Confirm warehouse cannot approve a refund.
