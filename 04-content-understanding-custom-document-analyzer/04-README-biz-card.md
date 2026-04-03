# Azure Content Understanding — Business Card Analyzer

Two Python scripts that use the **Azure Content Understanding API** to create a custom document analyzer and use it to extract structured field data from business card images.

---

## What Each File Does

### `04-create-analyzer.py` — Build the Custom Analyzer
Reads a JSON schema file (`biz-card.json`) that defines the fields to extract, and uses it to create (or recreate) a custom Content Understanding analyzer in Azure.

### `04-read-card.py` — Analyze a Business Card
Submits a business card image to the custom analyzer and extracts the structured fields — printing each field name and value to the console, and saving the full raw response as `results.json`.

---

## How It Works

```
04-create-analyzer.py
        ↓
Reads biz-card.json (field schema)
        ↓
Deletes existing analyzer (if any) to avoid conflicts
        ↓
Creates new analyzer via PUT request
        ↓
Polls until creation status = "Succeeded"

04-read-card.py
        ↓
Reads and submits business card image via POST
        ↓
Polls until analysis status = "Succeeded"
        ↓
Extracts and prints each field value by type
        ↓
Saves full JSON response to results.json
```

---

## Prerequisites

- Python 3.7+
- An [Azure AI Services](https://azure.microsoft.com/en-us/products/ai-services) resource that supports the **Content Understanding API** (preview)
- A `biz-card.json` schema file defining the fields to extract

---

## Installation

1. **Install dependencies:**
   ```bash
   pip install python-dotenv requests
   ```

2. **Set up your environment variables** in a `.env` file:
   ```env
   ENDPOINT=https://<your-resource>.cognitiveservices.azure.com/
   KEY=your_api_key
   ANALYZER_NAME=your_analyzer_name
   ```

3. **Prepare your files:**
   - `biz-card.json` — your field schema (must be in the same directory)
   - `biz-card-1.png` — the default business card image to analyze
#Note: the environment variable names must match those used in the code, optionally you can store these in Azure Key Vault (AKV) & access  using managed identity.


---

## Usage

```bash
# Step 1 — Create the analyzer (run once, or when schema changes)
python 04-create-analyzer.py

# Step 2 — Analyze a business card
python 04-read-card.py

# Analyze a different card
python 04-read-card.py path/to/other-card.png
```

### Example Output — Creating Analyzer

```
Creating my-biz-card-analyzer
204
201
Succeeded
Analyzer 'my-biz-card-analyzer' created successfully.
```

### Example Output — Reading a Card

```
Analyzing biz-card-1.png
Submitting request...
200
Getting results...
200
Analysis succeeded:
Response saved in results.json

Name: Jane Smith
Title: Senior Developer
Company: Contoso Ltd
Email: jane.smith@contoso.com
Phone: +44 7700 900123
```

---

## Output Files

| File | Contents |
|---|---|
| `results.json` | Full raw API response including all detected fields and metadata |

---

## Project Structure

```
.
├── 04-create-analyzer.py   # Creates the custom analyzer
├── 04-read-card.py         # Submits a card and extracts fields
├── biz-card.json           # Field schema for the analyzer
├── biz-card-1.png          # Default business card image
├── results.json            # Output — generated at runtime
└── .env                    # Azure credentials (do not commit!)
```

---

## Notes

- Never commit your `.env` file to version control. Add it to `.gitignore`.
- The Content Understanding API used here is a **preview API** (`2025-05-01-preview`) and may change.
- `04-create-analyzer.py` **deletes and recreates** the analyzer every run — this ensures a clean state but means any previously submitted analyses tied to the old analyzer will no longer be accessible.
- The script handles multiple field types: `string`, `number`, `integer`, `date`, `time`, and `array`.
