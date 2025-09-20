
### Key Features

  * **Text Summarization:** Utilizes the `facebook/bart-large-cnn` model to generate a concise summary of the input text. It can handle long texts by splitting them into chunks if the original text is too long for the model's token limit.
  * **Sentiment Analysis:** Employs the `distilbert-base-uncased-finetuned-sst-2-english` model to determine the overall sentiment (positive or negative) of the text.
  * **Interactive Interface:** Provides sliders to control the minimum and maximum lengths of the summary, giving users more control over the output.
  * **Caching:** The application uses `@st.cache_resource` to cache the models, so they are only loaded once when the app is first run, which significantly improves performance on subsequent uses.

-----

### How to Run Locally

To run this application, you'll need to have Python and a few libraries installed.

1.  **Clone the repository or save the file:**
    Save the provided code as `project.py` in a directory on your computer.

2.  **Install the required libraries:**
    Open your terminal or command prompt and run the following command:

    ```bash
    pip install streamlit transformers torch
    ```

    *Note: `torch` is a dependency for the `transformers` library, which is used for the models.*

3.  **Run the Streamlit app:**
    From the same directory, execute the following command:

    ```bash
    streamlit run project.py
    ```

4.  **Access the app:**
    The command will automatically open a new tab in your web browser with the application running. If it doesn't, you can copy and paste the provided local URL (usually `http://localhost:8501`) into your browser.

-----



-----

I've provided a comprehensive README based on the code. Would you like me to generate any additional files for this project, such as a `requirements.txt` file?
