# Azure AI Vision Chat App (Image Q&A)

A Python script that uses **Azure AI Projects** and **OpenAI** to create an interactive grocery assistant that answers questions about a fruit image — combining text and image input in a single multimodal request.

---

## What It Does

This script runs a chat loop where you ask questions about an image of an orange. On each question, it fetches the image from a URL, encodes it as base64, and sends both the image and your question to a multimodal OpenAI model for an answer.

| Feature | Description |
|---|---|
| **Image + Text Input** | Sends both a question and an image to the model in one request |
| **Grocery Assistant Persona** | System prompt sets the AI as a fruit store assistant |
| **Interactive Loop** | Accepts questions until you type `quit` |
| **Remote Image** | Fetches the image from a GitHub URL at runtime |

---

## About the Extra Code File (`02-Get a response to image input.txt`)

This file contains **two alternative versions** of the image input block used in the main script:

| Version | Image Source | Method |
|---|---|---|
| **Version 1** (used in main script) | Remote URL (GitHub) | Downloads via `urlopen` + base64 encodes |
| **Version 2** (alternative) | Local file (`mystery-fruit.jpeg`) | Reads from disk + base64 encodes |

To use a local image instead of the remote one, swap the image input block in `02-chat-app.py` with Version 2 from the extra file, and place your image named `mystery-fruit.jpeg` in the same directory as the script.

---

## Prerequisites

- Python 3.7+
- An [Azure AI Foundry](https://ai.azure.com/) project with a **multimodal OpenAI model** deployed (e.g. `gpt-4o`)

---

## Installation

1. **Install dependencies:**
   ```bash
   pip install python-dotenv azure-identity azure-ai-projects openai
   ```

2. **Set up your environment variables** in a `.env` file:
   ```env
   PROJECT_CONNECTION=https://<your-project>.services.ai.azure.com/api/projects/<your-project-name>
   MODEL_DEPLOYMENT=your_model_deployment_name
   ```
#Note: the environment variable names must match those used in the code, optionally you can store these in Azure Key Vault (AKV) & access  using managed identity.

---

## Usage

```bash
python 02-chat-app.py
```

### Example Session

```
Ask a question about the image
(or type 'quit' to exit)
How do I know if this fruit is ripe?

Getting a response ...

You can tell an orange is ripe by its firm texture, deep orange colour, and sweet citrus scent...

Ask a question about the image
(or type 'quit' to exit)
quit
```

---

## Project Structure

```
.
├── 02-chat-app.py                          # Main script
├── 02-Get a response to image input.txt    # Alternative image input snippets
├── mystery-fruit.jpeg                      # Required only if using Version 2
└── .env                                    # Azure credentials (do not commit!)
```

---

## Notes

- Never commit your `.env` file to version control. Add it to `.gitignore`.
- The model must support **multimodal / image input** — a text-only model will fail.
- The image is re-downloaded and re-encoded on **every question**. For efficiency, move the image encoding block outside the loop.
- Authentication uses `DefaultAzureCredential` — you may need to run `az login` locally.
