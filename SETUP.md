# Setup Instructions

This guide will walk you through setting up the IMDb Sentiment Analysis project on your machine.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.8 or higher** - [Download Python](https://www.python.org/downloads/)
- **pip** - Python package manager (comes with Python)
- **Git** - [Download Git](https://git-scm.com/downloads)

## Step-by-Step Setup

### 1. Clone the Repository

```bash
git clone https://github.com/mtgrunt/IMDb-Sentiment-Analysis.git
cd IMDb-Sentiment-Analysis
```

### 2. Create a Virtual Environment (Recommended)

Creating a virtual environment keeps your project dependencies isolated.

**On Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**On macOS/Linux:**
```bash
python -m venv venv
source venv/bin/activate
```

You should see `(venv)` appear in your terminal prompt, indicating the virtual environment is active.

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

This will install all required packages including:
- transformers (for BERT models)
- torch (PyTorch)
- spacy (for NLP)
- datasets (HuggingFace datasets)
- matplotlib, seaborn (for visualizations)
- pandas, numpy (for data processing)
- And more...

### 4. Download spaCy Language Model

```bash
python -m spacy download en_core_web_sm
```

This downloads the English language model required for text preprocessing.

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

This will open Jupyter in your web browser.

### 6. Run the Notebook

1. In Jupyter, open `imdb_sentiment_analysis.ipynb`
2. Run all cells: **Cell → Run All**
3. The notebook will automatically:
   - Download the IMDb dataset (~80MB)
   - Download the pre-trained BERT model (~250MB)
   - Perform sentiment analysis
   - Generate visualizations
   - Export results to `outputs/` directory

## Troubleshooting

### Issue: `pip` command not found

**Solution:** Make sure Python is added to your PATH during installation, or use `python -m pip` instead of `pip`.

### Issue: Virtual environment not activating

**Windows PowerShell:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
venv\Scripts\activate
```

**Windows Command Prompt:**
```cmd
venv\Scripts\activate.bat
```

### Issue: Out of memory error

**Solution:** Reduce the sample size in the notebook:
- Open the notebook
- In Cell 6 (Configuration), change `'max_samples': 1000` to `500` or `100`

### Issue: CUDA/GPU errors

**Solution:** The project works fine on CPU. If you encounter GPU-related errors, the notebook will automatically fall back to CPU mode.

### Issue: Download errors (datasets, models)

**Solution:**
- Check your internet connection
- The first run requires downloading ~500MB of data
- If download fails, delete the `data/` folder and try again

### Issue: Jupyter Notebook not launching

**Solution:**
```bash
pip install --upgrade jupyter notebook
```

## System Requirements

### Minimum:
- **RAM:** 8GB
- **Storage:** 2GB free space
- **Processor:** Any modern CPU

### Recommended:
- **RAM:** 16GB
- **Storage:** 5GB free space
- **Processor:** Multi-core CPU or GPU (optional)

## What Happens on First Run?

1. **Dataset Download** (~80MB): The IMDb dataset is automatically downloaded from HuggingFace
2. **Model Download** (~250MB): The pre-trained DistilBERT model is downloaded
3. **Processing Time**:
   - 1,000 samples: ~2-3 minutes on CPU
   - 25,000 samples: ~30-40 minutes on CPU
   - With GPU: 5-10x faster

## After Successful Setup

You should see:
- `outputs/` folder created
- `outputs/predictions.csv` - All predictions with confidence scores
- `outputs/insights.json` - Comprehensive analysis results
- `outputs/visualizations/` - 10+ charts and graphs

## Need Help?

- Check the main [README.md](README.md) for detailed project documentation
- Review the Troubleshooting section in the README
- Ensure all dependencies are correctly installed

## Quick Test

To verify everything is set up correctly, run this in Python:

```python
import transformers
import datasets
import torch
import spacy
print("All dependencies installed successfully!")
```

If no errors appear, you're ready to go!
