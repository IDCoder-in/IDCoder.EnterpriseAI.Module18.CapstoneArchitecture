# Lab 02 – Identifying Actors and Defining User Stories

## 1. Context

The platform serves people and systems. Actors are the roles that use it. User stories capture what each actor needs, in a form the team can implement and test.

## 2. Goal

Create a .NET 10 console application named `ActorsStoriesLab`.

The application must print the actors and at least four user stories, including one story about `ORD-1001`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record actors and stories

**Actors**

| Actor | Goal |
| --- | --- |
| Store clerk | Read order totals |
| Warehouse operator | See packing location |
| Support agent | Ask grounded questions |
| Tenant admin | Manage users and documents |
| Approver | Approve refunds |
| Order API client | Call the HTTP API |

**User stories**

- As a store clerk, I can read `ORD-1001` and see `32.08`.
- As a warehouse operator, I can see that `ORD-1001` ships from `WH-NORTH`.
- As a support agent, I can ask for the `ORD-1001` total and receive a cited answer.
- As an approver, I can approve or deny a refund for `ORD-1001`.
- As a tenant admin, I can upload a packing note for my tenant only.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module18\Lab02
cd C:\LearnPath\Module18\Lab02
dotnet new console -n ActorsStoriesLab -f net10.0
cd ActorsStoriesLab
```

### Step 3 – Replace Program.cs

```csharp
string[] actors = ["StoreClerk", "WarehouseOperator", "SupportAgent", "TenantAdmin", "Approver", "OrderApiClient"];
string[] stories =
[
    "Store clerk reads ORD-1001 total 32.08",
    "Warehouse operator sees WH-NORTH for ORD-1001",
    "Support agent asks a grounded ORD-1001 question",
    "Approver approves or denies an ORD-1001 refund",
    "Tenant admin uploads a packing note for one tenant"
];

foreach (string actor in actors)
{
    Console.WriteLine($"Actor: {actor}");
}

foreach (string story in stories)
{
    Console.WriteLine($"Story: {story}");
}

Console.WriteLine($"ActorCount: {actors.Length}");
Console.WriteLine($"StoryCount: {stories.Length}");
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
Actor: StoreClerk
Actor: WarehouseOperator
Actor: SupportAgent
Actor: TenantAdmin
Actor: Approver
Actor: OrderApiClient
Story: Store clerk reads ORD-1001 total 32.08
Story: Warehouse operator sees WH-NORTH for ORD-1001
Story: Support agent asks a grounded ORD-1001 question
Story: Approver approves or denies an ORD-1001 refund
Story: Tenant admin uploads a packing note for one tenant
ActorCount: 6
StoryCount: 5
```

## 7. Verification

1. Confirm the actors are printed.
2. Confirm at least four user stories are printed.
3. Confirm one story mentions `ORD-1001`.
