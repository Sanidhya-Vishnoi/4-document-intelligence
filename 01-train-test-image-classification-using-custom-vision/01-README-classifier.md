# Azure Custom Vision — Image Classifier (Train & Test)

Two Python scripts that use **Azure Custom Vision** to upload training images, retrain an image classification model, and then test it against new images — printing predictions with confidence scores.

---

## What Each File Does

### `01-train-classifier.py` — Upload Images & Retrain the Model
Connects to an existing Custom Vision project, uploads new tagged training images from a local folder, and triggers a new training iteration. It polls until training is complete.

### `01-test-classifier.py` — Test the Trained Model
Connects to the Custom Vision prediction API, runs every image in a `test-images/` folder through the trained model, and prints any predictions with confidence above 50%.

---

## How It Works

```
01-train-classifier.py
        ↓
Reads tags already defined in the Custom Vision project
        ↓
Uploads images from more-training-images/<tag-name>/ folders
        ↓
Triggers a new training iteration — polls until "Completed"

01-test-classifier.py
        ↓
Reads each image from test-images/
        ↓
Sends to the Custom Vision prediction endpoint
        ↓
Prints predictions with confidence > 50%
```

---

## Prerequisites

- Python 3.7+
- An [Azure Custom Vision](https://www.customvision.ai/) project already created with tags defined
- Training and Prediction resources set up in Azure

---

## Installation

1. **Install dependencies:**
   ```bash
   pip install python-dotenv azure-cognitiveservices-vision-customvision msrest
   ```

2. **Set up your environment variables** in a `.env` file:
   ```env
   # For training
   TrainingEndpoint=https://<your-resource>.cognitiveservices.azure.com/
   TrainingKey=your_training_key
   ProjectID=your_project_guid

   # For testing
   PredictionEndpoint=https://<your-resource>.cognitiveservices.azure.com/
   PredictionKey=your_prediction_key
   ModelName=your_published_iteration_name
   ```

3. **Prepare your image folders:**
   ```
   more-training-images/
   ├── apple/
   │   ├── img1.jpg
   │   └── img2.jpg
   └── banana/
       ├── img1.jpg
       └── img2.jpg

   test-images/
   ├── test1.jpg
   └── test2.jpg
   ```
#Note: the environment variable names must match those used in the code, optionally you can store these in Azure Key Vault (AKV) & access  using managed identity.

---

## Usage

```bash
# Step 1 — Upload new images and retrain
python 01-train-classifier.py

# Step 2 — Test the updated model
python 01-test-classifier.py
```

### Example Output — Training

```
Uploading images...
apple
banana
Training ...
Training ...
Completed
Model trained!
```

### Example Output — Testing

```
test1.jpg : apple (97%)
test2.jpg : banana (84%)
```

---

## Project Structure

```
.
├── 01-train-classifier.py      # Upload images and retrain
├── 01-test-classifier.py       # Test the trained model
├── .env                        # Azure credentials (do not commit!)
├── more-training-images/       # New images to upload, sorted by tag name
└── test-images/                # Images to run predictions on
```

---

## Notes

- Never commit your `.env` file to version control. Add it to `.gitignore`.
- The Custom Vision project and its tags must **already exist** before running the training script — it does not create them.
- The model must be **published** in the Custom Vision portal before the test script can use it. The `ModelName` in your `.env` must match the published iteration name.
- Only predictions with confidence **above 50%** are printed by the test script. You can adjust this threshold in the code.
