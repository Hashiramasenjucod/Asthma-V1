
Asthma MB Basket Checker (Flexible Inputs)
------------------------------------------
This version implements the ASTHMA MB basket rules.

Files:
- valid_icd10_asthma.json : valid ICD-10 codes for Asthma
- asthma_mb.json          : basket medicines and max qty
- app_streamlit_asthma.py : Streamlit app

Run locally:
    pip install streamlit
    streamlit run app_streamlit_asthma.py

Deploy to Streamlit Cloud:
1. Upload these files to a public GitHub repo.
2. Go to https://share.streamlit.io and create a new app.
3. Set the main file path to `app_streamlit_asthma.py`.
4. Deploy — Get a public URL.
