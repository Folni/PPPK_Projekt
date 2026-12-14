# PPPK Projects

This repository contains two independent course projects:

1. **BirdPipeline** - a distributed Python pipeline for bird taxonomy, observations, audio classification, reporting, and visualization.
2. **MedicalSystem** - a C# console application for managing medical records through a custom-built ORM.

The projects demonstrate different data-processing and persistence approaches:

- BirdPipeline combines MongoDB, Apache Kafka, MinIO, Docker, and Snakemake.
- MedicalSystem combines PostgreSQL, Npgsql, reflection, LINQ expression parsing, migrations, and a custom ORM.

## Repository Structure

```text
PPPK_Projekt/
├── BirdPipeline/       # Python bird data pipeline
├── MedicalSystem/      # C# medical system and custom ORM
└── .github/workflows/  # Repository-level Bird Pipeline workflow
```

## Prerequisites

Before reproducing the projects, install:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) with Docker Compose
- [Python 3.11+](https://www.python.org/downloads/)
- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- Git

Verify the main tools:

```bash
git --version
docker --version
docker compose version
python --version
dotnet --version
```

## Project 1: BirdPipeline

### Overview

BirdPipeline processes bird-related data through five automated steps:

1. Download taxonomy data and store it in MongoDB.
2. Seed and consume bird observation messages through Kafka.
3. Process audio files, upload them to MinIO, call the bird classification API, and store classifications in MongoDB.
4. Join taxonomy and classification data and generate a CSV report.
5. Generate a PNG visualization from the report.

### Technologies

- Python 3.11
- MongoDB 7
- Apache Kafka
- Zookeeper
- MinIO
- Snakemake
- Pandas and Matplotlib
- Docker Compose
- GitHub Actions

### Architecture

```text
Aves API
   |
   v
Taxonomy step -----> MongoDB taxonomy collection

Kafka topic
   |
   v
Observation step --> MongoDB observations collection

Audio files --> Classification step --> MinIO
                         |
                         v
                  MongoDB classifications
                         |
                         v
CSV report --> PNG visualization
```

### Start the Infrastructure

From the repository root:

```bash
cd BirdPipeline
docker compose up -d
```

The infrastructure exposes:

| Service | Address | Credentials |
|---|---|---|
| MongoDB | `localhost:27017` | No authentication configured |
| MinIO API | `http://localhost:9000` | `minioadmin` / `minioadmin` |
| MinIO Console | `http://localhost:9001` | `minioadmin` / `minioadmin` |
| Kafka | `localhost:9092` | No authentication configured |

Verify the containers:

```bash
docker ps
```

Expected containers include `bird_mongodb`, `bird_minio`, `bird_kafka`, and `bird_zookeeper`.

### Install the Python Dependencies

```bash
pip install -r requirements.txt
```

Snakemake is included in `requirements.txt`. On Windows, run the commands from PowerShell or Command Prompt.

### Seed Test Data

Send five sample observations to the Kafka topic:

```bash
python scripts/step2_kafka.py --seed
```

Then run the complete pipeline:

```bash
snakemake --cores 1
```

Snakemake executes only steps whose outputs are missing or outdated. To force every step to run:

```bash
snakemake --cores 1 --forceall
```

### Run Individual Steps

```bash
python scripts/step1_taxonomy.py
python scripts/step2_kafka.py
python scripts/step3_audio.py
python scripts/step4_report.py
python scripts/step5_visualize.py
```

### Species Filtering

The report supports fuzzy matching for species names:

```bash
snakemake --cores 1 --config species_filter="Robin"
```

The fuzzy threshold is configurable and accepts values from 0 to 100:

```bash
snakemake --cores 1 --config species_filter="Parus" fuzzy_threshold=60
```

A threshold of 70 normally requires a close match. `thefuzz` performs ratio, partial-ratio, and token-sort-ratio comparisons.

### Generated Results

After a successful run:

- `output/bird_report.csv` contains aggregated bird classifications.
- `output/bird_report.png` contains the generated visualization.

MongoDB collections:

- `bird_pipeline.taxonomy`
- `bird_pipeline.observations`
- `bird_pipeline.classifications`

MinIO buckets:

- `audio-files`
- `classification-logs`

Stop the pipeline infrastructure:

```bash
docker compose down
```

To also remove stored MongoDB and MinIO data:

```bash
docker compose down -v
```

### Run BirdPipeline in GitHub Actions

A workflow is available in `.github/workflows/pipeline.yml` and `BirdPipeline/.github/workflows/pipeline.yml`.

1. Push the repository to GitHub.
2. Open **Actions**.
3. Select **Bird Pipeline**.
4. Click **Run workflow**.
5. Enter an optional species filter and fuzzy threshold.
6. Download `bird-pipeline-results` from the completed workflow artifacts.

## Project 2: MedicalSystem

### Overview

MedicalSystem is a C# console application for managing:

- patients;
- medical histories;
- medications;
- prescriptions;
- appointments;
- doctors and specializations;
- database migrations.

The application uses `MyORM`, a custom ORM implemented without Entity Framework. `MyORM` uses Npgsql, reflection, attributes, LINQ expression parsing, change tracking, navigation properties, and migrations.

### Technologies

- C# and .NET 10
- PostgreSQL 16
- Npgsql 8
- Docker Compose
- Custom reflection-based ORM

### Data Model

The main entities are:

- `Patient`
- `Doctor`
- `Medication`
- `Prescription`
- `MedicalHistory`
- `Appointment`

Foreign-key relationships connect prescriptions, medical histories, and appointments to patients and doctors.

### Start PostgreSQL

From the repository root:

```bash
cd MedicalSystem
docker compose up -d
```

PostgreSQL is published on host port `5433`:

- Host: `localhost`
- Port: `5433`
- Database: `medical_db`
- Username: `admin`
- Password: `admin123`

Verify the container:

```bash
docker ps
```

### Run the Console Application

```bash
cd MedicalApp
dotnet run
```

At startup, the application:

1. opens a PostgreSQL connection;
2. compares entity metadata with database metadata;
3. applies the initial migration;
4. seeds initial doctor records when needed;
5. opens the main console menu.

The menu supports patient management, history, prescriptions, medication, appointments, doctors, and migration operations.

### Build and Run Through the Solution

From `MedicalSystem`:

```bash
dotnet restore MedicalSystem.sln
dotnet build MedicalSystem.sln
dotnet run --project MedicalApp/MedicalApp.csproj
```

### Custom ORM Features

`MyORM` demonstrates:

- entity-to-table mapping using attributes;
- primary-key and foreign-key metadata;
- reflection-based SQL construction;
- LINQ `Where` expressions converted to SQL;
- eager loading through `Include`;
- change tracking for modified properties;
- migration generation and rollback;
- Npgsql-backed PostgreSQL access.

Example entity mapping:

```csharp
[Table("patients")]
public class Patient
{
    [PrimaryKey(AutoIncrement = true)]
    [Column("id")]
    public int Id { get; set; }

    [Column("first_name", IsNullable = false)]
    public string FirstName { get; set; } = "";
}
```

Stop the database infrastructure:

```bash
docker compose down
```

To remove the PostgreSQL volume and reset all medical data:

```bash
docker compose down -v
```

## Clean Reproduction Checklist

To reproduce both projects on a clean machine:

```bash
# 1. Clone the repository
git clone <repository-url>
cd PPPK_Projekt

# 2. Start and run BirdPipeline
cd BirdPipeline
docker compose up -d
pip install -r requirements.txt
python scripts/step2_kafka.py --seed
snakemake --cores 1
cd ..

# 3. Start and run MedicalSystem
cd MedicalSystem
docker compose up -d
cd MedicalApp
dotnet run
```

## Troubleshooting

### Docker ports are already in use

Stop services that use ports `27017`, `9000`, `9001`, `9092`, `2181`, or `5433`, then restart the Compose services.

### Kafka has no observations

Run this command from `BirdPipeline`:

```bash
python scripts/step2_kafka.py --seed
```

The consumer uses Kafka's earliest offset setting and may need the broker to finish initializing before it seeds or consumes messages.

### MedicalSystem cannot connect to PostgreSQL

Confirm that `medical_postgres` is running and that the connection settings match:

```text
localhost:5433
medical_db
admin
admin123
```

### Snakemake reports that a step is already complete

Use:

```bash
snakemake --cores 1 --forceall
```

### Reset all generated local data

BirdPipeline:

```bash
cd BirdPipeline
docker compose down -v
```

MedicalSystem:

```bash
cd MedicalSystem
docker compose down -v
```
