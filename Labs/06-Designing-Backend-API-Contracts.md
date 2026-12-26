# Lab 06 – Designing Backend API Contracts

## 1. Context

Module 19 implements HTTP APIs from contracts. A contract names the method, path, headers, and response shape so the dashboard and tests can be written against the same surface.

## 2. Goal

Create a .NET 10 console application named `ApiContractsLab`.

The application must print the identity, order, document, RAG, and approval endpoints, including `GET /api/orders/ORD-1001`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the contracts

| Method | Path | Success |
| --- | --- | --- |
| POST | `/api/auth/token` | 200 with access token |
| GET | `/api/orders/ORD-1001` | 200 with total `32.08` |
| POST | `/api/documents` | 201 with document ID |
| POST | `/api/rag/query` | 200 with answer and citation |
| POST | `/api/approvals/{id}/approve` | 200 with approved status |
| GET | `/health` | 200 |

Required headers: `Authorization: Bearer <token>` and `X-Tenant-Id: northwind`.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module18\Lab06
cd C:\LearnPath\Module18\Lab06
dotnet new console -n ApiContractsLab -f net10.0
cd ApiContractsLab
```

### Step 3 – Replace Program.cs

```csharp
Console.WriteLine("POST /api/auth/token");
Console.WriteLine("GET /api/orders/ORD-1001");
Console.WriteLine("POST /api/documents");
Console.WriteLine("POST /api/rag/query");
Console.WriteLine("POST /api/approvals/{id}/approve");
Console.WriteLine("GET /health");
Console.WriteLine("Header: Authorization");
Console.WriteLine("Header: X-Tenant-Id");
Console.WriteLine("SampleTotal: 32.08");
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
POST /api/auth/token
GET /api/orders/ORD-1001
POST /api/documents
POST /api/rag/query
POST /api/approvals/{id}/approve
GET /health
Header: Authorization
Header: X-Tenant-Id
SampleTotal: 32.08
```

## 7. Verification

1. Confirm the order path contains `ORD-1001`.
2. Confirm the tenant header is printed.
3. Confirm the sample total is `32.08`.
