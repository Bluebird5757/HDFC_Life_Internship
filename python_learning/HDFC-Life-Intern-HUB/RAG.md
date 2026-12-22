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
fetched_at: '2026-12-22T04:50:29.774Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46673VUKHXW%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T045025Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJGMEQCIBXysxnLL2ss0ceaWaGizde8ikU1rjB%2BGT4x%2FUjm5k8BAiAoYnCz7dH5%2Be5aOzO34VCH%2Bkj6Wh%2BRRAd5ZFmHrYsHeSqOBAgkEAAaDDYzNzQyMzE4MzgwNSIMrSj8p9xyq5mskIdlKusD6E767H4Igi0576uuCGMlD3h7LBGNx%2BfGsdFNZbISXSk6QQY6Hb2OgH9TrV0kLueOqE%2Bsb7wltafhgbyl2UbYH9oCW48qjm0COoHsffLwxn6%2FMyntVug43ThY9Ng%2FNgoJEakiWA24IQRcB0i8nMxVmPgc8kQa2ij24Gr3S2HZiRwc%2Fawn9NWs%2BoU0TLgPiD7uNdsYKUwpPkiBw8TlIJia70R%2F5gdeqL1qL63TizvyHoTbqYsGnV9pD29USv%2FLJHCNmpq0vNIa3GqCo%2FXRPwFD8N17dkXMN7ut4OmJsBprju3HnrotE8g%2F2%2BLouooTu9hP%2BA0qHtCR9gwKip5TNL2d%2FnWCU5cknYmsj2I2jM4ZQ9eFM4Fat7o1vihR8mdAFnzkwGmD4fx4DtJ974xk4vJf8EQdmQZranlq%2FaTJOq6STEDnqMa357lh5INRzHfPXP7ubPpGv9QRO29h5GEmNCiOf8t%2BIaB%2BvxarWVBhqQgQF4%2FvmFxTd%2FQVuVg8qeI9Lga0aTvBr11FWUMcYARcuALgep8GwRK1x0NRsp6CaWlX2sd%2BckVLaBbkXrzSV%2FiJu9H%2BIK5K%2Bu6JHg71BDRObXC8eIdDAL2zGMciol6Y9GZ8h9R4EhoyUJfGOWPXmJb0Kf%2FywHwbmhi0aZazgZAw4c2n2QY6lwG%2FzEa%2B%2BHYZwLD%2B1e3eRSs4yM%2Fm2Wxw1R7W33Qtn%2BiQgJIf%2Fd0PDf8QGy8%2Bz8Cc0VIdE6PmeTHwhqzdlmX3vfh4Fn4XyvzeFqzVDH72DaaY4gHTmmvKhK5kJmZCOkmcZx0fxlW3j6x5sA4rWwNKfrhhcGCCuh5o0qHPm4uEtGjIJC%2BAmfIBFa1c5MiBwU%2BOy2UA92mOsivb&X-Amz-Signature=d901864bc5af9cbe9c6c4f12966c2ed912c2d5460819fbacff7c015f5aeba2af&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=17683265aef63ae7&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666ZZG4VQW%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T045024Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJGMEQCIG1BcaZ5WJIOPLy5y0ENwVUth8HkeZhVJd3IzE284aQCAiBnIQ5%2FfZDz2m%2Fi20NzNFiQwsmSHsRoXq8f6FtXhZMo4SqOBAgjEAAaDDYzNzQyMzE4MzgwNSIMw27RNeePZsgI0Z%2BYKusDtZL7IZ0oz4CTZlck2X4FKU1WpFxFnjc2k3Mw%2BMflfghpC8IYpbv4oxjawOoAnReSFOoj6Fcyc3ayt0L8nQM%2BxhJRSFun4oeDIhwSzD9CHuPVOQvxrIwbcmU%2BTdyONgmck1XkflbTp0CdXTnrT0JKE2nz3vHZktjpFiqQRhpEAOM%2BvdpWQIJaN7FzH3tpybNNoEyFp8qIMRu7F72nymBxHmF%2F2qNuX8pDXPSRNa6u21bVz6ArKDfHN%2BrkJAAxsp1OBuAKd1thwMhmbbomHgUFON2azA3TiepmPCOVRhpkwV1Ep7xKbU7TkfgjXzeg51Qjz261DaOTqkSl9Qr%2Fw33yxfcLHU%2BRrrLT5tpdy4pO0FYqxKXHU7bp8Cj%2FfrtX2SnZJCLTOiY6JVTCSqswHUyEeSFIb9nPZu1qxMLiWarMBGOf1bn15A%2BbCJjRSnjeFRwvELPeQBn9y1Hy%2BoCMwY81rKbwaC%2Bhm9fHGOeWRNqtx7eeYfpJ8BxIdkQn%2B6WQolDoUBuYR99GshLyd%2FZEumqCAc1wg%2BVEpDQPg%2FdBowF826%2FLObK4O%2BuMWT1nRgaR3fAr%2BN2W9ZmcVVf22jnxfwK2Z5l46PQ0x%2BsRz25xdK89YzC%2BlK3YgKWN%2F9h3l9333RIA9kviZqITPg3MLWUw5s2n2QY6lwEjUlxTF3jicMjgSyGGLqIOfbnuRvqr9nVqIIJDycl%2BeTxN6373Dk3FJQENeGS35v4%2F3Q0yO4uSesuYcet9VrXJ%2BptSeocJ4nqrE5KGXayAFExx%2BtO0p5VBZ%2BapLDdgdfdQskQUisWDLCRfk8Tly4Cn0gua3E3YYv4xYEXLyPhB1hnbV4npSi%2FKOVzG6TXFmeQZoHghR5T%2F&X-Amz-Signature=ebf61964a77a8c93fe0e890b9609e612e187d9989cda4ef72ef9e97b6dd5b6fe&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=feb75e0b75370dc0&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SAIASINM%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T045026Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJHMEUCIQCUTLobjCTRngMCmh2RoqrzEbSX5cOQn76OCk%2FN%2BLiPogIgfaQPyThlJWRb5CtlCzZCdc167kGuZ9Kbq450v8CSygYqjgQIJBAAGgw2Mzc0MjMxODM4MDUiDLF%2BomGGRACccbO0wSrrAwIdOQmhHwlBEloDFWUzI8PBl1ZxZWRx24obBbqWYw3OVoRE2%2FIyhF02qkk7%2F%2B5JPLVBiIBJPhAlXUTdAMTogSBSNmhtxz3oATgMmH8Fj1vgVXw5RaW7rZjd2xGi5e7jO5fPdekwy%2Fz7RHZPGeLQ9O33LJ5%2FgCDNBcej%2FNub1npCaz25O6bPxvzPLVt9iqNuxObDiggTj2l6cdMhRDO2Lr3SbN2djoReqjcfrxHcv52o6e2VrsQklln%2Bn6ISK9Pt4%2BsYvgJD%2B0H4o4SnEkIcp5yfFABorHP%2Bfp%2BmSdOnQHmvBkyMM4yzZBYaks8%2F7N4s2gdPmHIstwiFnyBFYKhn90okjIxs2AzcdzTqtLjNWM2lIqNX09PcuAJy8K53FGegauSShkxyHElcU%2Fhv%2B3I%2Bz%2BSIw54GfQ2AxEWb3%2Bk1PMzcskodjzUMEpXbMNfgMG2yYKfmVraASwD3t0uXtYByMTiYOXXs0L1%2F%2B6NQ9mt7ZJMfM3LAxQ2cPKwOIYHbG3gVUA8Xqy8EpXVzPQAf0mggZHX%2B9JlQKPWI%2FXKJJXCU9oq22pZMY1k5qoRhXKC94vPorh%2BY%2Fstu32RBEntvUi81aNMCQgT2x1B1A325BXfmprVkmGmOyyigoW8V0pqzAH7RYyASamzbzMXadZDUMNvNp9kGOpYBQ8%2FNBEeTly%2Fgk5UkR6hnIJj1fXaaP%2Ff5cK0L7z1wo6VIL5DZsERJ7KK7QBew4rgF2jDcJxbFek3l1oyjerhQ57aR2wTdeBGGKP4vLFVNhaeYCuwV%2Bhf4C%2FqaaWmyzIkWXX%2BR2DuexdGS1tHyFwjEsgDNU%2BuopDvo1ZtqgJVrDgFcRV2r4dEn9yFbxoP1Cgl1fQBzHvZZ&X-Amz-Signature=2dc27f07be5da58b1cbfad82f715f507dbdf85bc614fa88bba2f7e9e1ea3820f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=94553664d749f70c&x-notion-source=api)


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
