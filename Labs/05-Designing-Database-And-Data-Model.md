# Lab 05 – Designing the Database and Data Model

## 1. Context

The platform stores tenants, users, orders, documents, approvals, and audit records. Every business row carries a tenant ID.

## 2. Goal

Create a .NET 10 console application named `DataModelLab`.

The application must print the core tables and a sample `ORD-1001` row with total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the data model

| Table | Key columns |
| --- | --- |
| Tenants | `TenantId`, `Name` |
| Users | `UserId`, `TenantId`, `Role` |
| Orders | `TenantId`, `OrderId`, `Customer`, `Total` |
| OrderLines | `TenantId`, `OrderId`, `Sku`, `Price` |
| Documents | `TenantId`, `DocumentId`, `Title` |
| Approvals | `TenantId`, `ApprovalId`, `OrderId`, `Status` |
| AuditEvents | `TenantId`, `EventId`, `Action`, `At` |

Sample order: tenant `northwind`, `ORD-1001`, `Northwind Retail`, `32.08`.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module18\Lab05
cd C:\LearnPath\Module18\Lab05
dotnet new console -n DataModelLab -f net10.0
cd DataModelLab
```

### Step 3 – Replace Program.cs

```csharp
string[] tables = ["Tenants", "Users", "Orders", "OrderLines", "Documents", "Approvals", "AuditEvents"];
foreach (string table in tables)
{
    Console.WriteLine($"Table: {table}");
}

Console.WriteLine("Row: northwind ORD-1001 Northwind Retail 32.08");
Console.WriteLine("Line: ORD-1001 SKU-TEA 12.50");
Console.WriteLine("Line: ORD-1001 SKU-MUG 7.08");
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
Table: Tenants
Table: Users
Table: Orders
Table: OrderLines
Table: Documents
Table: Approvals
Table: AuditEvents
Row: northwind ORD-1001 Northwind Retail 32.08
Line: ORD-1001 SKU-TEA 12.50
Line: ORD-1001 SKU-MUG 7.08
```

## 7. Verification

1. Confirm the seven tables are printed.
2. Confirm the sample order total is `32.08`.
3. Confirm both order lines are printed.
