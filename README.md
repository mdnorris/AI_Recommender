# AI Item Attribute Recommender

A Streamlit app that uses GPT-4o to fill in missing product attributes such as brand, category and size. Upload a product list as a CSV, map its columns, and download a completed version.

## How it works

1. **Upload:** load a CSV and highlight the missing values.
2. **Map columns:** the model suggests which source columns match which target columns. You can edit the pairs, add your own, or upload a template.
3. **Fill by rule:** copy values across using the mapped pairs.
4. **Fill with the model:** send the remaining gaps to GPT-4o along with up to 50 complete rows as examples.
5. **Check the output:** retry when the reply is badly formatted, still has gaps, or is a refusal.
6. **Review and download:** see a score for each column, then export the result.

## Running it

You need Python 3.10 and an Azure OpenAI deployment. The deployment name is set in `iri_test.py` as `gpt-4o-2`, so change it to match yours.

```bash
pip install -r requirements.txt
export AZURE_OPENAI_ENDPOINT="https://your-resource.openai.azure.com/"
export AZURE_OPENAI_API_KEY="your-key"
streamlit run iri_test.py
```

## Limitations

- The column scores come from probabilities the model writes in its reply. They are not measured accuracy, so check the results by hand.
- The retry loop has no limit, so a run of bad replies can keep calling the API.
- Uploaded rows are sent to Azure OpenAI. Do not upload confidential data without approval.

**Stack:** Python, Streamlit, Azure OpenAI, pandas, tiktoken
