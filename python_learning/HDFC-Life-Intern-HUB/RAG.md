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
fetched_at: '2026-12-02T19:07:54.301Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665PDXCDXS%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T190749Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD07ZiHFyqGNwy005h3mTMY7kpD1muGkNw1OrrklyvrWAIhAP3uyLBJ%2BTlgnTdyukP9Eu3S0U6Ee3crrD2NftRQoJ48Kv8DCFMQABoMNjM3NDIzMTgzODA1IgyEX7%2BpiypYdrAp6Dwq3AOrfQdJeXSj121Px28YWwi0SePP3056Ly2cETMV%2FgU9dbfCOyOeJTE7LJikB3td%2BQwEyGY08xgxfyZE9jEe%2BJ1F4hV9OMOnQXtd5q9VY3HXbI6eJG79bhRnyj%2Fu3%2BuoftWG8xbV%2BElPKFKT1GvA7e4Ju6KFEKQyEPAJMJQVdlNUGSQOee51yBxaVy%2FnfKA1M95f0nIVEv7fYgrlOU%2Fo1%2FofKC4fR3o3sJAnpwd4JshYH2LhuYv8VfY%2BUR%2BZ0o8FW7f48c9MeNraojAbUnp1diGGPNBUdjvn9P%2Fi5GwA5oBv8W8C5rDiah0EeXR1T2rNA1WhLyRZ763P5ZiiGcapJa59PA3KaDu%2BqUnpAlJD4cN6qgrRXGf2tfzg9J%2BHFjTNYooPzm%2B9BngFKQoVgJk0EF00VrrxIafkmR47g3vKYQEAmRUA3YcHTpzMy6pTaTlZGjSL4HQNeYZ2dVyj9Eh%2BiI77wKHT21l0SEY8adCK97%2BpVmWSc%2FTXajMn1%2BvHe8Z%2FKsDFB3KIJl%2BADJN2ff0s08SOiFnOktapo5%2BShaGEXdRCwvCXs0A%2BvfcZroJt%2FVPRQseX%2Bw831LllbLjnqyU4ADF3GBexVBXfjI0vbP%2BE1kzpp3B5ikmCUCPFirYM%2BjDlzcHYBjqkAX7p7HQKF2Yoco7U%2FsEPCy9dV3tSawLW5N%2BOn9%2Bp0LkvSaxAqphCbXmRFjvJcKZXepxgzWWz5uP%2BpqClQHMX7d1tImiMHZ0bbEw430SwFTTSyRc6zdcm%2Btvek6SshjInEh2aDVaLsAyTAqv2q0uaFZBriREUCIMATooHcgF5KzEvGK0DIiF9bOJbM4QzJJvb4FhtlDkaAgZtDOWj32DtPnhPFEia&X-Amz-Signature=7e307c6df7ff83eabfd8d1fd03e54e91c65c49ef4ff4cf47565f6b0b904c829c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VE4JKGPN%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T190748Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDMioFvUPgOlegOSaxyXVtjo4Vot796Z2SYmqbiPFvdKwIgTzfrgbrDSmD56BqRBalvGuXDhRxiMIarPKoT2qVoC8Iq%2FwMIVBAAGgw2Mzc0MjMxODM4MDUiDFIlyP9%2FRrY0eXhDjSrcA8V0x6SB%2BIPewBiHx8GOoBXFot7SMjoMRXNKBRGlfcaKVL%2FOZQUBAVDOHMycSc9o1C5J%2BWoAJQOUA0yN2Unz8KgtJpm7POmRd6J6k0xIAVzTU504Xle1GjAkPC3eX4PKJiMFQ11Tzbu%2FFNGxuRHerXMFHWPkbiniBiGZ%2BM%2Br187Yk35ixNB%2B50QsW4G0we0WrjT7%2FnVZx7zKLJX%2Fib%2BSI8jIgroJUT79Ta%2Fe4pW%2BahPsuCr51kvdrE50tdLvZFVHeKaa02tKhi0pBRajoPK1hk%2FAfFwzF4HSxa0mDE9ywEqfwLNGkMZ2Df7SuJkBa9qC%2FNU4jOpXlU%2Fw7Ahva%2B8WFOCGMoWZBUFoHHpTTnUou4Opy%2F2xRBr7jUiX2YvJZKAdeOCywBnp0M08FkdZ3JriBzhHA8S8GLV7MWO1r0Ne7JLb8JXsdePm567pRA7T3mYZTemNRXFi5sdCVuAFijxCZJ9qIIzZomWRxEi0PFMzQCxd3%2BJAdPwHBv1NOTnvZDenx4Pt%2BwhLGzQxs1K0mpHZ%2B7pSxuxUaGsfM5OxMJ5jr6gPjAR%2B34Caqp0xQu0tsM6bkvmI%2Ff17chgImNKrgACWxfrrGqntk%2BYwOu3zFzkoygLfFlz2NWH7j8RzLOQKMPrPwdgGOqUB3qdC7FkYHpO9UhGD%2F7pOXNUIL02qt%2FswwWIJJT4hgWXgt7hCi68JQYLTWYu8cECnb5qGUlUU61Cy%2FhNYOaspM6FW5eAGQVKzF1kP1QtxAcWJsQMUHr4M5tqFrvPlSE%2FYWBOKFLss4y%2FxR6eu%2F7gZoNsWvP4MT7EWJSX4qzy%2Bm5deRZF1WGLusH0cgQouU8f187BmwJw2SPGD2faOFxIGiolXmQZf&X-Amz-Signature=7e97a245af5527272b942724b4c9dd12eb6c6f44b19fce1e8268d149707d28e4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666TP4FZNS%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T190750Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIG3vycZEs7%2FwDvfOf4YtkKme99bIBr%2BmIsy6yoCECoX1AiBuvMHXeOdiR6FnmlU%2F1zHRU9K8XYQLJwQnSWCRaFHsCir%2FAwhTEAAaDDYzNzQyMzE4MzgwNSIMBXjfIZ0gesJ7ELZJKtwD1DVZVqSEliHCOMfa1ZdYplE57bHW%2FbhFbfqPUW6SOfIkiDxfhRPtKHK7kCVqwSeGaypHr4TXvJFG5Yr2rWD6uQjwslQOFV3H1txe0KRlCk4mL5We9EWEopyeE5CUgolNr%2F04aUfgKbpB3DuO4QOEFalBmczxA7A%2B0jOU1eR%2BLCf392%2FHwXnwYZcADm7NCkCltvY4tw8TfP1WK6zgBZw3yQG4%2Bkb3hoQk7SVCeIf2Tw2%2BL5VoOn5qUCVTNqZQH9fCFJDozet8VZ5mk9CMFRxXlOk8ry8ppiJm7j2AAId3RdLX4gY8rVcbJkf%2FJQpptaBscxYAnVEV%2BUxKeiv8YSfIj8JtQmV9sBgh8JyRWakvEwPhgbCCjApWlbVAP9PrnQTct29dQHphVyJSHNWZWgnR6FDnxlw7PbbGQJ7q6e0dcnxDIH24%2B4l2hkxqggr8I9JfKDtkiiO%2FwvSuY3JaXmYs54TGyL1vXaJZvN5XkOEClwQb%2FojtYipaUyH9VPnN2VzCHPGQWEHlDu0vOKjbhPN8fBjDO5A0pMqQIwA%2Bo76JwBAroc9h%2FWrjcBqacLfop05WFL0VM3Os5jPJBIsFz5hhxIUit1%2BqyPWu7yJFeK7vCrDu44zd6EPCKJxrtw0w78%2FB2AY6pgHuBZe6UwW456471wuGFy6V0GVzyDrGanTpNsxkxUqmyM38id6KuQiUtbPK2zIk8rFqiYi6kqPsWEVGM3GQ0J9OZegQto%2F4yEW06GzJ2he1fgt7ZD3cV5SmrdqlJlfvDAR7Wym018JVsFy1sBTgJGRgsNIp24D0Qe1RbL1Zx2z8GppnfzLLUzaEz5b5KdItU%2BKj4EeEfrHjIjR%2BM%2F2d6wUchWqvzcx%2F&X-Amz-Signature=ffddcd554149eeca4ca5c0f4ecb3d50a6f64c74fcdfdc23bf54faa4f88f90cd3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
