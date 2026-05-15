# Installation and Setup

This page covers how to install and run Gage R&R Companion, including 
optional setup for the AI chatbot Cornelius.

## Requirements

- Python 3.12 or higher
- pip or conda for package management
- A terminal or command prompt

## Installation

There are two supported installation paths: pip and conda. Both will 
install all required dependencies automatically.

### Option 1: pip (Recommended)

Clone the repository and navigate to the top-level folder of the project, 
then run the following command.

```
pip install -e .
```

This installs the package in editable mode along with all required 
dependencies including Streamlit, pandas, numpy, scipy, statsmodels, 
altair, huggingface_hub, and openpyxl.

### Option 2: conda

If you prefer to use conda, an environment file is provided. From the 
top-level folder of the project run the following commands.

```
conda env create -f environment.yml
conda activate gagerr
```

This will create a conda environment named `gagerr` with all dependencies 
installed.

## Running the App

Once installed, run the following command in the same terminal instance 
where the package was installed.

```
gage_rr_companion
```

This starts a local Streamlit web server. The terminal will display a 
local URL, typically `http://localhost:8501`, which you can open in any 
web browser to access the app.

Do not close the terminal while using the app. Closing the terminal will 
stop the server.

## Setting Up the AI Chatbot (Cornelius)

Cornelius requires a Hugging Face API token to function. Without this 
token the rest of the app will work normally but the chatbot page will 
not respond.

### Step 1: Get a Hugging Face Token

Create a free account at [huggingface.co](https://huggingface.co) and 
generate an access token from your account settings. You will also need 
to visit the Hugging Face page for the model you intend to use and accept 
its terms of use before your token will work.

The default model used by Cornelius is `google/gemma-2-9b-it`. You can 
substitute a different model by setting the `HF_MODEL_ID` variable 
described below.

### Step 2: Add Your Token to the App

Create or edit the file `.streamlit/secrets.toml` in the top-level folder 
of the project. Add the following lines.

```toml
HUGGINGFACE_API_TOKEN = "hf_..."
HF_MODEL_ID = "google/gemma-2-9b-it"
```

Replace `hf_...` with your actual token. The `HF_MODEL_ID` line is 
optional and defaults to `google/gemma-2-9b-it` if not set. You can 
substitute any compatible Hugging Face model ID here, such as 
`Qwen/Qwen2.5-7B-Instruct`.

### Step 3: Restart the App

If the app is already running, stop it and run `gage_rr_companion` again 
for the token to take effect.

## Dependencies

The following packages are installed automatically during installation.

| Package | Minimum Version | Purpose |
|---|---|---|
| streamlit | 1.54.0 | Web application framework |
| pandas | 2.0.0 | Data loading and manipulation |
| numpy | 1.24.0 | Numerical computation |
| scipy | 1.10.0 | Statistical tests (Type 1 study) |
| statsmodels | 0.14.6 | Mixed effects models (Expanded study) |
| altair | 6.0.0 | Interactive plotting |
| huggingface_hub | 0.36.0 | Cornelius AI chatbot backend |
| openpyxl | 3.1.0 | Excel template generation |

## Troubleshooting

**The app does not start after running `gage_rr_companion`**

Make sure you are running the command in the same terminal instance where 
you ran `pip install -e .`. If you opened a new terminal, the package 
entry point may not be available. Try running the install command again 
in the new terminal.

**Port 8501 is already in use**

Streamlit defaults to port 8501. If another process is using that port, 
Streamlit will automatically try the next available port and display the 
correct URL in the terminal.

**Cornelius does not respond**

Check that your `.streamlit/secrets.toml` file exists, is in the 
top-level folder of the project, and contains a valid 
`HUGGINGFACE_API_TOKEN` value. Also confirm that you have accepted the 
terms of use for the model on Hugging Face. See the 
[AI Chatbot Guide](https://github.com/Gage-RR-Companion-Team/GageRR-Companion/wiki/AI-Chatbot-Guide) for more detail on token errors.

**Access denied or authentication error from Hugging Face**

Your token may be invalid or may not have access to the requested model. 
Regenerate your token from your Hugging Face account settings and make 
sure you have accepted the model license on the model page.