# Azure AI Search App

A Python script that uses **Azure AI Search** to run interactive full-text queries against a search index — returning matched documents enriched with extracted locations, people, and key phrases.

---

## What It Does

This script connects to an Azure AI Search index and runs a query loop where you type a search term and it returns matching documents along with AI-enriched metadata — locations, people mentioned, and key phrases — extracted during the indexing process.

| Feature | Description |
|---|---|
| **Full-text Search** | Queries the index using natural language search terms |
| **Enriched Metadata** | Returns AI-extracted locations, people, and key phrases per document |
| **Document Count** | Shows the total number of matching results |
| **Interactive Loop** | Accepts queries until you type `quit` |

---

## Prerequisites

- Python 3.7+
- An [Azure AI Search](https://azure.microsoft.com/en-us/products/ai-search) resource with a **populated and enriched index**
- The index must have been built with AI enrichment skills that extract `locations`, `people`, and `keyphrases` fields

---

## Installation

1. **Install dependencies:**
   ```bash
   pip install python-dotenv azure-search-documents azure-core
   ```

2. **Set up your environment variables** in a `.env` file:
   ```env
   SEARCH_ENDPOINT=https://<your-resource>.search.windows.net
   QUERY_KEY=your_query_api_key
   INDEX_NAME=your_index_name
   ```
#note: the environment variable names must match those used in the code, optionally you can store these in Azure Key Vault (AKV) & access  using managed identity.

---

## Usage

```bash
python 08-search-app.py
```

### Example Session

```
Enter a query (or type 'quit' to exit): London

Search returned 3 documents:

Document: report1.pdf
 - Locations:
   - London
   - Westminster
 - People:
   - Sir Winston Churchill
 - Key phrases:
   - wartime leadership
   - Houses of Parliament

Document: report2.pdf
 - Locations:
   - London
   - Canary Wharf
 - People:
   - Rishi Sunak
 - Key phrases:
   - financial district
   - economic policy

Enter a query (or type 'quit' to exit): quit
```

---

## How the Enriched Fields Work

The `locations`, `people`, and `keyphrases` fields are not in the original documents — they are extracted automatically by **Azure AI Search cognitive skills** when the index is built. This means the index must have been created with an AI enrichment pipeline (skillset) that runs entity recognition and key phrase extraction during indexing.

---

## Project Structure

```
.
├── 08-search-app.py   # Main script
└── .env               # Azure credentials (do not commit!)
```

---

## Notes

- Never commit your `.env` file to version control. Add it to `.gitignore`.
- Use the **Query Key** (not the Admin Key) in your `.env` — query keys are read-only and safer for client-facing apps.
- If the `locations`, `people`, or `keyphrases` fields are missing from your index, the script will throw a `KeyError`. Make sure your index was built with the appropriate cognitive skillset.
- Results are sorted alphabetically by `metadata_storage_name` (the document filename). Change the `order_by` parameter to sort differently.
- The console is cleared between each query to keep the display clean.
