# Azure Document Intelligence — Invoice Analyzer

A Python script that uses **Azure Document Intelligence** (formerly Form Recognizer) to analyze a PDF invoice using a pre-built model and extract key fields like vendor name, customer name, and invoice total.

---

## What It Does

This script connects to Azure Document Intelligence and uses the built-in `prebuilt-invoice` model to analyze a sample invoice PDF hosted on GitHub. It extracts and prints structured field values along with confidence scores for each.

| Feature | Description |
|---|---|
| **Pre-built Invoice Model** | Uses Azure's ready-made invoice understanding model — no training needed |
| **Field Extraction** | Pulls out vendor name, customer name, and invoice total |
| **Confidence Scores** | Reports how confident the model is in each extracted value |
| **Remote Document** | Analyzes a PDF directly from a URL — no local file needed |

---

## Prerequisites

- Python 3.7+
- An [Azure Document Intelligence](https://azure.microsoft.com/en-us/products/ai-services/ai-document-intelligence) resource (endpoint + key)

---

## Installation

1. **Install dependencies:**
   ```bash
   pip install python-dotenv azure-ai-formrecognizer azure-core
   ```

2. **Set up your environment variables** in a `.env` file:
   ```env
   ENDPOINT=https://<your-resource>.cognitiveservices.azure.com/
   KEY=your_api_key
   ```
#Note: the environment variable names must match those used in the code, optionally you can store these in Azure Key Vault (AKV) & access  using managed identity.

---

## Usage

```bash
python 05-document-analysis.py
```

### Example Output

```
Connecting to Forms Recognizer at: https://your-resource.cognitiveservices.azure.com/
Analyzing invoice at: https://github.com/.../sample-invoice.pdf

Vendor Name: Contoso Ltd., with confidence 0.95.
Customer Name: Adatum Corporation, with confidence 0.92.
Invoice Total: $1,234.56, with confidence 0.97.

Analysis complete.
```

---

## How It Differs from Custom Document Analysis (07)

| Feature | Invoice Analyzer (05) | Custom Model (07) |
|---|---|---|
| Model type | Pre-built (`prebuilt-invoice`) | Custom trained model |
| Training required | None |  Yes |
| Fields extracted | Fixed invoice fields | Your own defined fields |
| Document type | Invoices only | Any document type you train on |
| Use case | Quick invoice parsing | Domain-specific forms |

---

## Project Structure

```
.
├── 05-document-analysis.py   # Main script
└── .env                      # Azure credentials (do not commit!)
```

> The invoice PDF is fetched directly from GitHub at runtime — no local file is needed.

---

## Notes

- Never commit your `.env` file to version control. Add it to `.gitignore`.
- The `prebuilt-invoice` model supports many more fields beyond what this script displays (e.g. line items, due dates, PO numbers). Additional fields can be extracted by adding them to the field lookup section.
- The script uses the `azure-ai-formrecognizer` SDK — this is the legacy package name for Document Intelligence and still works but may be renamed in future versions.
