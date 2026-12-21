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
fetched_at: '2026-12-21T03:05:10.951Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RQTCGNEI%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T030506Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEEaCXVzLXdlc3QtMiJHMEUCIHbRzP0qH44XC74Oq0JUGgbbN8CLbEP4gRnmAy%2FW3AngAiEApo9Sx5ftSJceA0dmGE61SRJktYka9FBBOlvGqHrK88EqjgQICRAAGgw2Mzc0MjMxODM4MDUiDCvxWFRU3kaEWmQfQCrrA%2F3dX4%2FeBDh%2B6YXcCInpbvKNa6ByAHYRJb8R8Cd1OiIJh0gg5xThlZ84P%2FPrE7srTECZEcPnR3Aeq8wvXOfSc582nxWdkaoUfn2%2BcwkP91UNhCTywHsGjzH4WtsiwWtM4ExxJhvF29rPXnkyuNmdQUgxkyepdj%2FXlHrkVGxsHw2ZwmM%2F9I2svqbwrXpCZARlE%2Fub0JnkP%2FyOu6xpwFfg%2FckGp3EEbf7Z2UD%2BMCcxLNmq%2FsmJ20GM01vlvcSAIWWcLUB7egGad374fnSduF6KVM%2FCobLcIXHyvm0NoWqeC%2Byy00LM4XZI1t4SIi2C6tDxl%2FiJMcMjsF9yg2B20WQUcVPe4%2FLMCaS7q%2FZOXUl29V%2FQ%2FMojMp4vaAhPrpfArZNTvyTxS%2F1%2FuQ1HwO8iAaC1oZ7z8%2FJHRyS2AoqxExYulsQ2Ohj6A2SuUSEqc0DV342kgspz4bwDw6Kfsd%2BaAm1RaEVH3w%2FDKbId4vcl%2BUtnAxAFwx3pPrHvKuMpUWbrDD%2Fdt0belJiXzEDX2p6qeA7S1FaILWlMNJxjFdB6rcbJk%2FMS4xuHySr1awSqxg9BMqmBkfnmzW09SwM9Cgbnc2zQQVImpQ2JMrzaGvXmqZPSA7CaJwVd9DekH2fPHYAbJhCDVkxlpWIFVAFGVQzZMLHnodkGOpYB7P%2BJ1wYkbyrepc77z34nWOO1MvlzrqniNxxDGssbgVEMVo0HANATaK%2BPOHgq9BfjBpIrBnQL%2FR2kXibspBzMWUpDZaUXsyEmE6MCVyqrEEnM4IGdVpq%2FmuiKbNkCrPjLzzloAwNnGPVGlcPQhcv677k995heQRbB5N8IWRUsDNAXG84Q7SvjjZzfk8PnPPs2BrDghIKe&X-Amz-Signature=8aef247a9f8a1ffb96ee7e30ac68ce28aa62355e5ef92520d94a7e8c9dd2a18e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6a701cb464942caa&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YFVIECP5%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T030506Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEEaCXVzLXdlc3QtMiJHMEUCIHgAW%2FYWPYk7LS2pXpYQRGM0KpEczt9M8GO3IuMZlHFgAiEAta6cNsrSeCium4n0fHe2pOw0kNXcPNxWU%2F3Lgax%2BS2YqjgQICRAAGgw2Mzc0MjMxODM4MDUiDKyhsJfJ%2FNcD1CAfdSrrAwnqj5%2B3ffLmm%2Brp273k4gAZd45MiIcJ1%2FhHe0wq5Q8wK1qYaOewXJacjtE70EPD%2B0GZXHPjka6KAatVnOucz6%2FX7PlRZqrVqTUigj2KoTjlH0sXndrqZlaWBcFA65GSSkMiGRjHTTSvln6wRnJqnsm7ltsyxGrcoZKhnVDwDt%2BLV7JAiFewJaZ1UyjK%2FkUWXNOflhmb7OVfavT00MRqjRcK18jy7Z39F5nFqDf3xGPZAg%2FQn3n91DCGf66EbM7mkni5prTj83tTl%2BQ2dSipcvePR9P2Me5wNwEACIbtk3Mcpy9TV8HNgS0OPY7GOBMnyOIKe6p7xI0NDdFICyOhJsL8rarMcPCBemOA%2BGSecHmYtyC4seGxqSY15nSzzIFzzi%2Fq0epd0Zj6fCrhJDkauLNftkWDfWDCGh7agKyeGYXcivKQOokFXCCtQl%2BPVw1ic7uUakt%2BTn2epAO6nw%2Bxp8IJYRZyOkt23f0ylc7qO2%2FfEdUD1qdWeq6v41mRkE3kuY9C2BmJBQY%2Fh8IIFnuJDkTHAfpxAEPC%2FCSORzsHu1x94ERqgkcfgfMEXeVMYVXsvTS7U3lD9KdolsQgB%2B34h1OBXH7STlrY6TcEsWmJzN%2FmDC3Bdv0LywQeoJcEzLlL6Tshcb9D%2BFR7TqWIMITnodkGOpYBBot7VDNw%2BiCvoCfmNMpvpmLCauXHPBXTYU3g9d7b0Lq6vTuZ62hX8II2q5AOxINub43cMvpRqsFy5Efq83Xy4j6Ssz1BCMzZxpCyv%2Fs8tEbhZVbz7l%2ByI4gSJ42n%2Bp6drzEpDBZxZejytNvYK%2FGUh%2FDQctX4hMAXMf9o2BoeI2vrhHbbkOKmaOzNcOQ5NgIuf5IES1kZ&X-Amz-Signature=6c0443c00cfbc791f96434b88579e82c888d9ddeefa1c6a349a970a4739d9f16&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=69f5eadf6dd502f5&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SWDSPIYE%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T030507Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEEaCXVzLXdlc3QtMiJHMEUCIQCfRIlTq1VvO05YU7O5gImZjlfleEddAlupb38%2BiLy8eAIgKYcZ2Y8Ikj7eFNO7uxFPBgrI%2Fkh3jlvpMiJ4NeQ0GlUqjgQICRAAGgw2Mzc0MjMxODM4MDUiDK5m0ErFXuplq0QhkCrrA%2FpnKNCGM%2Fyqs2HgG2JBmWiuvKCnxQEObwq9gR50vjmgPgEbQg1fx4pWXIJ0NEH4b%2FhHMnR0MEBEsuwQNqMMgL%2B9vpv5SJxMiAsGOAPBwKIQ4cY91NtrDNmF88GXIgRjSjphiO2Vi6dUFsKuAPlcSuZ3eQJlA14%2FSI2RX3l95aVHrY4Jsj91UX%2Bo6I0BNW4Slk2M%2BXw32x60wCRV75F2ToJ3g0OLOl%2FtL74f3hBl6grPWQHiR5N0g0ZtV%2F60r8fWArvIaTLfTQbZc8wuQt8fmdb2PaODPtkLhkp4RJe3LKFi4mrqdyHkKSmxOTdlFPjSUrSZtEApjqkzf5G%2BxQ%2Fpf23Engv%2BCvKuM%2BWdH4hOfzS2cKOd9Ro4wGdPJO7eDMAJAoEF2mLtN2bhNFLuCMmbcH%2FfxkYdq1kUdvTQecuZTApGf5j1%2FCqwLO6dRazk0B8ASrxlF4omiLCeBErVWIaSTQMkVOTz14%2FoyPe0CpjPiejC5lVU%2BZOM3GASB%2BD9RlHiW9y4U0m7fyFk94nsBC5WSnXJm8OP9rCpBMIusGK3EQtzbuV5TSnkX%2B7agLbScSyjxumkGyeasSVSSTZMMi0nm67tU5WPgC1CMP%2BRKka9SaS1tN1rCKWcCPZD2ecnR5IXwUfgUzBOO%2BYObsXRMK3modkGOpYB4KpeKQFiQXKOwNut%2B5W9d7VHKXwtZ%2FWcycfkN0%2B0LP6%2BdFnsnUyyRNG895WcgRo151d4SdnyAgAHNjKF3diHjbJzvyplPZHtuZNrBuCrcCFG10hS7wZCuZCUJ%2FPO1kgO8v6NSz01P%2FW%2BWuSsGu1NaCZx8D%2Bkt%2FxksPyBqwc863UsxMvLlwsDI8wqa2WYGAh8H2oLaSwu&X-Amz-Signature=9bf067a32e75103081cd029d3162cd8af60fb7ca42fec4bc756048294c21d699&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=568c9940e1128e8b&x-notion-source=api)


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
