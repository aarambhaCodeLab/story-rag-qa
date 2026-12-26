# Story Q&A (RAG)

A small project I built to learn how RAG works. You ask a question about
a 19-page PDF with three stories, and it answers using the text from the PDF.

## How it works

PDF -> cleaning -> chunking -> embeddings -> FAISS -> Llama 3.2 -> answer

The code is split into three files:

- **Naive RAG Implementation** loads and cleans the PDF, then saves chunks to **story_chunks.json**
- **embeddings_and_vectordb** creates embeddings and saves **story_vectors.index**
- **Query_Retrival_Generation** takes a question, finds matching chunks and generates the answer

## Tools

- Python
- Sentence Transformers (**all-MiniLM-L6-v2**)
- FAISS
- Ollama (**llama3.2:3b**)

## What I learned

At first it kept saying it couldn't find the answer, even for easy questions.
Printing the retrieved chunks showed me the right text often wasn't there.
Smaller chunks and retrieving more of them helped. Also, changing prompt to 
less strict version helped a lot.

## Limitations

- It can still miss answers or get details wrong
- Not good at summarising a whole story
- Only tested on this one PDF
