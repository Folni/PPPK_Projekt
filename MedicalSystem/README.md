# MedicalSystem - Custom ORM (PPPK Project Task)

## Technologies

- **C# / .NET 10** - application language and runtime
- **PostgreSQL 16** - relational database running in Docker
- **Npgsql** - PostgreSQL database driver
- **MyORM** - custom ORM library that does not use Entity Framework

## Project Structure

```text
MedicalSystem/
├── docker-compose.yml          # PostgreSQL container
├── MedicalSystem.sln
│
├── MyORM/                      # Custom ORM library
│   ├── Attributes/
│   │   ├── TableAttribute.cs
│   │   ├── ColumnAttribute.cs
│   │   ├── PrimaryKeyAttribute.cs
│   │   ├── ForeignKeyAttribute.cs
│   │   └── NavigationAttribute.cs
│   ├── Core/
│   │   ├── DbContext.cs
│   │   ├── DbSet.cs
│   │   └── ChangeTracker.cs
│   ├── Mapping/
│   │   └── EntityMapper.cs
│   ├── Migrations/
│   │   └── MigrationEngine.cs
│   └── Query/
│       └── WhereExpressionVisitor.cs
│
└── MedicalApp/                 # Console application
    ├── Data/
    │   └── MedicalDbContext.cs
    ├── Models/
    │   └── Models.cs
    ├── Repositories/
    │   ├── PatientService.cs
    │   ├── MedicalHistoryService.cs
    │   ├── PrescriptionService.cs
    │   ├── MedicationService.cs
    │   └── AppointmentService.cs
    ├── Services/
    │   ├── SeedService.cs
    │   └── ConsoleMenu.cs
    └── Program.cs
```

## Running the System

### 1. Prerequisites

- .NET 10 SDK
- Docker Desktop

### 2. Start PostgreSQL

```bash
docker compose up -d
```

Verify that the container is running:

```bash
docker ps
```

### 3. Run the application

```bash
cd MedicalApp
dotnet run
```

At startup, the application:

1. connects to PostgreSQL;
2. generates and applies migrations;
3. creates initial doctor records if needed;
4. opens the interactive console menu.

## Key ORM Features

### Reflection-based Mapping

`EntityMapper` reads entity metadata at runtime and uses it to generate SQL.

```csharp
var tableAttr = type.GetCustomAttribute<TableAttribute>();
var properties = type.GetProperties(BindingFlags.Public | BindingFlags.Instance);
```

### Declarative Attributes

Classes and properties are mapped using custom attributes:

```csharp
[Table("patients")]
public class Patient
{
    [PrimaryKey(AutoIncrement = true)]
    [Column("id")]
    public int Id { get; set; }

    [Column("oib", IsNullable = false, IsUnique = true)]
    public string OIB { get; set; }
}
```

### LINQ Expression Parsing

LINQ expressions are converted into SQL `WHERE` clauses.

```csharp
var patients = db.Patients
    .Where(p => p.LastName.Contains("Horvat") && p.Gender == "M")
    .OrderBy(p => p.DateOfBirth)
    .ToList();
```

This generates a query with filtering and ordering based on the entity metadata.

### Change Tracking

The change tracker stores a snapshot when an entity is loaded. Calling `Update` then sends only changed columns.

```csharp
var patient = db.Patients.FirstOrDefault(p => p.Id == 1);
patient.FirstName = "New name";

db.Patients.Update(patient);
```

### Eager Loading

Related entities can be loaded explicitly using `Include`:

```csharp
var prescriptions = db.Prescriptions
    .Where(p => p.PatientId == patientId)
    .Include("Medication")
    .ToList();
```

### Migrations

The migration engine compares database metadata with the entity definitions and can generate, apply, and roll back schema changes.

```csharp
migrationEngine.Apply("InitialMigration_v1", MedicalDbContext.AllEntityTypes);
migrationEngine.Rollback();
```

## Eager Loading vs. Lazy Loading

| | Eager Loading | Lazy Loading |
|---|---|---|
| When it occurs | Immediately with the main query | On first access to a navigation property |
| SQL queries | Main query plus related queries | May cause the N+1 problem |
| Usage | `.Include("Property")` | Automatic and transparent |
| Drawback | May load unnecessary data | N+1 problem for collections |

## ACID Properties in PostgreSQL

- **Atomicity** - PostgreSQL uses a Write-Ahead Log (WAL) to keep transaction changes consistent.
- **Consistency** - constraints such as primary keys, foreign keys, `UNIQUE`, and `NOT NULL` enforce integrity.
- **Isolation** - MVCC allows reads and writes to proceed without blocking each other in many scenarios.
- **Durability** - WAL records and checkpointers ensure that committed changes can survive a database restart.
