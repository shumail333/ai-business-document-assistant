# AI Business Document Assistant

An AI-powered web assistant that answers questions from a company's own documents using **Retrieval-Augmented Generation (RAG)**. Users upload documents (PDF, DOCX, TXT), ask questions in plain language, and get answers based only on those documents, with source references.

> BS Information Technology Final Year Project, Department of Information Technology, Faculty of Computing, The Islamia University of Bahawalpur (IUB).

**Status:** Under development. The Software Requirements Specification (SRS) is complete.

---

## Why this project?

Small businesses and offices keep important information in many files: policies, contracts, invoices, manuals and procedures. Finding one answer means opening and searching several documents by hand. This project lets employees and owners simply ask a question and get a relevant, document-based answer in seconds.

## Features

- User sign up and login with two roles: **Admin** (business owner) and **Employee**
- Upload documents in **PDF, DOCX and TXT** formats
- Automatic text extraction, chunking and embedding of every document
- Natural-language question answering using RAG
- Source references (document name and page) with every answer
- Answers limited to the uploaded documents; "not found" when the answer is not there
- Document library (view and delete documents)
- Chat history for each user
- Admin user management (add and deactivate employees)
- Separate data for each organization

## How it works

1. **Ingestion:** an uploaded document is read, split into chunks, converted into embeddings and stored in a vector store.
2. **Retrieval:** when a user asks a question, it is converted into an embedding and the most similar chunks are retrieved.
3. **Generation:** the question and retrieved chunks are sent to a Large Language Model (LLM), which writes an answer based only on that context.
4. **Response:** the answer is shown together with its sources and saved in the chat history.

## Tech stack

| Layer | Technology |
| --- | --- |
| Language | Python 3 |
| Backend | FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Document parsing | PDF and DOCX libraries (e.g. pypdf, python-docx) |
| Embeddings | Sentence-Transformers or an embedding API |
| Vector store | ChromaDB or FAISS |
| LLM | API-based LLM (e.g. OpenAI or Google Gemini) |
| Database | SQLite (development) / PostgreSQL |
| Auth | JWT, bcrypt |
| Version control | Git and GitHub |

*(The final choice of embedding model, vector store and LLM provider may change during development.)*

## Getting started

**Prerequisites:** Python 3.10+ and an API key for your chosen LLM provider.



### Environment variables

| Variable | Description |
| --- | --- |
| `LLM_API_KEY` | API key of the LLM provider |
| `SECRET_KEY` | Secret used to sign JWT tokens |
| `DATABASE_URL` | Database connection string |

Never commit your `.env` file or API keys to GitHub.

## Documentation

- [Software Requirements Specification (SRS)](docs/SRS_AI_Business_Document_Assistant.pdf)

## Limitations

- Scanned or image-only documents are not supported (no OCR)
- Maximum file size is 20 MB
- An internet connection is needed to reach the LLM service
- English documents only (other languages are a future enhancement)

## Future enhancements

- OCR for scanned documents
- Urdu and multilingual support
- Mobile application
- Integration with other business tools

## Author

**Shumail Khan**
BS Information Technology, The Islamia University of Bahawalpur
GitHub: [@shumail333](https://github.com/shumail333)

## License

Developed for academic purposes as a BS Information Technology Final Year Project.
