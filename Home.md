## What is RAG?

Retrieval-Augmented Generation (RAG) is the process of optimizing the output of a large language model, so it references an authoritative knowledge base outside of its training data sources before generating a response. Large Language Models (LLMs) are trained on vast volumes of data and use billions of parameters to generate original output for tasks like answering questions, translating languages, and completing sentences. RAG extends the already powerful capabilities of LLMs to specific domains or an organization's internal knowledge base, all without the need to retrain the model.

Refer to the following link to get an overview: https://python.langchain.com/v0.1/docs/use_cases/question_answering/quickstart/

## Why is Retrieval-Augmented Generation important?

LLMs are trained on a large but fixed corpus of data, limiting their ability to reason about private or recent information. Fine-tuning is one way to mitigate this, but is often not well-suited for facutal recall and can be costly. Retrieval augmented generation (RAG) has emerged as a popular and powerful mechanism to expand an LLM's knowledge base, using documents retrieved from an external data source to ground the LLM generation via in-context learning. 

### Working of the RAG based model:

![image](https://github.com/tiyasakundu/FOSS-Chat-QA/assets/95167315/11395879-4fc0-4e2b-9281-31a2fea13991)

1. **Query Translation:** Translate the question into a form that is better suited for retrieval.
2. **Routing:** 2 types of Routing
    1. **Logical Routing:** Let LLM choose the database based on the 
question.

    ![image](https://github.com/tiyasakundu/FOSS-Chat-QA/assets/95167315/0997dd9d-27d7-4f09-b937-542ab3538f9c)

    2. **Semantic Routing:** Embed question and choose prompt based on similarity.

    ![image](https://github.com/tiyasakundu/FOSS-Chat-QA/assets/95167315/a02c49c8-1930-45ae-b1c6-167f3019a940)

3. **Query Construction:** A user query is converted into a vector representation. This vector is then compared to vector representations of the source documents to find the most similar ones.
4. **Indexing:** Process of organizing a vast amount of text data in a way that allows the RAG system to quickly find the most relevant pieces of information for a given query.

    ![image](https://github.com/tiyasakundu/FOSS-Chat-QA/assets/95167315/8a7fd7f0-a8c9-4abc-9c29-b5231aa4e86a)

    1. **Load:** First we need to load our data using various loaders for example `DocumentLoaders`.
    2. **Split:** Text splitters break large Documents into smaller chunks.
    3. **Store:** We need somewhere to store and index our splits, so that they can later be searched over. This is often done using a `VectorStore` and `Embeddings` model. Here we have used ChromaDB for this purpose.
5. **Retrieval:** Given a user input, relevant splits are retrieved from storage using a Retriever.
6. **Generation:** A ChatModel / LLM produces an answer using a prompt that includes the question and the retrieved data.

    ![image](https://github.com/tiyasakundu/FOSS-Chat-QA/assets/95167315/dbae7c8e-6f30-47ba-ae97-f41299f74614)

Documentation images taken from: https://github.com/langchain-ai/rag-from-scratch