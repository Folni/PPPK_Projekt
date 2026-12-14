# BirdPipeline - PPPK Project Task (Project 2)

## Technologies

| Component | Technology |
|---|---|
| Language | Python 3.11 |
| NoSQL database | MongoDB 7 (Docker) |
| Object storage | MinIO (Docker, S3-compatible) |
| Message broker | Apache Kafka (Docker) |
| Orchestrator | Snakemake |
| CI/CD | GitHub Actions (manual trigger) |

## Pipeline Architecture

```text
aves.regoch.net ──> Step 1 ──> MongoDB (taxonomy)
                                      |
Kafka broker ──────> Step 2 ──> MongoDB (observations)
                                      |
audio/*.wav ───────> Step 3 ──> MinIO (audio + logs)
                         └──> MongoDB (classifications)
                                      |
                      Step 4 ──> output/bird_report.csv
                                      |
                      Step 5 ──> output/bird_report.png
```

## Setup and Running

### 1. Prerequisites

- Python 3.11+
- Docker Desktop
- Snakemake

### 2. Start the services

```bash
docker compose up -d
```

Verify that the containers are running:

```bash
docker ps
```

The following containers should be running:

- `bird_mongodb`
- `bird_minio`
- `bird_kafka`
- `bird_zookeeper`

### 3. Install Python dependencies

```bash
pip install -r requirements.txt
pip install snakemake
```

### 4. (Optional) Seed Kafka messages for testing

```bash
python scripts/step2_kafka.py --seed
```

### 5. Run the complete pipeline

```bash
snakemake --cores 1
```

### 6. Run with a fuzzy species filter

```bash
snakemake --cores 1 --config species_filter="Robin"
```

Or combine the filter with a custom threshold:

```bash
snakemake --cores 1 --config species_filter="Parus" fuzzy_threshold=60
```

### 7. Force all steps to run again

```bash
snakemake --cores 1 --forceall
```

## Running Individual Steps

```bash
python scripts/step1_taxonomy.py
python scripts/step2_kafka.py
python scripts/step3_audio.py
python scripts/step4_report.py --filter "Robin"
python scripts/step5_visualize.py
```

## MinIO Console

Open http://localhost:9001 in a browser.

- Username: `minioadmin`
- Password: `minioadmin`

## MongoDB

Connect with a MongoDB client such as MongoDB Compass:

```text
mongodb://localhost:27017
```

- Database: `bird_pipeline`
- Collections: `taxonomy`, `observations`, `classifications`

## GitHub Actions

The pipeline can be started manually:

1. Open the repository's **Actions** tab.
2. Select **Bird Pipeline**.
3. Click **Run workflow**.
4. Enter an optional `species_filter` and `fuzzy_threshold`.
5. Download the generated CSV report from the workflow artifacts.

## Project Structure

```text
BirdPipeline/
├── docker-compose.yml          # MongoDB, MinIO, Kafka, Zookeeper
├── config.yaml                 # URLs, bucket names, and other settings
├── requirements.txt            # Python dependencies
├── Snakefile                   # Pipeline orchestrator
├── audio/                      # .wav and .mp3 audio files
├── output/                     # Generated reports and visualizations
├── scripts/
│   ├── utils.py                # Shared configuration and connection helpers
│   ├── step1_taxonomy.py       # Fetch taxonomy data into MongoDB
│   ├── step2_kafka.py          # Consume Kafka observations into MongoDB
│   ├── step3_audio.py          # Upload audio to MinIO and classifications to MongoDB
│   ├── step4_report.py         # Generate a CSV report
│   └── step5_visualize.py      # Generate a PNG visualization
└── .github/
    └── workflows/
        └── pipeline.yml        # GitHub Actions workflow
```

## Key Concepts

### MongoDB

MongoDB is suitable for this project because:

- It supports a flexible schema.
- Each observation is stored as a document.
- It is effective for semi-structured and unstructured data.
- It reduces the need for complex joins in the reporting layer.

### MinIO

MinIO provides S3-compatible object storage for:

- Binary audio files
- Classification request and response logs

Each file is identified by a bucket and object name. Hash-based object names provide idempotence: the same file produces the same key.

### Kafka

Kafka is used as a publish/subscribe message broker:

- Ornithologists publish observation events.
- The pipeline consumes those events from a topic.
- JSON payloads can contain different biological fields.
- The consumer starts from the earliest available message.

### Fuzzy String Matching

The report uses Levenshtein-based matching for species names:

- `fuzz.ratio` compares complete strings.
- `fuzz.partial_ratio` allows substring matches.
- `fuzz.token_sort_ratio` ignores word order.
- A threshold of 70 means that 70% similarity is required.

For example, `Robin` can match `European Robin` or `American Robin`.

### Snakemake

Snakemake orchestrates the pipeline as a directed acyclic graph (DAG):

- Rules describe dependencies and outputs.
- A step runs only when its inputs are newer than its outputs.
- `--forceall` forces every step to run.
- Sentinel files created with `touch()` track completed steps.
