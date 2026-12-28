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
fetched_at: '2026-12-28T03:52:39.355Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XKHRPN7Z%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035234Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCnDFwENr8hWGVVe7pZ88qc2oLSBRo5HZAdwXfCSPYEYAIhAJFWn43XCgXtw40wDGTX1QTGV0NvH9sKDcXlv%2Fd%2BrE2VKpcECLL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzaRl5dmkQXoeUL4b4q6wP6sAoB0lEv%2BoTxzagUN36L7D1YbsKzBiB5UlkPXDWFJrZYxPD%2Fjhv8DB5IcyKDqdtxJak2%2FbUZnP%2F2CaPtozrXyXWhAbWIImp05gRemKmGUKZnrYoEC7UtsIAr7njlgD07%2BPIwK0kz289CXENlQ1bzoRMBftb5N%2F1ygCnaIuAIkASZonzoYPtp8luJjyLIDjhhFJ%2Bv7dJcubzCVz3de5SB%2BHUAnwwSRvWgoQAs39bWziDafq8lsZvwbXM9ZRogEYmsMoJmD06NiyaKxVkPgNH1%2Ft2kYrJo60LEEqijv9Qai8GBPis%2B2gFyZGlAw1Uz%2Bd8AqY%2F6dZmR9%2FG7hPLg7LgzKYbN9luh8WEmzX89geTAt48z6PHxmuMDI%2FbkRju6UlO4s9%2FBw2T4QHTO6xOiwaxyxUk16lsjR6YW%2Ffuk%2FL0kA2XW3UoPomGJqvwKDT6x21jSiVPOGUj1F40pQz%2FXejx9owhCCMle0homvkySdSdDeeaP8vWLSdOZh9N4d%2Fop%2BFSVk60P5QkyJyZcYxWjGpEflmvoCZAAUJ7g1sKIX6PllkOmUmfWCNc4R7uOMshVH6yzr00Rsw6GDhgiMCWwCLnp5TIJASYW%2FHv6j62Mi6RarR8od8H9w%2F9zOq3l9UZPPTqXMTV8dDA%2Bt9Qv3zCs5sbZBjqVAZ5UYwYv21HSuC6BXvwLRJjuu9GLdRN0uj0Obv2DdQB8Br7XDGkSlE0F96833W43iSnX95HnDI77ujMkcM5VPhev7OjGd%2BQBbe12tVMuyol9fb8U%2BE3EZonNzO7iWKhtbjn5g2X7ScOeqkXaDUfUutYAaQARK2T8M85gjUVw4VaZPCfJcRx9UUi6U6n5CTDKqRchTzbX&X-Amz-Signature=4329da04800680d51f812063dbbdab2f3d71184daebe994574b7eadb392702d7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=11aaaf08a6d28f3c&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZF73H2BP%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035233Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCH4e%2Fr%2BApfheBRfMzAvjULIqY50BawUYhqs74WD1cmIAIhANxIM1Fn3jNACSvS6tWt%2FMjaVUqSv1tTr2ONVgiM3GRFKpcECK%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgyPFqtFQ6EpVcKNVXYq6wOU0rwXNpKK4F93Wzlx3NtVYWFJkwhp7%2BrZ8ojC4QrfqqS9Kf6qcWg9Xq1o1mZbU7mz9I03To7WFY75vWissCVakQCkapmig39WWmv%2F0JvpgRLUGDFYUYP3%2F285xTqs6QU5AjPNGCvtpPoEsGcMohzdpazC3pPJm3Z6jngrg1l8l5GJ7VkjGUiJtoxVfaJ5X42BuERzW2teJ159eT0XGtf2UP8FBsrZF4rLz0sEqs5E%2BJempMv4m7TqLcN0oWdi4VDfUwQpbKxE9qxI4qVR8QfAyBlwz9mZultVv3ew9E54oh3YrDwgeD70ndPc3nljFs8yDOsLZBjc4C7CUskzzM6j6RI3Bj8DL4pMCjHNayX7YFIuzEzhYYZsbg4PXQZlI8VaBAGffbgNmRODwkLaPkjbvPm6DSNM4aBxW1%2Bv1WITuTUlWtiLM0SAFnX3Om3%2BA9eO6uB7WPjx2RDsc%2FqtMiecIqFL0V6Yp1O7spACvgIPhFHXEGQ%2BifuyQh6ueKGwDA15tCDHBXudvUXl%2BLyFqzNgNLDE021V%2FF7Km%2Bafz%2BImyFbqRnL20aj5st6b79By5%2F0bgyRB%2BABVzYfVrAymK7BY7Eq1hVF6XVLvI0wAkYkCVH6Gt8AbQOzJmWrBxNJ%2BVVWsOm%2Fc6FQw3G2GZTDZmsbZBjqVAehBMvTM096TbsuYR2HFWpunwRo%2FAZkUczl4MZu3QPoSEHZxBqtyAri4QP00HjwIFdZryJX9vS7ChdlkA39HdHPQ0sLabeNCI5ZGKvxcAv6nLe8SZNRgdpqFhB0WuSR3Nda2UrFNaGAOycIzcTtP3DvkiB6FuPmkbrXupUcKN8DGBwmpZAetuK%2FF%2BDCWOm26XDnXSVo6&X-Amz-Signature=54ab5db51b1906b6a2c7d828092630a15ce144aed82c46101bf6e7a84b298036&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5a9d1ba9aca79d4d&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SWZHPPBD%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035235Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCCgejMmRw2VzvlsDlo6DkXqVbnc%2BNz3dGpzt80Vfhk0gIgWPFKc7U1VCf0uwfLq5H88gLb94UEKM8IXVXhxq6h7fkqlwQIsf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMuewNu0d7L8RK51ZSrrA%2F%2Fjs%2BF4SnYmKMMcLcjKtYEVCzHEO89VtNKeu07ddVZLovrZPWfL6o8DCrPF5j3fxzXEwVaJU9ew4PgfVcBnN2Sl1YtQtYbTNKwvkih8ItOVvSSrDVR9aoE4mjnWWUDm%2FFpg%2BcC2u9DPgt2or02iYnh8%2BMbAeVbM%2B4xPnww3tJqyReuaAHS8tPB0LXaStS5t46yFYdyDMYmoqCCIAQMYjvMX2PtHF80ZJqaaZSmuNJxNAslpvb9AD0fk7VoG6Sk7SNQJLsNIRtW92ajiwOVX8j%2FXo0Bkpi402bt%2BsW3DdBGXg%2BVApvQ0R6WTEJqKT0NocZ0EiqEksaKtcV9u5ysVe0siUPAG2xnfTvm%2B%2Fpro%2BIXJ3WxI8rgPVHX6nyE0%2B990UjKlGXZ%2B%2F1yBMH%2BJxcA7N%2FQXTIULlU7MlP4%2BlEOONFivxEYSnoaI2nOTbHtQjgWRi0L6r7lHTEA5MUeqp%2BHR%2BfAC33vkf35TlH4IWPXin938UPLaYZuNn4tGbAoJscxPvkGOvG3PoftOyR%2BnCAgTXxjd9k4d7bBvKUNw7wgUOAxWSsezTFBkKun%2BjqQ%2FyqykhtxC%2FKiMDOGbQN%2B7b%2FD2SYX4Sr5J9vyTaO4sCN5j%2B%2FzNMaYMT%2FtB4geG3skD4YfUe7Gr%2B7dEV6l4e%2FAZMJDrxtkGOpYBh1V%2F99M4I4Pw8Yma4zF7gouEctZlHcb5TFVp7KZENQt4K90ZzQim3NOcBBAG98b8596%2FKXxq2V7c2F427tF3GZLchgLuwDr3DP%2FOzw%2BTn%2BPuRnzo0nWrRRmNDXB3VFRkTw6BZHbAtMXc5U83uVlpt1b1zyWhqoyBe8xgqZmmLk%2FCRRYS6C5%2FutpGeyp%2BMgEn1CnRI5ka&X-Amz-Signature=d2078c052b8c17fd1b7e713bf2818d55f5c435c5b385f9af45316e00ce2c8f2c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5465d4bbc9446881&x-notion-source=api)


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
