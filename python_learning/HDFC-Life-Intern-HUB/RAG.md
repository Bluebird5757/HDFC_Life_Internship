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
fetched_at: '2026-12-18T03:10:29.643Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZUPECDYD%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T031025Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDbcsbzpp3OeJl2fWatDrDt6VDlaJK75fT%2BLZavnbsvaQIhAPu7B2T%2F4YW1UBt4bsGAQCwGjGJzeUtDofi3esUNnhL7KogECMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzxgOPG2fiITryDZ2cq3APFseVyykvT1DzQ%2F6TeJjY8cegIH08ejHfLrqoFEoVFA48h5wAg4ER3dMS2L6QDZzuabk73vr6pRzlhddd%2BquMsBcPE9m0nBliWK8lw%2FO0JhuNNvBQRJ4akXcatxqOGaYLc8lxAbQyIOIYUEkDMCGCSTZRVN8wS7Fwh8tBChjs2Ad%2FpObyM%2B4s9KUBN5VgKU59kcrTv65lUHMCR0unRrPcjlpSX%2Bqm3jZj98WZe6HsXdAFLgmLcQAPiWjdgEl31rHCLGRLack5eb17su%2B%2BvNPfz%2BcW4x6k6fd3T5jJAsb3gaDCZqqz4utTdAE%2BctpHsVS0ZgOwvEsi%2Bl0M9dIf6WGca7lakJo%2Fxyd79pg1C1y07rGhVx9IQL5zBixFVQ7naNsu6YOAKzxhZBG%2FMxYsyM1fONoeJMnugHHjlFhKdLjqXEZZek%2BVkeHc9mfe0%2F5YKgepI4G6lhLxkIFIcWwve7ILYubhyPRyypQ67s%2BWUzTaAFGJZaDv1j4vm4mOG43tEN3YxMwp56GmfJs7w7stDC7hUFqB91jwQbDLkGFytzHH6dlCAchiR%2Fhbym%2Fx3NvMuTSkvktHJCxVeDT7TnjCs7ZbqO3JTX9thdKNLGmyHvuLt%2BQP%2BBK3fDMj4sy3oJjCmtZLZBjqkAS5dWxYNKqDSBh19uqieZ%2B%2FhO1bPZPGKsRL%2Fz6FTMny0nSlT0qyYJFnoU54f2XdaXrjLOk4xI4L5O83EhIQHCCU6gWyGdscg14nbQIqOq6uu4pD9rO2eA9LtyC6Cc08LydcTii%2FJbNQhLBnHGnVOfDg4ZwGV%2BJfrtbWZeWkF8ojsyjDpQewzEh8FmuZ7uNj0wonvTgUhkWCEK1sgT1iuNkPFdtXD&X-Amz-Signature=1730154d6de35accc20b9abb9f4ccfc1aa81fbb71656e08200cd92660f1e11a5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=de81d5779984c9cb&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666AB2DXZF%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T031025Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDKcHXTesUJ%2BVRSt4bV1BicFMFy2wooGP%2FFQjCKv3C%2BkgIhAMr54S1MN2kQxqFvFm9NeuXmMNRqfYoUDup68to%2FT80mKogECMP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwFzxg9v3DJw%2BhZSIsq3ANpU0OV8Mj3H1hEh623wFtR69cMtcOwll80325oSbJOKm2k5K21rJzzxVQFR0b1FBxCx33B0ipPgrEzqQ1SDQcElKnAVqq40UIcqbkIuFUZTUc9dNuovOXqlFzCz7MIMCEwfoy5EJjLaYEC08MXH9i%2BFDUDUVXJxupDjL1X8fGVfIT%2BZDSH9xn3zX5hIYb1LDDWRYisF9t%2B7zx2V0lITB5YlochOE0BEIoTY6ceEnsvOyJuZJqRCtHytaiKIt0Fxm5MQsmPx%2FCktn1CqqiANr%2Fkk3%2BThakbHWPoKLmkg68OMVi%2BD1Yaf5qm5OpV35QxMv1ku6NwjSOPanhNW0EI6J6fuywNY10u2QFdQOpOEuec0haCnkYTRF6Rr2KyW5EX0h8XCGe4Ks5Cga1Bj%2BMa38oFD8DW%2Fiv2n14th50FKegjT1S278EKYoiR8T0InUJcIEQFdKfMz9p6dz0X6Oj0nTV9IjNiJ5tNtxEJZuPIJecUAzCybfffm1ABoFQoYJahyBe2qe8bnmV3njsPkSwTGH63v52J%2BWx3OR2iqcXpEbIym%2BGdioasxrFJEcJUz0hiu%2B7kThLSgI%2BYARWGDkGBqTuEWtjspDHfSKAcvud3YWYPjWmMvJFc%2F8HdgEFR7DCSs5LZBjqkAYYikUxI4uaToxN2lMja94b7LGZU3GSuAlcFJFku6Ok48xZE4ukRQx2ewK3erN8PxszXg4XMLZhqEkN2ugQUR6AkyApYG%2BShhUa3tRKgURYD7tXv%2FBGzrcjQpIe5E4AmWjEwPEi1ni%2B%2BUWTz3ycn3iHbHDPmFpPX%2B9FsN6HpN%2FkHsQj%2F4O2tqTIqi1lChSlYF4Z6nvQ9XJfdH6oV%2FWsZ18jInFnh&X-Amz-Signature=4ad61498db383660efc4105d1680983e7369e580998be3a4afd3d7680b0282a0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e3660bbad6ea655e&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RAXSHX2R%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T031026Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC3bN%2Bv0Bk6MoPCng6C2ZEI4SbdEhrzeSt0IIV0h%2BNMMwIhAMor7dGgGV7H1ULxH%2FK3%2F8w7VYfJoUOTeedFFaWHFgp2KogECMP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzEomCRPzhLfSkR1MYq3AOkzbfKBq3wpiZGPTZWvHCcj6CfsfSmRVXocLmpRO5tPr0LDnmH6VXCLYLnwquvaDWoj2lyNJMxJFmevk9FnB%2FXSObrvCFQC2vM7EgZ8eKMV8XHgynVgWi1p9x1eJBsCb74u%2BUlW5SpT7Nzto94prK23oBgTirk5eGiuN7WASXibNoqXmUL67aAFQnaxzN1%2FboKRWo7BqrP%2BnC85BApUiOUEOA00IzIrzbrneJ1owCBA9bHJIcQ1f7pZwZR0ni0WSuLMS9ERuuqPdKP%2BRYQZdeqm4obRfNfPvBx4DIqnf9Y7EucGSHwM%2BQPx%2BvEwXGy0txr5Nrn4dr28paqX9pI2PgbURIzu1Y2EahlwkNdIxN4rL9wXNBzWP3JAYYT6jLLQ0tGNhom4Jeeh7KpVxk16XmK%2BdjUlFcn6EQO9WlbtT%2FX7N2bzVc7e7gFofEku%2FXDmyFvD4qjOMM8QeXNKl4Fxh0f7N7q5PHFSUIk7T8fIgKfFGzrOzZWR7byQWUKJuFWHD0V0LMoePPnOuRruD%2Fd691Jp38tyIpWrkLuFf7B02RnIAQgZ2puRyiSyRRIQ4ojUk1q3D4MaEkS%2BC5s8b2hFBoD%2FY3Iy5MiPoA8IpuTWYCQ6%2FsOxRpxqd88Ksv1tjCZtZLZBjqkAX9lvTIsezRRr9I5ctnfchiMf1i8N4HT5cT%2BFioLklCm%2FqosWbBt3lXDLD7Md12iBUdQVYWfxiNEQTqZfVTAP2GlNxFVJ9rzLWorVTGrv2zMH1SaJtziW7YujdgzU3AKFi6B3Ysi3FG1VwVDIhH4sfEqddW9433wCaKEbRmShPpZNw6A3PcHUAvYIBQLSz6NAkCGhRX1c%2FiOBJMJbrifbtjLk64i&X-Amz-Signature=83ad728706d9babb464f3342ae46d527f5bde19243c7660d84e9513982246aac&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=605ab933984e31f5&x-notion-source=api)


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
