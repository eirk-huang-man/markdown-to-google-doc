## Github Link: https://github.com/eirk-huang-man/markdown-to-google-doc

## Setup

### Prerequisites

- Google Colab account or Python 3.7+ with required packages
- Google Cloud Project with Google Docs API enabled
- OAuth 2.0 credentials

### Step 1: Enable Google Docs API

1. Go to https://console.cloud.google.com/
2. Create a new project or select an existing one
3. Navigate to `APIs & Services` > `Library`
4. Search for `Google Docs API` and enable it
5. Search for `Google Drive API` and enable it

### Step 2: Create OAuth 2 Credentials

1. Go to `APIs & Services` > `Credentials`
2. Click `Create Credentials` > `OAuth client ID`
3. If prompted, configure the OAuth consent screen:
   - Choose `External` user type
   - Fill in required information
   - Add scopes: `https://www.googleapis.com/auth/documents` and `https://www.googleapis.com/auth/drive.file`
   - Add the email as a test user
4. Select `Application type`: `Desktop app`
5. Name user's credentials
6. Click `Create`
7. Download the JSON file and rename it to `credentials.json`

### Step 3: Use in Google Colab

1. Open the `markdown_to_google_doc.ipynb` notebook in Google Colab
2. Run the first cell to install dependencies
3. Upload your `credentials.json` file to Colab (use the file upload icon in the sidebar)
4. Run the authentication cell - a browser window will open for authorization
5. Authorize the application
6. Run the conversion cell to create your Google Doc

### Alternative Method

If uploading files is difficult:

1. Open your `credentials.json` file
2. Copy its entire contents
3. In the notebook, use the `authenticate_with_json_string()` function
4. Paste your credentials JSON as a string

## Required Dependencies

The following Python packages are required:

```
google-api-python-client
google-auth-httplib2
google-auth-oauthlib
```

## How to Run in Colab

1. **Open the notebook**: Upload `markdown_to_google_doc.ipynb` to Google Colab or open it directly from GitHub

2. **Install dependencies**: Run the first code cell:
   ```python
   !pip install google-api-python-client google-auth-httplib2 google-auth-oauthlib -q
   ```

3. **Set up authentication**: 
   - Upload your `credentials.json` file to Colab
   - Run the authentication cell
   - Complete the OAuth flow in the browser

4. **Run conversion**: Execute the final cell to convert your markdown to a Google Doc

5. **Access your document**: The script will print a link to your newly created Google Doc


