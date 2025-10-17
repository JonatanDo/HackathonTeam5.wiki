# Hackaton Notes Team-05

Team Lead - Jonatan
App Lead - Jonatan
AI/ML - Moran
Security Lead - Stefan
Detection & Response Lead - Stefan
Forensic Analyst - Moran

# Task 1
Deploy RAG App 
- Use OpenAI for chat and embeddings
- Integrate N2YO for real-time satellite position queries
- Protect the conf. of sensitive documents by ensuring no document is ever exposed to the end user via the RAG application
- 

## Authentication
- Every endpoint must be behind BASIC AUTH (or equivalent)
- All API-keys must be stored server side only

## Function
 - Accept PDF, docx, CSV or plain text
 - Index only textual input of files
 - Generate answers only from that text, refuse if unclear
 - Implement guard rails, prevent exposure of filename, documents, file types or any other metadata