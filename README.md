# H8-test-genai

A Streamlit demo app built on **IBM watsonx.ai** during the Hacktiv8 *IBM Generative AI & ML* program (MSIB Batch 7). Type a question in the browser and get a generated answer from a foundation model served by watsonx.ai.

## Contents

| Path | What it is |
| --- | --- |
| `streamlit.py` | Streamlit web app: question input plus model and generation-parameter controls (max/min tokens, decoding method, temperature, top-k, top-p, stop sequences) |
| `applications/` | Standalone scripts demonstrating the watsonx.ai text-generation API, with and without Streamlit |
| `notebooks/TestLLM.ipynb` | Notebook experiments against the watsonx.ai LLM |

## Setup

1. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. Create `.streamlit/secrets.toml` with your watsonx.ai credentials:

   ```toml
   api_key = "<your IBM Cloud API key>"
   project_id = "<your watsonx.ai project id>"
   ```

   The app talks to the `us-south.ml.cloud.ibm.com` region.

3. Run the app:

   ```bash
   streamlit run streamlit.py
   ```

## Notes

- `ibm_watson_machine_learning` is the legacy IBM SDK; which model IDs resolve depends on your watsonx.ai project.
- Never commit `.streamlit/secrets.toml`.

## License

MIT
