### Mohammed Zahoor

B.Tech in AI and Data Science, Chennai. I build small, working things end to end: the data side, the model, the API and the interface.

**Two of them are running**

- **[Emergency care, quoted](https://small-who-rag.vercel.app)**: ask a question about emergency triage and get the guidance quoted back with the document, section and page it came from, or a refusal when the corpus does not cover it.
- **[Browser AI Voice](https://browser-ai-voice.vercel.app)**: tap the mic, speak, and it answers out loud. Chrome or Edge for the mic, typing works everywhere.

**Projects**

- [small-WHO-rag](https://github.com/Zahoor10/small-WHO-rag): the retrieval system behind the first demo. 256 chunks from five WHO, ICRC and MSF PDFs, Gemini embeddings, Neon Postgres with pgvector, dense and full-text retrieval fused, and a refusal path that was measured rather than assumed. 25 questions, plus a second set of 30 written the way a stranger types.
- [browser-ai-voice](https://github.com/Zahoor10/browser-ai-voice): the voice assistant behind the second demo. Groq Whisper for speech to text, any OpenAI-compatible model for the answer, speech synthesis back. Python standard library on the server: no framework, no third-party package, 45 tests.
- [churnguard](https://github.com/Zahoor10/churnguard): a churn prediction service on the IBM Telco dataset. Three models compared on validation data, a FastAPI service, a Streamlit demo, 18 tests and a written evaluation. Best ROC AUC 0.845 on the held-out set.
- [rag-from-scratch](https://github.com/Zahoor10/rag-from-scratch): retrieval-augmented question answering with no framework, no vector database and no API key. Chunking, TF-IDF, SVD and the answer step in plain Python, scored on 50 questions over the FastAPI documentation. 36 of 50, failures included.
- [nyc-trips-mcp](https://github.com/Zahoor10/nyc-trips-mcp): a read-only SQLite MCP server over 9.5 million NYC taxi trips, built around the guardrails a language model needs: schema introspection, a plan check that refuses whole-table scans, a cost budget and errors written as instructions.

**Stack**

Python, SQL, pandas, scikit-learn, FastAPI, Streamlit, Kafka, AWS, JavaScript, Git

**Reach me**

[LinkedIn](https://www.linkedin.com/in/mohammed-zahoor-b68566219/)
