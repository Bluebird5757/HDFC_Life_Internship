---
notion_id: 3c84fa76-9938-8047-b507-c8020ca82aed
notion_url: https://app.notion.com/p/RAG-3c84fa7699388047b507c8020ca82aed
title: RAG
source_file: /home/runner/work/HDFC_Life_Internship/HDFC_Life_Internship/python_learning/.notion.txt
source_line: 1
last_edited_time: '2026-09-13T11:34:00.000Z'
notion_parent:
  type: page_id
  page_id: 3b74fa76-9938-8028-a9a9-db4ca8197e34
fetched_at: '2026-12-09T08:32:02.561Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

Its a technique that combines information retrieval with language generation where a model retrieves relevant documents from a knowledge base and then uses them as context to generate accurate and grounded responses.


Benefits of using RAG


    Use of up-to-date information


    Better privacy


    No limit of document size


So the components are:- 

- Document Loaders

    Main Concept:- used to load data to standard format called Document Objects which can then be used for chunking, embedding, retrieval, and generation. The main thing in them are the page_content and the metadata.


    there are many in LangChain but the main four are:-

    - TextLoader
        - .txt files read and convert into LangChain Document objects
    - PyPDFLoader
        - Loads data from pdf and for each page create a document object each with its page_content and metadata
    - WebBasedLoader

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UJUTUGIZ%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T083158Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECgaCXVzLXdlc3QtMiJGMEQCIAMThtd8ldK1CAgitfnYl5uj80nH4RjgZoD%2BnTZVATslAiB0tJhm5VOjKfnc9bgmFSUSvyNcx6dQaTHCpDC0mwxnjSqIBAjw%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM%2BU%2BeBhQSj2JZaYbTKtwD9vtQGH%2BkQU3xGfWH5Xv4uFLlsmdFDLNvSKEihuEzCp0Dj28%2Fna%2FlB1n8eWc0GYGbYlOdQMfurau4HxgbiK38TUD8ZR7z8IiOBJUYCGxASLAroddAF%2FUlutfeBQ4dbRClinLXjU8LEtY0Y5op8JIQXZ0c5wOUqP02Zuh%2FbZjmeAEUL9uz5AykmDxX%2BwhzGW1hY9W4cAr4srOYeeMG6sfKR40M0OhHU9%2BFwx7JEuCNoA0NujqbFotlawyWn%2BdwL5WgmMkHVIdoJMrMeAYwF6ZqhGWHlL089vOtx5oJ7zMyYmOFsXokJqNSpkiiCKBiTAVplU35G%2Fm8iBlpVreCKOf56vtAr%2BKxPA5b1XBymR8AqtIhiqP0iWuovF%2FMVS0qWqFOzpX52M%2BlOmUu2gsC4b%2FyS3wt1%2B40oQSQc55LJFWyc1WVJajSUkuV4CuftSu8yAq5W%2BQXj0ySHyfpKKNnRzWYsknJo5jj%2Bd6YxlJ%2B7EHulWbQnQosFOFlEEsjK87Bt6CVOADI6TlIhkpol6%2FoQPYBUhyRuvuOuURxU2ONXEr41xRTeeB6ELiWbgYttWxc2ajSrIIYPvg1OBEE5aksc7UalKirmTAIMCvSjXyPS2M0AUDcG03HsD8r0zO11GIw4obk2AY6pgGxV9T0UCe6u3uv%2FbWk4mwjXubN0oxlnmVL9oEGm7P6urTV2QxpscgxQz8iFREU2LRFrtly63%2BGOwnLriGjKDdlMba8hx3xpXrLuSBBlbc5EF5KXQIKD7efcuZw%2FZ4SUJwpI0QH8WLzPeqjxJuL8LE75Mkft5zfaN8TgDSuwrI4tXYK8b2RWKVIo1rBFjkRqWGpYIXWQ7DcDo8%2BWu6o8QsGzkQ6W8TL&X-Amz-Signature=f2613618f3bec6b2215a2059f30948bb121771de68358fc2f176abf4f8248f63&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466T22DWVHU%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T083157Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECgaCXVzLXdlc3QtMiJHMEUCIFyKdSWw1gk25D0gwqGi0j29OqmvD2L849g%2B1SuX%2FenWAiEA3uB39lEPdla9IlIuerJFYLe8LKjj6q3lCr3P3lwpzuwqiAQI8P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMQ4vja7pjKxgNKLvircAzegZRmP0GJkrYFDF%2Fo1x9yaN9w9A2Q3fvTGKZC9rYRxNgyQ38s3Gy0pvgWVFd2s8kQTtXkw7In5bvrXmpHjuXn5OSaoEqImzo5m%2FCzTDCRnEXh4H46aOmWXDvyoS2JfJS6p4AW5LKOh0PFo9XB2yagq2sTzxloGnOiL2T5Xq7w9IbtAVhLNyWuxUyCqhSuJ9NE0bm1LJH9QGAqt%2FrArgFERKFGvFa08ijEWQwybhjUiBueov%2FkVM1L00nyG3FWcC04poq0h%2BGwxXfA3weQGD%2BV%2Fv3ev6ZYDx7%2BgqoZtXYTqlDVBH18OS%2BRGvDKvVCjUWH1ZuPqolxktSmvyVe8zvXJpI5AZYry8cFbpoqG2PrmpBYF0z%2FOK8e%2FHR2xPhOUQTtxMiq3Gpwju8hBeiK43q4dOVaI7tar%2FYO4lfnxPOYP%2BjKznNCdRUqEfjAKLQTsZVxGUo1MztyKbIz2bxJARHpgibDjMMmuJCTGemliA4ei5ruRH3Nko%2BflUa28kVCAYYovaRY9j3ybEDk2fACEDMdEWXnnPSE2aXaIITOw5KpQ9G0j1K7s5fcal%2F3%2BxSrdp%2BDfaq7tJpN%2FM503va7oU7H6wK5xyS3Wvqwf1B1%2FgU2oqXzWW9D3GujiJWXWQMOKE5NgGOqUBYFUazPLDZvsdFBWt8qJCzbwUZkPHeByVMfQ%2B6bC4dOPjyymJGcl9bWCpFRkWEnk89N2HTEzepste05O4H2PCiIlj%2BSM8geKH%2Fh5ff9FkRorBcTMMozdhdXPMc3t89BIOMm1hf7yUR0W96Q0SUmOEf2r24iyBLpW2JCceJvvVE%2FyMawjzhU4l3YLW4EeXpTVEB916JU1AUaZI89RFjb1lSJE%2Bj4%2Fi&X-Amz-Signature=e35b02a7f1d3041e9db47f99ae4208a275f41a4ec595ae98ac22895242f1b941&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

- Text Splitters
- Vector Databases
    - Challenge 1 :- generating embeddings
    - Challenge 2:- Storing these embeddings as they cant be stored in relational databses
    - Challenge 3:- Semantic Search

        So we need Vector Stores in which they are key features such as storage, Similarity Search, Indexing(Such as clustering which gives centroid for the cluster and we can compare to that which will give us the rough idea to discard other clusters), CRUD Operations


        Use Cases:-

            - Semantic Search
            - RAG
            - Recommender Sytems
            - Image/Multimedia search

        ### Vector Store vs Database


        Store:- A system where we can store and retrieve EG:- FAISS(Facebook Library)


        Database:- To the store if we want to add features such as Distributed Architecture, ACID Transactions, Concurrency etc (eg:- Milvus, Qdrant, Weaviate, Pinecone)


        Every Database is a store but every store is not database


        ### Vector Stores in LangChain

        - Supported Stores:- Integration can be done with many stores such as FAISS, Pinecone, Chroma
        - Common Interface:- A uniform Vector Store API lets you swap out backend

        ### Chroma Vector Store


        It is lightweight, open source, for local dev and small to medium scale production needs


        Chroma Hierarchy


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TWNPQLBF%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T083159Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECgaCXVzLXdlc3QtMiJHMEUCICqseDIxboBwrl%2B2FdpuyzSzEywTx%2BWaDL852l%2BG%2BcQ1AiEA0kyG8cQcO1SwdMetjz7v95E1YL8p6l8VGFL0zJP6hVcqiAQI8P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCvdEePphQIsMMo47CrcA3zTTOIQfdxVZJtWDaEG%2FEEB5UB5DYIPeXYGClyoAGrKEA3zczXeXiP7WZ0RwHDtzqB4hHavAZIvC10G99s9MvLyRk7TYl85qCNss3BaEyqMmLypQVS%2FNcceHgFjXODl0pz374jnUj5n8nrwdEJqmdHAHq9R1MfZSTvfyDatkjaNPeemmYYzjBYumNZ2ovfnCM9u2UNLfKOm22b%2BQUJOYQMdi5miEuMOeXuS8Ng5p9sDn8mXKn1X5UKrp2doeGEx613xXIUXdUkmYqA9csxLNiI9HydAf%2FSAv9O6RFzBH4oT6BjFcxNf6UyKm8wKqagZcyCsgdf1z0QQOuy82MKJMqN%2BKYjBldGRAvaVMzrfA23Cm44gqJ1B9SeqMI%2BMrCPu%2B0Lbo2d1P%2BamZsKUGb7%2F571m%2FJAq%2Fa1jBEq4PGFrXLMvjMMW8jjz0sYMjNIdpvgTFaE3zvRZ7ojdtkGuk9VcM3aETj4tYtVMpKUXoW4ASu2yOTdpwKflsv5AEiCYOslqfnOkrSjpmkdQ0TOUomaHrTQ6EjcW7S4oUaijpewe1wvWGkKGSfFJYOrnfdM9FyFZJVJGWeTN10x53W8IeSrJqO0mzqV2str4X4JcSEr78PTSrXJrzivUlMNMoLjlMOKG5NgGOqUBoszaCZEL6CrHxo0bQ5aFU0FQw4zhNA1i6Aco2V4K9xhcBbc3Gy0SiEIib9DEBb9%2FnXMn5tlemO75BNmxsLipIzYYV0PuYMnmLmKtApSIXISFG8Ebcaca5fLZ1Z7DfBw1cwC%2FHAkGpqPLP1DPGmV1dCmLA1nL%2BOB0YYKIZD%2FVaBMm9H5MGqyiR3q09stQRN4yhp0sWQ44Y33J1TfMgc0sHx3c0VbZ&X-Amz-Signature=2c751f54560e036d06b07bc61df2dca221e81b78eae1f58f8afc553afcf776fe&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


        link to the code:- [https://colab.research.google.com/drive/1rnMQ0VOcyak2KpNYcmrb30s8wf-ysMGJ?usp=sharing](https://colab.research.google.com/drive/1rnMQ0VOcyak2KpNYcmrb30s8wf-ysMGJ?usp=sharing)

- Retrievers :- a component langchain that fetches relevant documents from a data source in response to a user’s query. There are multiple types of retrievers. All retrievers in LangChain are runnables

    Based on these two things you can create different type of retrievers:-

    - Based on Data Source
        - Wiki retriever :- from wiki
        - Vector Store:- from vector store for embeddings
        - Archive Ret(website research paper ret)
    - Search Strategy
        - MMR:- Reduce Redundancy in the retrieved results while maintaining high relevance to the query
        - Multi Query:- For some ambiguous query given by the user the retriever generates its own sub queries and then according to those sub queries retrieves the data and then combines the output
        - Contextual:- Compresses the results after retrieval keeping only the relevant content based on the user’s query

        link for the code:- [https://www.youtube.com/redirect?event=video_description&redir_token=QUM4Zm9rUlVNVmVJQTRDVzczTmJkeUtoSkp1eXxBR3JiS2FtVkRJSUJJLTIzcUpaVmg1ZlpWcGxtSVRuTXMwZHpZX19xZzduMXRodGN2VXp4MmRwODhPd2JlYUc0WG1iekFtOERCRDRQVk9FOERUTmVsYnZLdThiWHl5ZGVMYWgw&q=https%3A%2F%2Fcolab.research.google.com%2Fdrive%2F1vuuIYmJeiRgFHsH-ibH_NUFjtdc5D9P6%3Fusp%3Dsharing&v=pJdMxwXBsk0](https://www.youtube.com/redirect?event=video_description&redir_token=QUM4Zm9rUlVNVmVJQTRDVzczTmJkeUtoSkp1eXxBR3JiS2FtVkRJSUJJLTIzcUpaVmg1ZlpWcGxtSVRuTXMwZHpZX19xZzduMXRodGN2VXp4MmRwODhPd2JlYUc0WG1iekFtOERCRDRQVk9FOERUTmVsYnZLdThiWHl5ZGVMYWgw&q=https%3A%2F%2Fcolab.research.google.com%2Fdrive%2F1vuuIYmJeiRgFHsH-ibH_NUFjtdc5D9P6%3Fusp%3Dsharing&v=pJdMxwXBsk0)


## WHY RAG:-


there are some problems with open source models or models on hugging face they are not trained on our dataset, private you may say and not on recent data and sometimes they hallucinate, you can solve this problem somewhat with the help of fine tuning where you train a pre trained on your specific dataset.


There are many types of fine tuning:- supervised, continued pretraining(unsupervised) and RLHF, LORA, QLORA where some are full parameter and some freeze the base weights and update only a small subset(LORA)


But:-

- LLM Training is expensive
- technical expertise
- again and again when updating the data we will have to perform fine tuning

To solve this we have **In-Context learning**;- which is the core capability of LLMs like gpt to learn task by seeing example in the prompt without updating its weights


There are four parts in RAG:-

- Indexing:- which is the concept of making an external knowledge base, which is basically the concept, (this is the vector store/database)
- Retrieval
- Augmentation which is the creation of the prompt based on retrieval and indexing
- Generation:- after the prompt reaches the LLM it gives a generated output

Youtube_chatbot = [https://colab.research.google.com/drive/1aaHDTp7KMqLCdnpnC7aPHwLiRIy0Xd06?usp=sharing](https://colab.research.google.com/drive/1aaHDTp7KMqLCdnpnC7aPHwLiRIy0Xd06?usp=sharing)


we maintain a index which is built when we first run the code and this index (containing the embeddings) is stored in and is used for the retrieval, this reduces the latency needed to load, split, embed again and again


but the indices will be created again in following cases:- 

- PDF content changes
- PDF file metadata(eg: -size) changes
- chunking params change → chunk size or overlap
- Embedding model name changes
