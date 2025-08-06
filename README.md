# PDF Citation Extractor

This Python script extracts citations from a PDF file, processes them using the OpenAI's GPT-4o-mini model (or any other model of your choosing), and saves the structured citation data into a JSON file. The script is designed to handle large PDF files by splitting the extracted text into smaller chunks before sending them to the OpenAI API.

## Features

  - **PDF Text Extraction**: Utilizes `PyMuPDF` to extract all text content from the given PDF file.
  - **Text Chunking**: Splits the extracted text into manageable chunks to comply with API token limits and improve reliability.
  - **Citation Parsing**: Employs the `gpt-4o-mini` model from OpenAI to parse the text and extract academic citations in a structured format.
  - **Structured Output**: Saves the extracted citations as a JSON array, with each citation object containing detailed fields like "Object Type", "All Authors", "Title", "Year", "Publication", etc.
  - **Real-time Saving**: The script saves the output to the JSON file in real-time as each chunk is processed, ensuring that progress is not lost in case of an interruption.
  - **Error Handling**: Includes basic error handling for the API calls.

## Prerequisites

Before running this script, you need to have Python installed. The script has been tested with Python 3.9+.

You will also need to install several Python libraries. The notebook installs the following:

  - `grobid-client-python`
  - `langdetect`
  - `lxml`
  - `pandas`
  - `pdf2image`
  - `pytesseract`
  - `openai==0.28`
  - `PyMuPDF`
  - `ocrmypdf`

## Installation

You can install all the necessary libraries by running the following commands in your terminal:

```bash
pip install grobid-client-python langdetect lxml pandas pdf2image pytesseract
pip install openai==0.28
pip install PyMuPDF
pip install ocrmypdf
```

## Configuration

1.  **Input PDF File**:
    Place your PDF file in a known directory. You will need to provide the path to this file in the script. In the notebook, this is handled by setting the `INPUT_PDF_URL` variable. For a local file, you would set it like this:

    ```python
    INPUT_PDF_URL = "file:///path/to/your/document.pdf"
    ```

2.  **Output JSON File**:
    Specify the path where you want to save the output JSON file. This is configured with the `OUTPUT_JSON` variable.

    ```python
    OUTPUT_JSON = r"/path/to/your/output/citations.json"
    ```

3.  **OpenAI API Key**:
    The script requires an API key from OpenAI. Set your API key in the following line:

    ```python
    openai.api_key = "sk-yourapikey"
    ```

    Replace `"sk-yourapikey"` with your actual OpenAI API key.

## How to Run the Script

1.  Open the Jupyter Notebook.
2.  Update the configuration variables (`INPUT_PDF_URL`, `OUTPUT_JSON`, and `openai.api_key`) in the main script cell as described above.
3.  Run the cells in the notebook sequentially.

The script will perform the following steps:

1.  Extract the full text from the specified PDF.
2.  Split the text into smaller chunks.
3.  Process each chunk one by one by making a call to the OpenAI API.
4.  The API will return structured citation data in JSON format for each chunk.
5.  The results from each chunk are immediately saved to the specified output JSON file.

You will see the progress printed in the output of the cell, indicating which chunk is being processed.

## Output

The output is a single JSON file containing a list of all the raw outputs returned by the GPT model for each chunk. Each element in the list corresponds to the processed text from one chunk of the PDF. The JSON is structured as follows:

```json
[
  "[\n  {\n    \"Object Type\": \"Journal Article\",\n    \"CitationNumber\": \"A1\",\n    \"All Authors\": \"Author, A. N.\",\n    \"Title\": \"Title of the article\",\n    \"Language\": \"English\",\n    \"FirstAuthorInformation\": \"Details of the first author\",\n    \"Publication\": \"Journal of Science\",\n    \"Publication Volume\": \"10\",\n    \"Publication Number\": \"2\",\n    ...\n    \"FullCitation\": \"Author, A. N. (Year). Title of the article. Journal of Science, 10(2), 123-456.\"\n  }\n]",
  "..."
]
```

You may need to perform a final processing step to combine the JSON arrays from each chunk into a single, unified list of citations.

