# Azure DALL-E Image Generator

A Python script that uses **Azure OpenAI** and the **DALL-E** model to generate images from text prompts and save them as `.png` files — with a simple interactive command-line interface.

---

## What It Does

This script runs an interactive loop where you type a text description and it generates a corresponding image using DALL-E, saving each one to a local `images/` folder with an incrementing filename.

| Feature | Description |
|---|---|
| **Text-to-Image Generation** | Generates images from natural language prompts using DALL-E |
| **Auto-saving** | Downloads and saves each generated image as `image_1.png`, `image_2.png`, etc. |
| **Interactive Loop** | Accepts prompts until you type `quit` |
| **Auto-creates Output Folder** | Creates the `images/` directory if it doesn't already exist |

---

## Prerequisites

- Python 3.7+
- An [Azure OpenAI](https://azure.microsoft.com/en-us/products/ai-services/openai-service) resource with a **DALL-E model** deployed (e.g. `dall-e-3`)
- Logged in via Azure CLI (`az login`) — authentication uses `DefaultAzureCredential`

---

## Installation

1. **Install dependencies:**
   ```bash
   pip install python-dotenv azure-identity openai requests
   ```

2. **Set up your environment variables** in a `.env` file:
   ```env
   ENDPOINT=https://<your-resource>.openai.azure.com/
   MODEL_DEPLOYMENT=your_dalle_deployment_name
   API_VERSION=2024-02-01
   ```

3. **Log in to Azure CLI:**
   ```bash
   az login
   ```
#Note: the environment variable names must match those used in the code, optionally you can store these in Azure Key Vault (AKV) & access  using managed identity.

---

## Usage

```bash
python 03-dalle-client.py
```

### Example Session

```
Enter the prompt (or type 'quit' to exit): A bowl of tropical fruit on a wooden table, photorealistic
Image saved as /home/user/project/images/image_1.png

Enter the prompt (or type 'quit' to exit): A watercolour painting of a sunset over the ocean
Image saved as /home/user/project/images/image_2.png

Enter the prompt (or type 'quit' to exit): quit
```

---

## Output Files

Each generated image is saved to the `images/` folder in the current working directory:

```
images/
├── image_1.png
├── image_2.png
└── image_3.png
```

---

## Project Structure

```
.
├── 03-dalle-client.py   # Main script
├── .env                 # Azure credentials (do not commit!)
└── images/              # Generated images (created automatically)
```

---

## Notes

- Never commit your `.env` file to version control. Add it to `.gitignore`.
- This script uses **`DefaultAzureCredential`** with a bearer token provider — run `az login` before executing.
- Images are saved as `.png` regardless of the prompt content.
- Image filenames increment per session but **reset to `image_1.png`** each time the script is restarted. To avoid overwriting previous runs, move or rename the `images/` folder between sessions.
- DALL-E 3 generates one image per request (`n=1`). Generating multiple images per prompt requires changing the `n` parameter and handling multiple URLs.
