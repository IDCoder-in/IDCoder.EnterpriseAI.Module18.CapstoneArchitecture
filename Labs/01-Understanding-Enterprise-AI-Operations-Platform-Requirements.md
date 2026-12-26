# Lab 01 – Understanding the Enterprise AI Operations Platform Requirements

## 1. Context

The Enterprise AI Operations Platform lets Northwind Retail, Contoso Cafe, and Fabrikam Foods operate orders, documents, and AI assistants in one system. Module 19 implements this platform. This lab records the business requirements that the later design labs use.

## 2. Goal

Create a .NET 10 console application named `PlatformRequirementsLab`.

The application must print the platform name, the three tenants, and the core capabilities, including order `ORD-1001` total `32.08`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the business requirements

**Platform:** Enterprise AI Operations Platform

**Tenants:** Northwind Retail, Contoso Cafe, Fabrikam Foods

**Business outcomes**

- Staff can read `ORD-1001` and see total `32.08`.
- Staff can ingest packing notes and ask grounded questions.
- Agents can look up orders through MCP tools.
- Refunds require human approval and an audit record.
- Each tenant sees only its own data.

**Out of scope for the first release**

- Public consumer storefront
- Custom model training

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module18\Lab01
cd C:\LearnPath\Module18\Lab01
dotnet new console -n PlatformRequirementsLab -f net10.0
cd PlatformRequirementsLab
```

### Step 3 – Replace Program.cs

```csharp
Console.WriteLine("Platform: Enterprise AI Operations Platform");
Console.WriteLine("Tenant: Northwind Retail");
Console.WriteLine("Tenant: Contoso Cafe");
Console.WriteLine("Tenant: Fabrikam Foods");
Console.WriteLine("Capability: Orders");
Console.WriteLine("Capability: Documents");
Console.WriteLine("Capability: RAG");
Console.WriteLine("Capability: Agents");
Console.WriteLine("Capability: MCP");
Console.WriteLine("Capability: Approval");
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
Platform: Enterprise AI Operations Platform
Tenant: Northwind Retail
Tenant: Contoso Cafe
Tenant: Fabrikam Foods
Capability: Orders
Capability: Documents
Capability: RAG
Capability: Agents
Capability: MCP
Capability: Approval
Sample: ORD-1001 32.08
```

## 7. Verification

1. Confirm the platform name is printed.
2. Confirm all three tenants are printed.
3. Confirm the sample line contains `ORD-1001` and `32.08`.
