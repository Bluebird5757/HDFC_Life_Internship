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
fetched_at: '2026-12-15T17:36:10.597Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663Y4KOKWN%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173605Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCc1AOazJxynMWXDMrI5JFE%2BFDcCeLwu0Rb1CBUf%2BMnyAIhAMc264nV7nT7ldXaMr4gRj72fRpxxuuN2MfMWOxzLai1KogECIr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwR4o%2FWgtztwuKB9EYq3APav5gUg6NNNeH8lRq4UK%2Few37Rm%2FVLbaIy2n7ApJd9ylr7FtpTFcleWlXmRWb%2BVBC7oTZz0GuYcAM%2By%2Bzys%2F8BQ50ZNm5SYwBukD4ts3XutkrOF93s4seCPaYVtfxWb0SFoxrVZpN0JCQprNwRwTdpuoLHLNy0u5uXihv3Co4NFOLtelW1UzqBN27Wo37qJhVaFIAD8rxdoL7Puvz3DWUrbOgBnMsId0u5EjSai2lMHITVsLS9Y41w7rSAaThjWrMHYt6MeBUmmGpgTQ6AKTcRZGi5OnI8kpoexJZzagngU%2FnS0EdHd7McjA5sUa8dPQaOrmicnxbTLZxSAOjRkwcYY5i3FbpFi%2F9OASyoUraYvUNktIvtoih0kPQZFozGJEjy3PUwhmRKwy8d7mSVPGoyAaRHYc%2FkAP5ZY1LFUnqeo63kTMt7rrBbn3q1X73%2FLEmStcgbw%2BfEm7LteoglHoYn49P1XFDwJd6jz8pF6GUUv7LX9cXaGDhLRvgdW8yaa7w16fef%2FuViWQGFiY3GjRDKIj6IruQYziNRO0tUr1konAeNmimlw6SGVz6adip9JS%2FT8jT3JnFC6WZWqw7fVndXQQb0gmo5SfpK59WH7SFiNCkgG9U922eF8jWIVTCg5IXZBjqkASKQK8xQwtz58UckQJmTkHw6whiJAbeIOWfuPr0lvHT%2FU2p2oZS%2FbSetlj9E3N09oki5ZGUER1%2Fl2uOF2ywnhRw3ee%2FowqvWXTgbyCTNjIlQ88Kl17zxPWEDDNfQFafjnRCfps2VNTUg%2FjVUlYD%2FnkzEDkft57HBL5MPA9J0U3kT5yYId6cbJMkdwIvCQwq1NOrT1cb5hHJ8dGg7FmgN24yYBEB3&X-Amz-Signature=de0531ace39d3928ca59f045f73e71e4bcecb0011cbe8841bdce3aca351a07f8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=42a8e3610c5282c1&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664RRAJ2DE%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173604Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIFp5MpyqgwQ05im67Aq%2FUliZ%2BwoHxB5%2F93FOg%2FWANIVIAiEAoDa%2F3IchTY0VnQj31d%2FQt4RIJmHfWSEWTeNWF1BtPkwqiAQIiv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDK%2BLS%2B7yVZnwCFNedSrcA%2FC7Z1vR7hl62QwT77sZYWhU87NiUOPF3QmA8qPmZt0QvaFmr2PsD%2BWxfIGqfwGLj2klsPGyKk232DGHUYCiNp9H85NoNgbs4QhP%2Ba67wUHNJ1pJNt86nOBOIpxDKsj1x5yKNGwk1%2BsoFbR0gTO0sw9Vi6wwU0Sif8V4dm%2BudiKObznoFUBNLgcmj5hKbuVl1pGnTF7QrFB2dwnCQIRI8yCAWVm%2B4i7c%2FSLqSiSnP%2FYW2LrzSG4sRV4KDMhic3vJ7Dn28d%2Ba3aV5NmrvxUhXAHMWld%2F1%2BoRdZ9kjWtC3okyGmm7pzlwxExPSV22B6cej2YPpHm3KOvAh8q6l5gYTXS0SYGoY3FKUGCx9riBK7ta7erB8YEnu7tAafQ7BBAjRjiYnMjks0uxdcVpv6UH2dpERsgS9sBQ2uMA4lVdS%2F7%2FmedNUQ0GZdQceA%2FG%2BDAdyzB2CG4A1mUhaL50Bt7BXMV54PvXxG%2F8BBG%2BH7nyNdWMqA%2F2dtJXnCkoX6gBXV8jJLg%2F6kduEMCGsXiR1Af7DeYEf%2F%2Fk%2FAMjlTozQ7lZQeYyFNbx4mRrbdAM%2F%2FAnNQPCRH7qkAz7GbGl4CXmmVT8BbttE045SABfMXXHebkP%2Fyf97mcqAwzKxoZTE0JrCMM7mhdkGOqUBAZJikNWmQwCzzl%2BAN4PbkFUAE8S49fkDvvapNVEGBJyI7B2JzyEjeIDnjiol7HIwAUmguJofRHxGtkU87GljVXIJoDMdcRJS7Xk2UO7WrnSberCCmoYWZyozH5Dy%2B4tuvRkONA0zhrxr912BPzYIcdqZEGyeJjdZ79OHoL70urhU%2Bnml84WI6H0Dt4gLMNrbBgAMIDhsinw9%2FoXKRN8P0s66cr28&X-Amz-Signature=2c9fe8259359823a921c54e872c30c65bd77a28f71257e6118ceca2611e84dfa&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=74dbc7264728cb3b&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TO2VVZYE%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173606Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBQo%2BC3OVhjoKW68m5i5j5FdUpejuFqdLx62Z%2FO0T5DGAiEA4LAwTwHZp7lEgt3DpWs0g4eeH07Jx7kQIlDzRsBJVXUqiAQIiv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDF9Lq%2BEmZvqp1E%2FMvSrcA4U%2FuUtPQtb01sghZ4pSExbGN%2FYRd6UC5XuNnikTuegKvTHzvHyq8rX4ylANIt90KCq6VGSZSz0M5mybPumHniS0YlZCtLBNc8ACOb3RnTmWBzlhwz2G4Q6sDWOjhhxvG4PGasAFIpzokn9sFhq%2BIg40rFTtCKQU%2FGllyOz37zMBHmswN8qyuLdw0Rf%2BAhTRossBcmNYmup0bimlIhdtkxg45%2Bsm7HCtgxzYcdnvtLGQngfgqJ1tVqj19II3gk8mQro5FH76u5g92b8WDpWrHk9rSmo1x3S2yXlSgUpJ1wQBU4mf31ZbmNtXT8HpgTBBEVWJrlxIKXonfpOX5TY4YKnZSSsIgsuuY4PeX%2BL%2BO9lMgQxyF35roivCo4vHTppKV7egsX3oSPh1HMJuAb3GvNfff1RHs%2FYw6%2BQbren%2FxFaXakPI9wB1pgShoNY%2B2fDzl9XYCKrPwGKu2OslBB8wYCq1rj%2F8ndXJWLpKe4G5W98UO%2FJf1WwgwWiEg1Y2AgV%2FHuy7VfVxxllMZC6CZgA1StsbYB0CvkTcKLA%2FGysllOaaZvH51ufqICaO6%2Bq04hTQi8GvZ0TKqp0zFuxLaaFWBOKBo%2FH6fq2yRlEyjtlXwHVu4IMPiKBmi2yts4gFMJ3lhdkGOqUBEcjqiQFlIiX6pWZmMzax2kW57sZckrXrP%2BypaPg0C%2BTUV25dYrn6roghVVDZfp36SgLeW83vaGitc%2BZ29Y%2B5idhGMa%2BY1%2BFB8WysJLHYijJXFoBL087bbGN3UE9XyaxnaSBXBaOiOkp7Pyyjt6QTkvqcddiK6spk1%2By5pTnsYeMbmG3lHfVJCn%2FSFkVAA%2F3BZQWWgSdZLEBAMfdgBfzB3gpC7%2FZ0&X-Amz-Signature=9f532750eb46a73a242f17fafc06d69ab2b52def18af033758238b9e6a63d1ab&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=15b158f7c00f471b&x-notion-source=api)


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
