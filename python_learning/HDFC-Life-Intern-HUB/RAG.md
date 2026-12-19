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
fetched_at: '2026-12-19T03:03:26.509Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663ZP2G7ZN%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T030321Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBIaCXVzLXdlc3QtMiJIMEYCIQDlN9vIEEUf3D4PzYB3a9Aqybm%2BqDMv36OP%2Fg9sTu3xJgIhAK50J9kuIgIkntI5ghqW1Rgl7yCO%2FVMALj%2FXdNvnz9b2KpcECNr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igx8NkZLHup6q%2FTbJTIq6wP2nRadnNab7iDQBfn5mvlrBt%2Bz4sUKASGmrCYif53LmiJM76aAjSiCiCIHmWTIbnnk6yaUWhFgy3a%2F5SUANCkmoM1Mck0FHJmS4CzZVuvRFI4eFyZKjLZHB6zRTktLMtde3jYPiApfDgVnBagctd8tjyznbtC0nU0CWVCHivZEcbAUgFcZU5uGSsxP0xifk6yULkK4t9fpPHwrENFyPTSrfOISLd8vmAJeHOwH%2BEm7QYLKWoMjOyjuhfy1ro2FPeyjwWJZMwvP6vCBRFaq1Lb1niO47ViCJzmpPmiumnQ%2BkDJUNHMa0XNcENQbiE9GItEBbDWeoWpAkuWZOMpWKRS7D75SmobaeMnkjbGYqhw0L9Tof%2FfvwPrx9ZV3HQ8TPMBMaF0AJKUOcg381oPk6d4vVspL5hB1Dh2%2BTwo9DfPUM4eT54sqWT%2BBgGJ6iO3WLHK3pChYAy08wMXbMsrAfP%2FxIZsEcJhQgvd%2BAFL9sQB%2Bs%2FbjL6h%2Fai%2BW1dGdPts5DJTA9MGlZ36PexAm8z7wH97KweN%2F3vmAKJkld%2FyA%2BfMJAYlzvcOhWomgr2p93jo%2FAD056wTkRsxLe0It3b6kCVANCD4%2FbsEtFX78HL65zbjUv8q34qGgA5XUz8eAPtOHrpzQbd9ZKAjoPcTgjzD1v5fZBjqVAZgSEa4UZFKrgdGA6CN0GGKzpzjf4ZOOUjWIOWy8Z1M4HMrsv7IBfD4CFI6wVj7rlM0iK7OIAqMYv3mbAozqWLMA9rY3nCq5LCJ2A5GbF3Q79or7GI1qiYs%2Beu8GEhTQoS9%2Bj9piHP%2F4H0J43djXGBXBbbbZVsXw1HtZL0UShmI7kdqzXwV26upkyhOavzP8tx00N86j&X-Amz-Signature=97904616c456d1a718948a87339b95c923fb1a1dc3152904c3363a10b7788933&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7acf2f48cacbba2d&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666DA7S77R%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T030321Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBIaCXVzLXdlc3QtMiJHMEUCIQC3%2FUdd4cjEv5wYSNE87ZN8WCy5cBtRTJ1vWxAxQr84OgIgEUxQy1duws0k2IsEL1XqGS330QifNfPlF4WITe1RuRoqlwQI2%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKfYXFrwjH3vZxrjGirrA%2FaZ5rRX%2Ffya2xiDduT1kSwAtwNK%2B9bNyFgt51mCETbUH%2Ft0n3nRWB6R5MjSxGIfq98lSFyJcnNdjYa83g2nwXZhrtOOGY4JNp%2BlfWLU17ZkZlT9b15zZFfmmIoZTHs%2BqUuo9FAyiXz0gJcUJfAhfMMVNleqFROr1jENyyFQd0k4oKRpxiS451UECj7INPXQJBueAoM6KCV4mcSWiSZQS5p%2BHvgb%2FEoUeHAoKwz%2Bikp7g5iLEHEuPUhUCT0FUoRUDoXdBorlDWOAlv6adMBWHI4P4zffbA4GAJ3bJmZwYPeL9zq0lOdmuyEo4HQwxoCpn%2BSEdTkD1c7J9Og2vmJoSFlrDT8Sp6%2BOpmM8xEXAP2E0lwxG88iXB5cwv4acwDG7lmKo7mHzZeihZeXWfTBcgnoX94vGil1RpR6VA91BC4TLPAfBrzAWsXH4DfHSgYhjLxln5Lr%2BKkMszRJsULjYsSE643K3ffVg5uKicHCyWQdPNeXiASxj%2BSl8DcRg6DucAuQFRnr8iJ3XqWBg9t3K3rihHSYHQGtePSCpQWXsw5GABREKm%2FaRjouy6wfQ3TZ5B3mhelgCNetFUql%2FLeTmDA7Eniu8HuSr9LQwsdJOOYc5Pb8LaAIPUWMniCznjGGx94EmzzhL5iFzWjn6MPW%2Fl9kGOpYBBPo0V6uXmc2qmnUNMVx9NcfyaIZAMEvpzBx03%2FmsuPMIrEzySdKxvZCL5ssWQ7kL1goPTlRrR5nb5%2FRSVM%2FmxRASPb%2FsHEJkEKFx40MniFhpTnefluWxLauJ3Os9%2BEeId54HLNCehsl4CHyGYBZmIWb70gU3FzqwZLBJIKgB8JZprFH9oc6XZaHnH8dxwxqUWXXCzsch&X-Amz-Signature=776def31fd44d54fc86a3e786daca5d8ec77086126e7c6220a9a4aa8de7d4b8a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=cacf49e7802bb49d&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QPWVRED4%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T030322Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBIaCXVzLXdlc3QtMiJGMEQCIGhAKPl%2BUQJS8nDuzymdXqnyHoCFFxkYI1XhBCrZVbH7AiBv1tCo6K%2B%2FUAwUCxhQL03xl%2Fkc88T%2FRoysSgPCjOcfPiqXBAja%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMwr5DiTlhiISpiKTZKusDAflo5a7i1dRzB%2FfE0NgF1Dd9LehvU1xiLL7vJCvSnbEsV89FJLEj2lZkU82AI1nDRIfEPtjYeB91qpLhZo5qtI5gb4DRLvyBzPWOcYtP%2BGhjzDDkMZTqL9Ce8qQpzLOUtD1AiHgGeFD1PTMXGrFLVp0vzFk55r0Nn977XOiMVB8UotjygWxSo9QBUAmnXBVd33mDjziyrrwAFI6kPmSt6SnhF%2F9aG8TP1gv1jXzyhps51tACrKG3TRggLo6pPgaiQEdlxZAW%2BLIdk1ih3gQuwkM%2FE4wPKjKfUv31zzetixujsnC9y4opmB3cGKOeH6NWDFWp3TsSrx%2BKTkabGmanG8poK9kWYpShkUbnbDUTljcqSbCOosrqpu7iJJkNsPyhopYG%2B3BQqUnPGCJHmolHUNxx4IlKblCiZbjeenJLsglkMvE16jB307a0VwwXR79OOL2v%2FGabzQ8wMO7djutrPdbnezo1JJBZrHRHWoP5pFC7r4XM2tWsgBOjCEg4xj1LopWv8SC1%2BouRycegyZsnIe0Vx4OLvhsrIOfmyJiO4IjM7ACkRDRWlYz46o%2FSW7tqwP%2BtCtmRrDeZzFZCrutEZo1Xx3u9Qf0IHYBlCRzdSSfmJ6uA8kLcKqwixyKpf%2BsFEeFoLnOrIHmHJLMwy72X2QY6lwHAkOrlGS2QT7vWnqvJvISlkrTGOcGgMF0mp677Or7vbziVRl87lVTiN9X4BNBahQkF61HxsCP4Cv13t%2FO0D2v%2FX9c%2BCq8BrfiIFxKbaoA1hHo3%2FhcmWNV50Txrer7IQBadr1upXAmyqxCi0W%2B%2BiIOEqXAuvcH%2Bi3IvBBxycV%2BIuaggORgc12MzJ6ZQE0QpuWXhHqtpYI9f&X-Amz-Signature=2d1449b80fda506f2168434ed32b2ce944958cb4e9c7248c1a3095ad267fdfe6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c6873305a73bc414&x-notion-source=api)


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
