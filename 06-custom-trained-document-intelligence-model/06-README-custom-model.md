# Azure Document Intelligence — Custom Model (Setup & Test)

A Bash setup script and Python test script that work together to provision Azure Blob Storage with sample training forms, and then test a **custom-trained Document Intelligence model** against a new document.

---

## What Each File Does

### `06-setup.sh` — Provision Storage & Upload Training Files
A Bash script that creates an Azure Storage account, uploads sample forms from a local folder, and generates a **Shared Access Signature (SAS) URI** — which is used to point Azure Document Intelligence to the training data when building a custom model.

### `06-test-model.py` — Test the Custom Model
Connects to a trained and published custom Document Intelligence model and runs it against a test image hosted on GitHub, printing all extracted fields with their values and confidence scores.

---

## How It Works

```
06-setup.sh
        ↓
Creates a storage account (ai102form<random_id>)
        ↓
Creates a public blob container (sampleforms)
        ↓
Uploads all files from ./sample-forms/
        ↓
Generates a SAS URI — use this to train your model in Azure portal

        ↓ (train the model manually in Azure Document Intelligence Studio)

06-test-model.py
        ↓
Fetches test1.jpg from GitHub
        ↓
Sends to your custom trained model
        ↓
Prints document type, confidence, model ID, and all extracted fields
```

---

## Prerequisites

- **For `06-setup.sh`:**
  - Azure CLI installed and logged in (`az login`)
  - `jq` installed (for JSON parsing in Bash)
  - A local `sample-forms/` folder with training documents

- **For `06-test-model.py`:**
  - Python 3.7+
  - A custom model already **trained and published** in [Azure Document Intelligence Studio](https://documentintelligence.ai.azure.com/)

---

## Installation

1. **Install Python dependencies:**
   ```bash
   pip install python-dotenv azure-ai-formrecognizer azure-core
   ```

2. **Set up your environment variables** in a `.env` file:
   ```env
   DOC_INTELLIGENCE_ENDPOINT=https://<your-resource>.cognitiveservices.azure.com/
   DOC_INTELLIGENCE_KEY=your_api_key
   MODEL_ID=your_custom_model_id
   ```
#Note: the environment variable names must match those used in the code, optionally you can store these in Azure Key Vault (AKV) & access  using managed identity.

---

## Usage

### Step 1 — Edit and run the setup script

Open `06-setup.sh` and update the placeholder values at the top:
```bash
subscription_id="YOUR_SUBSCRIPTION_ID"
resource_group="YOUR_RESOURCE_GROUP"
location="YOUR_LOCATION_NAME"
expiry_date="2026-01-01T00:00:00Z"
```

Then run it:
```bash
bash 06-setup.sh
```

Copy the **SAS URI** printed at the end — you'll need it to train your model.

### Step 2 — Train the model in Azure portal

Use the SAS URI to point Document Intelligence Studio at your uploaded forms and train a custom model. Note the **Model ID** once training is complete.

### Step 3 — Test the model

```bash
python 06-test-model.py
```

### Example Output

```
--------Analyzing document #1--------
Document has type my-custom-form
Document has confidence 0.91
Document was analyzed by model with ID my-model-id
Found field 'CompanyName' with value 'Contoso' and with confidence 0.95
Found field 'InvoiceDate' with value '2024-03-15' and with confidence 0.89
Found field 'Total' with value '£450.00' and with confidence 0.93
-----------------------------------

Analysis complete.
```

---

## Project Structure

```
.
├── 06-setup.sh           # Bash script to provision storage and upload forms
├── 06-test-model.py      # Python script to test the trained model
├── sample-forms/         # Local training documents to upload
└── .env                  # Azure credentials (do not commit!)
```

---

## Notes

- Never commit your `.env` file to version control. Add it to `.gitignore`.
- The storage account name is randomized (`ai102form<id>`) to ensure uniqueness — note it from the script output if you need to reference it later.
- The SAS token expiry is set to `2026-01-01` by default — update `expiry_date` in the script if you need a longer window.
- The setup script uses `--allow-blob-public-access true` — for production use, restrict access appropriately.
