# AI-Financial-Research-and-Intelligence-Assistant
An AI-powered financial research system built with Retrieval-Augmented Generation (RAG). It analyses corporate annual reports, retrieves relevant financial information, answers research questions, extracts financial metrics, compares company performance, and identifies disclosed financial risks.
The project combines Google's Gemini 2.5 Flash model, Sentence Transformers, PyMuPDF, NumPy, and Pandas to create an interactive financial document intelligence system.

## 1. Project Overview

Financial annual reports contain large volumes of information, including revenue, operating expenses, profitability, cash flows, assets, liabilities, business segments, and risk disclosures.

Manually reviewing several annual reports to answer specific financial questions is time-consuming.

The AI Financial Research and Intelligence Assistant addresses this challenge by processing multiple annual reports and providing an interface for querying and analysing their contents.

The system uses Retrieval-Augmented Generation to retrieve relevant passages from uploaded documents before generating answers with Gemini.

It also supports company-specific research, financial metric extraction, cross-company comparisons, financial risk analysis, and report summarisation.

## 2. Project Objectives

The main objectives are to:

- Automate the extraction of information from corporate annual reports.
- Build a semantic search system for financial documents.
- Develop an AI-powered financial question-answering assistant.
- Extract important financial metrics from annual reports.
- Analyse company financial performance.
- Compare financial information across multiple companies.
- Identify financial and operational risks disclosed by companies.
- Generate structured financial research summaries.
- Provide source document and page references for retrieved evidence.
- Evaluate the basic retrieval performance of the system.

## 3. Companies and Documents

The project uses five corporate annual reports:

| Company | Document |
|---|---|
| Apple | 2025 Annual Report |
| NVIDIA | 2025 Annual Report |
| Tesla | 2025 Annual Report |
| Microsoft | 2025 Annual Report |
| Amazon | 2025 Annual Report |

These documents provide financial and operational information for the respective companies.

Important: The companies have different fiscal year-end dates. Their 2025 annual reports do not necessarily cover identical reporting periods. Financial comparisons must account for these differences.

## 4. Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Google Colab | Development environment |
| Google Gemini 2.5 Flash | Financial question answering and analysis |
| Google Gen AI SDK | Gemini API integration |
| Sentence Transformers | Text embedding generation |
| all-MiniLM-L6-v2 | Embedding model |
| PyMuPDF | PDF text extraction |
| NumPy | Numerical operations and embedding storage |
| Pandas | Data processing and metadata management |
| Scikit-learn | Cosine similarity and semantic retrieval |
| IPyWidgets | Interactive research interface |
| JSON | Structured financial outputs and document storage |

## 5. System Architecture

The system follows a Retrieval-Augmented Generation architecture.

### Processing Pipeline

```text
Corporate Annual Reports (PDF)
              |
              v
       PDF Upload System
              |
              v
       Text Extraction
          (PyMuPDF)
              |
              v
        Text Cleaning
              |
              v
       Document Chunking
              |
              v
     Metadata Preservation
      (Source and Page)
              |
              v
      Embedding Generation
    (Sentence Transformers)
              |
              v
       NumPy Embedding Store
              |
              v
        Semantic Retrieval
       (Cosine Similarity)
              |
              v
       Relevant Context
              |
              v
       Gemini 2.5 Flash
              |
              v
       Financial Analysis
              |
              v
       Results and Citations
```

## 6. Core Features

### 6.1 Multiple PDF Document Upload

The system accepts multiple corporate annual reports in PDF format.

Users upload documents directly into Google Colab.

The system identifies uploaded PDF files and verifies that the documents are not empty before processing.

### 6.2 PDF Text Extraction

PyMuPDF extracts text from each uploaded annual report.

The extraction process operates page by page.

Each extracted record retains:

- Source filename
- Page number
- Extracted text

Preserving document and page information supports source attribution during retrieval and answer generation.

### 6.3 Text Cleaning

The system cleans extracted text by:

- Removing unnecessary whitespace.
- Normalising line breaks.
- Removing unsupported characters.
- Preparing text for chunking and embedding generation.

### 6.4 Document Chunking

Large annual reports are divided into smaller text segments.

The implementation uses:

- Chunk size: 1,200 characters
- Chunk overlap: 200 characters

Overlapping chunks help retain context across adjacent text segments.

Each chunk receives:

- A unique chunk ID
- Source filename
- Page number
- Chunk number
- Text content

### 6.5 Embedding Generation

The system uses the Sentence Transformers model:

`sentence-transformers/all-MiniLM-L6-v2`

The model converts document chunks into numerical vector representations.

These embeddings capture semantic information and support similarity-based document retrieval.

Embeddings are normalised before storage.

### 6.6 Semantic Search and Retrieval

The system uses cosine similarity to identify document chunks relevant to a user's question.

The retrieval process:

1. Converts the user's question into an embedding.
2. Compares the question embedding with stored document embeddings.
3. Calculates cosine similarity scores.
4. Ranks document chunks by similarity.
5. Returns the most relevant passages.

Users can also restrict retrieval to a particular company.

The implementation uses NumPy arrays and Scikit-learn rather than a dedicated vector database.

### 6.7 AI Financial Question Answering

Gemini 2.5 Flash generates answers using the retrieved document passages.

The system instructs Gemini to:

- Use the retrieved annual report evidence.
- Cite source filenames and page numbers.
- Avoid inventing financial figures.
- Preserve currencies and reporting units.
- Distinguish reported figures from calculated figures.
- Identify insufficient evidence.
- Explain financial terminology clearly.
- Avoid personalised investment advice.

### 6.8 Company-Specific Financial Research

Users can investigate individual companies.

The system supports research on:

- Apple
- NVIDIA
- Tesla
- Microsoft
- Amazon

Company-specific analysis retrieves relevant passages from the selected company's annual report.

### 6.9 Financial Metric Extraction

The system uses Gemini to identify important financial metrics from retrieved annual report passages.

The requested metrics include:

| Financial Metric | Description |
|---|---|
| Total Revenue | Total reported revenue |
| Cost of Revenue | Direct costs associated with revenue |
| Gross Profit | Revenue less cost of revenue |
| Operating Income | Income from operating activities |
| Net Income | Reported profit after expenses and taxes |
| Total Assets | Total reported assets |
| Total Liabilities | Total reported liabilities |
| Operating Cash Flow | Cash generated from operating activities |
| Capital Expenditure | Spending on long-term assets |
| Free Cash Flow | Cash flow measure requiring consistent definition |

The system returns structured JSON containing:

- Company name
- Reporting period
- Currency
- Reporting unit
- Extracted financial metrics
- Source filenames
- Page references
- Missing metrics

Missing values are marked as unavailable rather than intentionally fabricated.

Important: These values are AI-extracted from retrieved text. They require verification against the original financial statements, especially when PDF table extraction loses column alignment.

### 6.10 Cross-Company Financial Comparison

The system compares the five companies using retrieved annual report evidence.

Supported comparison areas include:

- Revenue
- Profitability
- Operating cash flow
- Business segments
- Financial risks
- Operational risks

The comparison prompt instructs Gemini to identify reporting periods and currencies.

It also instructs the model not to treat different fiscal years as identical reporting periods.

### 6.11 Financial Report Summarisation

The system generates structured financial research summaries for individual companies.

Each summary covers:

1. Business overview
2. Revenue performance
3. Profitability
4. Cash flow
5. Business segments
6. Financial risks
7. Operational risks
8. Management outlook
9. Important disclosures

Summaries rely on retrieved passages. They are subject to the retrieval and context limitations described below.

### 6.12 Financial Risk Analysis

The system searches annual reports for disclosed financial and operational risks.

Its analysis focuses on:

- Market risks
- Competition
- Liquidity risks
- Debt and financing risks
- Regulatory risks
- Supply chain risks
- Technology risks
- Business concentration risks

The generated analysis includes source and page references where available.

### 6.13 Interactive Research Interface

IPyWidgets provides an interactive interface inside Google Colab.

Users can:

1. Select a company.
2. Enter a financial research question.
3. Run the analysis.
4. View the generated response.

The interface makes the system easier to test without repeatedly editing Python functions.

### 6.14 Retrieval Evaluation

The project includes a basic retrieval evaluation process.

It tests questions about:

- Revenue
- Net income
- Operating cash flow
- Financial risks
- Business segments
- Capital expenditure

The system records:

- Research question
- Average similarity score
- Number of retrieved chunks

This provides a basic view of retrieval behaviour.

It does not measure answer correctness, factual consistency, or citation entailment.

### 6.15 Output Storage

The system saves processed information and generated outputs.

| Output File | Description |
|---|---|
| `financial_document_chunks.json` | Extracted and chunked document content |
| `financial_embeddings.npy` | Numerical document embeddings |
| `financial_document_metadata.csv` | Document metadata |
| `financial_metrics.json` | Extracted financial metrics |
| `company_summaries.json` | Generated company summaries |

These files support reuse of processed data without repeating every processing step.

## 7. Installation and Setup

### Requirements

- Google account
- Google Colab
- Gemini API key
- Five corporate annual reports in PDF format
- Internet connection

### Step 1: Open Google Colab

Create a new notebook named:

`AI_Financial_Research_Intelligence_Assistant.ipynb`

### Step 2: Install dependencies

```python
%pip install -q \
    google-genai \
    sentence-transformers \
    pymupdf \
    numpy \
    pandas \
    scikit-learn \
    ipywidgets
```

### Step 3: Configure the Gemini API

```python
from getpass import getpass
from google import genai

GEMINI_API_KEY = getpass("Enter your Gemini API key: ")

client = genai.Client(
    api_key=GEMINI_API_KEY
)

GEMINI_MODEL = "gemini-2.5-flash"
```

Obtain your API key through Google AI Studio.

Keep your API key private. Do not commit it to GitHub.

### Step 4: Upload annual reports

Upload the five PDF annual reports through the Colab file upload interface.

### Step 5: Run the notebook

Execute the notebook cells sequentially.

The notebook performs:

- PDF processing
- Text extraction
- Text cleaning
- Chunking
- Embedding generation
- Semantic retrieval
- Gemini integration
- Financial analysis
- Output generation

## 8. Example Research Questions

The following questions demonstrate the system's intended use.

### Company-Specific Research

- What were Apple's major sources of revenue?
- Analyse NVIDIA's revenue growth and profitability.
- What financial risks did Tesla disclose?
- How did Microsoft's cloud business contribute to its financial performance?
- What are Amazon's major business segments?

### Financial Metric Extraction

- What was Apple's total revenue?
- What was NVIDIA's operating income?
- What was Microsoft's net income?
- What were Tesla's operating cash flows?
- What were Amazon's total assets?

### Comparative Financial Analysis

- Compare Microsoft and NVIDIA using revenue growth, operating income and cash flow.
- Compare the business models of Apple, Microsoft and Amazon.
- Which company reported the highest revenue in its respective reporting period?
- What financial risks are shared by the five companies?

### Risk Analysis

- What liquidity risks did the companies disclose?
- What regulatory risks affect their operations?
- What supply chain risks appear in the annual reports?
- What risks did management identify in relation to competition?

## 9. Evaluation Approach

The project includes a basic retrieval evaluation using cosine similarity.

The evaluation process checks whether the semantic retrieval system returns passages with a high similarity to selected financial questions.

Example:

```python
evaluation_questions = [
    "What was the company's total revenue?",
    "What was the company's net income?",
    "What were the company's operating cash flows?",
    "What financial risks did management disclose?",
    "What were the company's major business segments?",
    "What were the company's capital expenditures?"
]
```

The results are stored in a Pandas DataFrame.

Further evaluation should include:

- Retrieval precision
- Retrieval recall
- Mean Reciprocal Rank
- Normalised Discounted Cumulative Gain
- Answer correctness
- Faithfulness to retrieved evidence
- Citation accuracy

These advanced evaluation methods are future improvements, not implemented evaluation features.

## 10. Limitations

### PDF Table Extraction

PyMuPDF extracts text from PDF pages. Complex financial tables sometimes lose their original row and column relationships during extraction.

This affects the reliability of automated financial metric extraction.

### General-Purpose Embedding Model

The project uses `all-MiniLM-L6-v2`, a general-purpose embedding model.

It is not specifically trained for financial terminology or financial document retrieval.

### Character-Based Chunking

The current implementation divides text by character count.

It does not fully understand financial statement structures, table boundaries, headings, or accounting sections.

### Retrieval Accuracy

Cosine similarity identifies semantically related passages. A high similarity score does not guarantee factual relevance.

### Context Limitations

Some analysis functions retrieve a limited number of chunks. Important information outside the retrieved passages may be omitted.

### AI-Generated Responses

Gemini generates answers based on retrieved evidence. The model might misinterpret financial terminology, overlook important qualifications, or produce incorrect calculations.

### Financial Metric Verification

Extracted financial metrics require verification against the original annual reports.

### Fiscal Year Differences

The companies use different fiscal reporting periods.

Direct comparisons require attention to reporting dates, currencies, units, accounting policies, and business structures.

## 11. Future Improvements

The following features are potential extensions of the project.

- Financial table extraction using specialised document-processing tools.
- Integration of a financial-domain embedding model.
- Structure-aware chunking for financial statements.
- Hybrid search combining keyword and semantic retrieval.
- Reranking retrieved passages.
- Automated financial ratio calculations.
- Year-over-year financial performance analysis.
- Revenue growth and profitability dashboards.
- Cash flow trend visualisations.
- Financial anomaly detection.
- Citation validation against original document passages.
- RAG evaluation using RAGAS or other evaluation frameworks.
- Streamlit deployment.
- Database-backed document storage.
- Exportable PDF and Excel financial research reports.
- Historical annual report comparison.

## 12. Responsible AI and Data Integrity

This project is designed for financial research, document analysis, and educational purposes.

It does not provide personalised investment recommendations.

Users should:

- Verify important financial figures against original annual reports.
- Check reporting periods before comparing companies.
- Preserve the original currencies and units.
- Review source citations before relying on generated answers.
- Avoid treating AI-generated summaries as audited financial statements.
- Recognise that disclosed risks do not represent every possible business risk.

## 13. Skills Demonstrated

This project demonstrates practical experience in:

- Python programming
- Generative AI
- Large Language Models
- Retrieval-Augmented Generation
- Semantic search
- Natural Language Processing
- Text embeddings
- Vector similarity search
- PDF document processing
- Financial document intelligence
- Prompt engineering
- API integration
- Data extraction
- Structured JSON generation
- Data processing with Pandas
- Numerical computing with NumPy
- AI system evaluation
- Interactive notebook development

## 14. Project Structure

The recommended GitHub repository structure is:

```text
AI-Financial-Research-Intelligence-Assistant/
│
├── AI_Financial_Research_Intelligence_Assistant.ipynb
│
├── README.md
│
├── outputs/
│   ├── financial_document_chunks.json
│   ├── financial_embeddings.npy
│   ├── financial_document_metadata.csv
│   ├── financial_metrics.json
│   └── company_summaries.json
│
├── screenshots/
│   ├── document_upload.png
│   ├── financial_research.png
│   ├── company_comparison.png
│   └── financial_metrics.png
│
└── requirements.txt
```

The annual report PDFs are not included in this structure. They remain external source documents.

Do not upload API keys, private credentials, or restricted documents to the repository.

## 15. Conclusion

The AI Financial Research and Intelligence Assistant demonstrates how Retrieval-Augmented Generation and large language models support financial document research.

By combining PDF processing, semantic retrieval, financial metric extraction, and Gemini-powered analysis, the system provides a practical approach to querying and comparing information across multiple corporate annual reports.

The project also demonstrates important considerations in financial AI development, including source attribution, fiscal period differences, numerical accuracy, retrieval quality, and responsible use of generated information.

## 16. Author
*Anyasi Ayobamidele Peace 

GitHub: [AYOBAMIDELE9668](https://github.com/AYOBAMIDELE9668)

Project: AI Financial Research and Intelligence Assistant

Domain: Data Science, Machine Learning, Generative AI, and Financial Document Intelligence.

## 17. License

This project is intended for educational, research, and portfolio purposes.

A formal open-source license has not yet been selected. Add a license file before permitting reuse or redistribution under specific terms.
