# Gen-AI Cloud Advisor (AWS) Wiki

Welcome to the project wiki! This resource complements the main `README.md` with deeper technical details, implementation guides, and design rationale.

---

## 1. Development Philosophy

This project adopts a **dual-model approach** to cloud resource optimization, leveraging the strengths of both OpenAI and Google AI models. Our design principles include:

* **Model Consensus** - Decisions require agreement between AI systems
* **Explainable Recommendations** - All rightsizing suggestions include utilization evidence
* **Progressive Enhancement** - Start with cost visibility, build toward autonomous optimization

The project aims to democratize FinOps by making cloud cost optimization accessible through natural language.

For help, feature requests, or collaboration, contact **vishal.im@gmail.com**.

---

## 2. Development Setup & Testing

Beyond the basic setup in the README, here's how to properly test and develop:

```bash
# Setup test environment with mocked AWS responses
cp tests/fixtures/mock_aws_responses.json tests/fixtures/custom_test_case.json
# Edit the JSON for your test case

# Run targeted tests
python -m pytest backend/tests/test_rightsizer.py -v

# Generate test coverage report
python -m pytest --cov=backend --cov-report=html
```

---

## 3. Technical Components

### Data Flow Pipeline

The system operates through these sequential components:

1. **AWS Data Sources**
   - Cost & Usage Reports (CUR) - Daily granularity with resource tags
   - CloudWatch Metrics - CPU, memory, IOPS, network throughput
   - Trusted Advisor recommendations (future integration)

2. **Vector Store Implementation**
   - Embeddings generated using `sentence-transformers/all-MiniLM-L6-v2`
   - Qdrant collection structure:
     - `resources` - EC2/RDS instances with cost data
     - `metrics` - Performance data points
     - `recommendations` - Historical rightsizing decisions

3. **Dual-LLM Implementation**
   - Model roles:
     - **GPT-4o**: Primary resource utilization analyzer
     - **Gemini Pro**: Secondary validator with cost-efficiency focus
   - Communication protocol: Structured JSON between API layers

---

## 4. Configuration & Security

### Environment Variables

| Key                                           | Purpose                       | Recommended Setup                |
| --------------------------------------------- | ----------------------------- | -------------------------------- |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | Cost Explorer & CloudWatch    | IAM role with read-only access   |
| `AWS_REGION`                                  | Target region for API calls   | Default: `us-east-1`            |
| `OPENAI_API_KEY`                              | GPT-4o access                 | Organization-level API key       |
| `OPENAI_MODEL`                                | OpenAI model selection        | Default: `gpt-4o-2024-05-13`    |
| `GEMINI_API_KEY`                              | Gemini Pro access             | Google Cloud service account     |
| `GEMINI_MODEL`                                | Google model selection        | Default: `gemini-1.5-pro`       |
| `VECTOR_DB_HOST` / `VECTOR_DB_PORT`           | Qdrant connection             | Default: `localhost:6333`       |
| `VECTOR_DB_COLLECTION`                        | Qdrant collection name        | Default: `aws_resources`        |
| `API_URL`                                     | Streamlit → FastAPI endpoint  | Default: `http://localhost:8000` |

### API Authentication Setup

The FastAPI backend uses API key authentication. To generate a new key:

```bash
python -c "import secrets; print(f'API_KEY={secrets.token_urlsafe(32)}')" >> .env
```

---

## 5. Rightsizing Decision Logic

### Resource Evaluation Flow

1. **Data Collection Phase**
   - Gather 14-day history of CloudWatch metrics
   - Calculate p95 utilization across CPU, memory, disk, network

2. **Analysis Phase**
   - Both models receive identical data through async API calls
   - Analysis templates include current instance specs and utilization history
   - Results must include numerical evidence justifying the recommendation

3. **Consensus Mechanism**
   - First-level check: Do both models agree on action? If yes, proceed
   - Second-level check: Do justifications align? If no, default to KEEP
   - Conflict logging: All disagreements stored for model improvement

### Recommendation Types

| Verdict    | Criteria                                   | Action                       |
|------------|--------------------------------------------|-----------------------------|
| DOWNGRADE  | p95 utilization < 30% for 14 days         | Suggest smaller instance    |
| KEEP       | p95 utilization between 30-70%            | No action needed            |
| UPGRADE    | p95 utilization > 70% or any max > 90%    | Suggest larger instance     |

---

## 6. Project Structure

```
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                   # FastAPI entry point
│   │   └── services/
│   │       ├── __init__.py
│   │       ├── chat.py               # Natural language query processor
│   │       └── rightsizer.py         # Dual-model recommendation engine
│   └── tests/
│       ├── test_chat.py
│       └── test_rightsizer.py
├── docs/
│   ├── architecture.txt
│   ├── file_structure.md
│   └── roadmap.md                    # Future development plans
├── frontend/
│   └── app.py                        # Streamlit UI
├── ingest/
│   └── aws_cost_export.py            # Data collection and processing
├── .env.example                      # Template for configuration
├── .gitignore
├── docker-compose.yml                # Local development setup
├── LICENSE
├── README.md                         # Project overview
├── requirements.txt                  # Python dependencies
└── Wiki.md                           # This file - detailed documentation
```

## 7. Contributing Guidelines

1. **Development Workflow**
   - Fork the repository and create a feature branch
   - Write tests first (TDD approach encouraged)
   - Submit PR with clear description of changes
   - PRs require passing tests and code review

2. **Code Standards**
   - PEP 8 style guide for Python code
   - Type hints mandatory for all function signatures
   - Docstrings required for all functions and classes
   - Maximum 80% test coverage for new code

3. **Communication Channels**
   - GitHub Discussions for design questions
   - Issues for bug reports and feature requests
   - Direct support: [[vishal.im@gmail.com](mailto:vishal.im@gmail.com)](mailto:vishal.im@gmail.com)

---

## 8. Roadmap

For upcoming features and milestones, see [`[docs/roadmap.md](https://claude.ai/chat/docs/roadmap.md)`](docs/roadmap.md).

*Last updated May 2025*

© 2025 Vishal. Questions or feedback? Contact [[vishal.im@gmail.com](mailto:vishal.im@gmail.com)](mailto:vishal.im@gmail.com)