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
fetched_at: '2026-12-24T04:04:41.920Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663TY4N532%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040437Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCfadEmQvDod04OCVGcmHAgcU9zwuQxBb6uKWZ%2Btgr2cgIhAK6lJrYoNKLzyIRRLC5bipDFpxkKAjZPZSTGK%2BiJBQh5Ko4ECFMQABoMNjM3NDIzMTgzODA1IgyHR%2Bx%2BtVZeT0jK2JQq6wPsQ3LhPoXYvONSL3FddUbQrFhq%2FlFSwoNT9JLVkLrg8u8kizS8HU1bxAnoQjhYFfv2hqxjYO3BDn2J5OhwCN%2BkFm2M%2FXnu99OvOROafznlusWzrf1QIY7JCjUdGHH%2BOIgXtglBYAiX33f9IsUn%2BWY6JW5jNC%2Ft4gDjP1tMmpPSCX6iwjW1C7%2BH1m16Wl0FbkJ3ryU3wxoiQIxfyNOJ2S6%2FXiGJwYBQBKZ11WJba2P1nwJ551YXdVEcJaIJS1xaQZjJ5kEKL8WgYt0OucBnOiF9GOIkgU%2FaJgk%2BlbMiXLgUNdQPiVap%2F5DHRS24WhWVEcgTWP4EMxuCKqqCOhpO0sdaSRWr7kx9Bmr5UzMLpS806GY8b36cbME6%2FTBn96o4V%2FXODZKWK1Cb%2Ft1ziI8rOlrBgWKx8Xyul7K%2FttYDNHB9AO77GUynevvO8LNMQJumt5nJh5DJXwY6uAbgPs0Sle4fzJe%2BbrZi6jo3ylXxfvarcKCnWtwpAqFnmgMJ86rvt%2BKEwIpo9NZC06s5dWvX%2BymmpBDzHeI8%2Fn3wkdyUxeICbTWt4yzIOmbVQ314oIqAz%2F%2Bp4b1vozfTBFECvYsImdEjEt4lNFNZ36ecVVwEgqYye3QPM%2BgBjACy%2BN4ynut0P5dU0ebBHQ9lPKl73zCjl7LZBjqVAVw2M1GsZ0lIgXLoy0uNcwFYWGiK232kv6gPIOpoDRFDX%2F8n15CIAfXI%2FRaZl2at0U%2FSPoPArJpNGvpqzyYOHYptzyqzcB8ifa9G1NpYzI4l8Uj3Ro5AUCFyfTfRKZBd3PznNULJC0yZuBtBs9LqK7CwyZS%2F%2FDFmOQ0rNZZ%2Bsg%2Fcn5ibHvdZ2zYms8FoLpMvcmnd9IoX&X-Amz-Signature=7e9f6d9e1a4fdff331f3d447ca35ea38a17e5dc90b2c33e41ce69b6c2e9cf3e5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4727d6e1ec39aa47&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XBUPCM36%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040437Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIGFC8z2L7mlByU%2FxwUXyvOH00ShXWRWZE%2B8QtSXp4hupAiAme0ahRa0bjpLsGztIi7BsU3OXMlvYg3RdOTt5c1Jw2SqOBAhTEAAaDDYzNzQyMzE4MzgwNSIMQXMwyX6bhQplW9C4KusDav6Oi5%2FKYaKNLOFvGmy65gJSinvWaznV%2FHvvHRGmOcgPpkGoAePOqk%2BhJv5%2BdHQrilIb%2Bk8Qc0PxUTAe8wgdztjIUSrtJ0RKvP%2F9NTXX3t9%2FM10xYj9Ath0hVJ3OEt9YDUXJGBeg8Q%2Fmea4RhrtPu%2F7T5FJWRsjKynAW7KpFKgr8LV8RPg2HZ7pEWgEWn7L8B3jFKWeszvUD3f09ZVtG9uClOUsV9HCqhmjc0hNZh2YI%2F9a4r1ttQOLwoabNi3%2BNG1Y25BQXSn64o5fF4C%2FseKApP1kqiz8Dn4OPY%2FFDXAiUQvU9yCwPiIptx59wZBbpr6L1yI8%2FjYdO4ZVogJJvv83gEYUcaj%2FtUExIn5nvSSTuHNUW9rtFxfXUAXnCQIppGDO6CCiL%2FzlpoyQV9Ms0AZrtuOZrd0oHt%2FlLYMuy3cjTxwdpLj3BsuhuvHHhqUXL5I0BL0fUXYJxlaiUDZN5%2FxJ3e5n4CLU6LDkwXvmJIb1YbhTSQkUEvqCCJ1ujBxBYptw9ndwSUFAQ8HVD3YG5%2FF8u%2BbS%2F8EHKuD1A6MDC8%2BYS9CDidPIbaqbnU3X5jik7Hw4HtrUO6xpi%2Bp9qoDW9o0yDzuKZen0kieMi1MpfId4vbVTCMWbU%2BaiVwaUdJJhXLqbI70bARvIRWRwws5ey2QY6lwG3bIWKy%2FSqIE6CWx7bIbs%2F17w6lJZJYrEQZitO1SCN7h61wM%2F4dUNhZxHOUU7xWFdfYnvInTxVm3L3LanzywHOixhFQ8FN9XC8fbE%2Feu61cXPAFERp0d9I1KaKpSxxxKokJMJPXPHyK09ID4UVlNLIxUEexX1oD7CzFnFXpEAXFZ%2FZyj2a6BR2P64Uy4oREltUKBhIlA%2F7&X-Amz-Signature=e8d2482f69a6e95f0c73979cb0aeb42ad4d81643796eb6691258beb2f51e4a47&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=143e835b190170e0&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WQK2SV6A%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040438Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCxoTYxWjjIU8MeW%2FTZPREipQFAQB5hw%2F60KAFsY1ZcmwIgaZgaexVOrE2fulv4cdHQibIaSpWmeXpzqIlqhavX%2FPkqjgQIUxAAGgw2Mzc0MjMxODM4MDUiDLk831vjkkLPS%2F%2B2%2FirrA%2FkjXNs1%2BXvAyxxne%2FgL6JBqma29X4%2FgLeAN1V1a1g2czrMjx9HVT6mQVQ1y1f7IwJO0iwgcdXtS3qJoG87GdCVICzlZPQzzzL7gMN7InUvxHviUO%2BNMr6%2BEqrvIvhKMYZiTDrWTvjTt7XgUkQ6J5fVIXk1i9Gi95ci72O0WnJ%2BJCzcDMiQ6yYV2c1iOpCzQ6JNPcbZnGwyOnA9P3CeEThmug75gsP665hyGL6ADIwGjrHS0Rp8cmMZRJOZv6SYW8KYuX7goY4Sy%2BdHmmihSzwU3EIOKMaIEZLp92xq12FMv6qAr0OHKpZMlyoSMdFb%2FdWsa6NL4SGj8flvtKau9dLlozpmDB%2FAdfljdiFoJFkOBuD4N5FAG%2BBL0%2BPqpU0ZopVkijoBE3wQFRbpCWQiJbe8VkrKFi3sOxOghllGbAtNxppOIFKiwyt%2Bm%2Bs7sFFTcX3sy7mcj3f%2F9Wlho0ryk6AiyK1RY506nhPU6Pqd1Y4pF619eDawC5DnmioVrefAzU9ZRcrDMgXIo2Lr8c12b4O5C0PzFiUaHqUnONUvnCDjosZQDTamlNo6pWYYs64W%2BRtgKpKxutB9IFy4fMg4Bf5oH9r3cBA4j%2FoKc7NuwmnZplP2d2GGIojRFfxVL0PgCUU4GUczavjmH7DWpMNSVstkGOpYBwhQrCwGgBMLhs13HQ6rID5xPpWPrSpeGuIeJPGWZtJCJKiWX%2B2qANvBeomnS7r5%2F2xtJMUKH88MAiwXgxFTrfgPkxdljqdmVgwm9QMvkDOitkkK80b63UUCT3KAWWetSZFP%2FKNsAkwMVKICYlkZKdmnzed9%2Fqj31sc7WsJXwZqoD11caljyVFfbqnzeuK57QMr%2FPLO07&X-Amz-Signature=8d786ae5b23bb4c1059c42d56fa576a9a70bfffb168b2e1e79a69e799b4ed025&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ddbf7b739b92103c&x-notion-source=api)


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
