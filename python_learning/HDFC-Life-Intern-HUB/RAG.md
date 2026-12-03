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
fetched_at: '2026-12-03T22:47:53.053Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SREFB2UJ%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T224747Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIFoaV9qzQR8ByKrv3PmCTC%2FSiKXiwcLpS8Hkkqe8VB%2FGAiBxKTUK3eiylCIB3y58IipMNTqjrwx41eJJabYDXjRqfCr%2FAwhvEAAaDDYzNzQyMzE4MzgwNSIMLk6RUi6hrSKs0s5BKtwDiu8CtcWc6Th41IIKsUL4I2sk7bcMUp3ABJ0wg87U1zCUI9%2F143CYLt8uSUn4KnBnDH0HrZ531DHFb9dBJk2r4WNTJ0fXfmBSUSPwwFMZi1mDujxMXbhDwU3%2FAbGMYVx9Il4YcCR1Db%2FETZsJTQ0bDTernJ20A8Liwk%2BeBnb7T06IDkXaI6kITmyux%2BJnhliyFKxgH9gJ3srEHaURpAL4%2F1esQkD4%2FpfRe8hcB%2BI0QGHzoP0oAFR%2BGLzmheFPHIdc2MpLRtaaBbc0rw%2FOPBeyK7DHVwE57wxp%2B877jig%2Bcm%2B2OL4vmpmOSAaqu6s94azn1xFWdwpDS2IlfnHWwNO6gnpyM5ChZgyfSacZMkudjvEoKVOTrzh7oCC0IiyTr5euPffon0V7Z0sPzVMYWcnKk2IUjm1qUiGk9SDVcDurLe1X7b8tn%2FGcDFzNIZ8stRiT8Ihtuiy37zDUnowR2BvQTHcaRggVLo4t3bKeO2moORbdavQkFX6RHxxSCARIWtYkJH522AnFJ%2BfI1mSFu%2BM6lGJEYYHAzQV3IIxNJSrHdUw6iEa3%2FW7iyB0tjTXgsWr453f7H5SzA%2FykMKXRCUh9vbeCEvA51dSy3Hj89v0xCKF8p3dsWxYhr0HeXMAwqM7H2AY6pgGuWW8O5msGx6W9%2Bv3p2JosnRQxGu9VsP%2BlgIqXcyE1cAt5meazogmmQw%2FRkf4MMaz2Y8PjfyzBQrGw0X8mzaOdpaOE1ioKdiB%2B%2FNU%2Fn4PIP%2Blk83NgB1SnbAXiFAVkD36bWR6JLNKL5CbCX5kNupeXgmFUck1dw1vJbfJJbL1cVxdOJuwax3TxBEAjSqXVMx5zzFe%2BRM4s6fA4Sy9Nzf7svEkb8kXr&X-Amz-Signature=72e0a3f63ae9a490539dc19dd34a0e8936b5a2e8be23ce0858ccdeadc0cf5a25&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666I2IPMDM%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T224746Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCCjl3Qn6nRsYrVAHGPNGXcdKWbZJpKwtV3Tm8R9y6jCgIgAUPPlv%2BTN1H5619wBBDGmNxFHeNxvtX5ekxK8DnvYCYq%2FwMIbxAAGgw2Mzc0MjMxODM4MDUiDJF6%2FqLixbGw0SFMQircA4LTNEoHHEWdI7LaM4EdMjSKN%2FLS1y4aaoCOZ6%2Bguu%2FMJT1z%2Bw1fC3memuNQCxWKmUHUkkZ%2BeW5pmB6cfp4qQRLGZi5XeUhSTJnNf%2FRGVUH8oaUkTAuHN8ci2%2F310%2BO7DTLmNAHoVZVwE9SwwBw1tXeenlVAcPA1gHEhu6rQxEne0EHZzOjzn4jafhGgUqnxwrhiC68nyXVbAxOZtfgoIqVkUivTGXN6eTOufTo1BUghuoraEmRdRQsIqFpgYd5Tva4C1gWhK%2B%2FhSXIEg3wKuGhUJjaP860IGJWVO6Fquav9Ir0PI6TuB8NuAMWXGdcddYuw896oyubLU1cz6jzSCxryXEjC0KfWuC2blN7IS4PmLjfNSONKEHqqv6GdWd5SDYNYbmdNVbe%2FrRkmm4DMon7z5kHi0bo2ayg0MQ8jCqcTwnxEasEn7DuJS7PFgO6DJ7rVTLYYXaVMxk%2FhgX%2BbZ2cl3gAJ3VkChfeGOIK5EBr6ACpPR%2F0pi6S%2FAqbWnPoMMFd1Rr6IT0vME7nGbW4vRw7bdjpK4i%2B6QRgs9b%2B89ZqzCV540qnqLjRw6alCu%2FwZ1pwRtnPbDK2TwHtQURQ%2FH1vP0%2BEPsZrEi9DgTCqD9M%2Ffc5Yc4DOzlKcL2aBTMLbOx9gGOqUBEeSLBwuPH3NwTP425Db4W24kPgk9vHMw79kYzgF3pVa578rDcSO6u6D0YrHY%2Fh3iSwj6PnMBd%2BALD3U6aTGmqWnb9N%2BhV6kqUpxgigQ2ofi5YkfCToYBwksdCEMfgltkRLThMVC3b6wCfHQPI9otuJUKEDbXiBeGaqx5rvxfM259%2BFU8XF7%2B7sio%2BxdC9NLG1Ym6FqHq5%2BrHLFVO1eNCCPCCmhpy&X-Amz-Signature=b32a68f4307683c1c9a1864716cf7be63dda2f622bed23c69afd45dc6eabd837&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XFXZ4UFK%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T224748Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCrq6EM3MP75XAlT7Q%2B0KDqyUXyT59P0VWI0BYz%2B8ojtwIhAOaFi4Ym9J5KSReNKQxqpjwxrjnAByYxwuzkBXM9FWbQKv8DCG8QABoMNjM3NDIzMTgzODA1Igw4F6Gb%2FSrcfWdNWuEq3APcMQ3BjV68sgrxPzUoWK%2F%2BM6gG7v5noAot%2Fwl8IEIK0MIXWOQ7DXYthypBVqf3pY8sLc5wXq1BaqmpH%2FQV1ymEc2z3VKJZQETn2ZaC2lCDAraBJ5Bc4OIWnVP8qZcvFNGQ0T%2FS4uf9tiguAe0IHmbsI7tqcIWDH45Yfz%2FufMYHzSTBthEzCWBG0Bb4Fa5iAP7NBrGeu%2B2mWfjV8Z5sprHSgcFuWkU3EfnKQAFVyft%2Fso34MIeMvE6NYk983II8QTWnAzGZFqOY1n2NrOYdfCGQGD1gnMN5GApDBjwusDrwj1yufPyzdUAsvgfCK6jUB7XWPj83aGIsGPM7WEzt2ZsQp82itQ9aBo1qDRWbivY2ZvP5wRgZdYILDYv%2Fo7G7vtuyCkoaaRYWxbQpmwLEqQ%2BfpRquyJCbxbhzLuHj0dBd1Y5ujATw6C53IAfWthTkm1PQz1CIe1MrYFEJLqtgaVciQTxpSvn0SG4KdY5dF%2F8EOgIDiSA%2BkmueY%2F7pVXpVfH0fDFwkJ2fkxjaMRqk1SN59xsnh%2B6gOKhkKTDKMU9NOyiZffSbeQGxUZLNC%2Fn%2Fn48i0uWlnmyiz%2BpqMm6DhAewNRs6pNYjdJECNnw9UyabPaAQ6KlSaWgX%2BC8z4JTCYzsfYBjqkAYXjh5nw%2FtpcF3RQbLJM53nEqoLZhk4zTIYFk6BRImGBEjgCtO1CE7xYjIV8E2SNGIaShLPg13FEtpO6vNJvomfc61ErsW8tqpI279GHsUtjPMIvDna8pTILKhdsUnrBv2B2ZgYs8Azkd9Eof%2FojXzSLcHaIq8l7wOsiJ0HAo9KjV85kD5pxpGqU%2FJgnzxC2Wk597EPmvCIQIvy8CWCuUQn1R0pj&X-Amz-Signature=c766497a7e7c8df803ff74706297d917db68c5d57d54f1caca805632dcbd3727&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
