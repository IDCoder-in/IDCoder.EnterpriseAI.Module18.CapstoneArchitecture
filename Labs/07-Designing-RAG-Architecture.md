# Lab 07 – Designing the RAG Architecture

## 1. Context

The platform answers support questions from tenant documents. RAG must ingest packing notes, retrieve only the current tenant's passages, and generate a cited answer.

## 2. Goal

Create a .NET 10 console application named `CapstoneRagDesignLab`.

The application must print the RAG stages and a Northwind retrieval of `DOC-1` for `ORD-1001`.

## 3. Prerequisites

- .NET 10 SDK
- PowerShell or another terminal

```powershell
dotnet --version
```

This lab is self-contained.

## 4. Step-by-Step Practice

### Step 1 – Record the RAG architecture

```mermaid
flowchart LR
    Upload[Document upload] --> Chunk
    Chunk --> Embed
    Embed --> Index[(Tenant vector index)]
    Query --> Retrieve
    Index --> Retrieve
    Retrieve --> Generate
```

- Ingestion stores `tenantId`, `documentId`, and text.
- Retrieval filters by tenant before ranking.
- Generation answers only from retrieved text and cites `DOC-1`.
- Chat provider order: Groq, OpenAI, Ollama.
- Embedding provider order: OpenAI, otherwise Ollama `nomic-embed-text`.

### Step 2 – Create the project

```powershell
mkdir C:\LearnPath\Module18\Lab07
cd C:\LearnPath\Module18\Lab07
dotnet new console -n CapstoneRagDesignLab -f net10.0
cd CapstoneRagDesignLab
```

### Step 3 – Replace Program.cs

```csharp
Console.WriteLine("Stage: Ingest");
Console.WriteLine("Stage: Retrieve");
Console.WriteLine("Stage: Generate");
Console.WriteLine("Filter: tenantId=northwind");
Console.WriteLine("Retrieved: DOC-1 ORD-1001 Total 32.08");
Console.WriteLine("Citation: DOC-1");
Console.WriteLine("ChatOrder: Groq, OpenAI, Ollama");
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
Stage: Ingest
Stage: Retrieve
Stage: Generate
Filter: tenantId=northwind
Retrieved: DOC-1 ORD-1001 Total 32.08
Citation: DOC-1
ChatOrder: Groq, OpenAI, Ollama
```

## 7. Verification

1. Confirm the three RAG stages are printed.
2. Confirm retrieval is tenant-filtered and mentions `ORD-1001`.
3. Confirm the citation is `DOC-1`.
