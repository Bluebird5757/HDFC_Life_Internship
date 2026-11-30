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
fetched_at: '2026-11-30T05:03:57.998Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QMA5E7KV%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T050353Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEE0aCXVzLXdlc3QtMiJHMEUCIQD0Le%2FnQJrw4aMlmRwMKAkPiOL0yoVdIwKde2lXOT38nwIgcX%2Fwk4mVjVxHsbKiQbMyKZ%2Fv4PT9jNR9dUw4IfY%2FyP0q%2FwMIFhAAGgw2Mzc0MjMxODM4MDUiDEdyfjvXwPlo0tlDwCrcA7INWWnzdvEzxFWr8KbbDJ2Z3FV1de3sRsH1cjGXjqomfjAoFhGrex%2B2iAuoQcwn0wpK%2BkOcJg5OpiWhfc8CdVcYyew2M2r8fj2UUTnh5O%2Frwh3t%2FoJYYUla8l2%2Be8ln2GaUiFVoD7fSG%2FLqVDwwQLBSbJAUU%2BwGQT%2BS2KQiMAIU4hZls2CjxPulFTlzqnhqNqRd32ms4NOkaa1rVr6riL3Rue3O08wzYexXvyUss21sIwcaysg%2FWSIgTTXTXXOpz8lH%2FIneHM2t0NSbvSJGCaMqDY26G9ttTZwMyFkb14zGA1K3cufxWkEp7tbh7UGt7XxfwdUIoFjiESbWTmDgivnb3DXMK684bdNGE61QISlF29H5d0KSR%2B2fifQXO7fU%2BX6MrZ28WJRUtCqCXW3jlec%2BEpP%2BD9Y36Bvup8%2FMaD86a38S4lWgUUUHE0%2FuCycw4tw%2FxEb3oRk5GI7dzGjhBl1dJkxsc%2B60hlKQaeIniA0LAr7vbPw8ReMW4bmUVRf3nIqOwKrxD58j98gPxAqwKj64u2456AxDy3fH02UbdoDVb0ZvNAZNyg6nVgoXnUWzk%2FQH50cHpInNQutaBp0MR1aiOs9C7u5qJ3ZNzocsDvEEnGu8qA9HEvI8C5e4MKj%2Fs9gGOqUB0DNxYy6NyjaEWweqVfeXpxDrbLoG68vtGz%2BCuAtLCS%2BjRf5El%2FEZtTLFYrFEJ%2Bxkll30NaRnQH3yIDQFnsH0bO%2FwEIVbqiRqele4F4V3%2FG1aFm4jDe9KjJK3bmv0NeddjwanOOEa6D2UgV6mrHbfXiH1y6vZjnqUvBXDyac%2BjkyTGr89pixxZDLZHXI80x9j8jG4Cw5aCL09yGPdSJrIyFEagWY0&X-Amz-Signature=71b1cfe3a5e75d01795dcbf62a8c46dda9ed3c7ca86c8a28a2f60eee469c4745&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WSDGBDX6%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T050352Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEE0aCXVzLXdlc3QtMiJIMEYCIQD87oofFLRKt%2BLuIuv40YqgpPX9Jq9sN5no%2FqdX7n6mxAIhAIYSPN3qYqk%2Bnttxu3vGa8In%2FvLyzte4PXD0VVUEg6pFKv8DCBUQABoMNjM3NDIzMTgzODA1IgxBdmOALozOyQWIGq0q3AMy5ZkWH%2Bp79sotvwsxgCMBc8uKyM1AxMqCkWAJLilC19sSwSFJFCbENuMyZ7epsuQMvGC%2FY4ByxFdS4E5zJA9ec04TX1w2vG29LknDYESgbewTkjqAlmoOEDczY4oLdFnIhQCGfBlPsxxi3cC4qW2hI4C%2F8i9xVT0QZR2MSWjrgDpoFtT%2Fe58azHmKeOuNRvE0AjoZMiNLvguFPQVmVFGI9S7JEnoO2wtwJKw4TZPTtTP9XU4FLoluaeQXXcKzUFcAPoUQKLYpejgPAMaBx6OG0%2FxRlFxKvjOnrdZdHf4aj%2B7M4otQsGoii0EdXBctqACX5DW0uZy9v%2Fs9K41fYvOQFJRfP5Fw4O%2FM8x3rnF5Iy1KtbR8Mcdrh456lrx5MB%2F41qhk4lhzrHf17%2F6gAsRn4CcGy10dv4OYJFNBnVzAQQrLS9yWGPtDkRDsJLzJ2wt4szCkQOWldUpquxTNdCxGyCfObPx3kcX7FpsTK%2FHozhzTTf7wKs8ko%2BZRwkCbNW8SL0QTGO9VwJMlSr2ziVtEgZAbkZQqE0XsOrzt8N2ki5tRIJ5sXw5Piau0L3MEocNNTY7v48S6j3ouNRYwj0X%2FsbKZxsczg0PJj6YmRpdvb68b9VTGOH0LX%2Fg3jZzDL97PYBjqkAVPokOl5L6GNDVHnLrd66hsP2TF26T%2BaRMnpLIBaU%2BHKTNK0M1%2FMmk%2FBsWasFgBv1hFmdHkdOTwUT4YDsbvbSrgI0X0WSFX1UxnbTUPMA3oExIa0YxOsJhAPJQIMnuLiAFWavBpTqzkN%2FRSSdhbuaLnllyHjUFDHpXKCVFI08x8Mg6IMd7LRNEd5ySoHq%2BojzD%2FsLNzAb6fS3jIYwYQBtYYs%2Brt%2B&X-Amz-Signature=51219ac1a48318fcd2c262c7434b4646b518b354f0947beeca2885b4889aa42b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46675MCJVPC%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T050354Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJIMEYCIQDBA69xgwxCd%2FdJ3yN1jEVDmxysP2SYURMH7vRE5x6lpgIhAJ9luw4iMJ0haBt67KbQa%2BfzDm8J9vk9kOW5FReC1fiUKv8DCBQQABoMNjM3NDIzMTgzODA1IgyEaWiZ%2B%2Bl9aMw2UTYq3ANsxLYrk4C%2Bq8UpLwjFNp13SfnGhmyIh8dhv65ZpnllBzXwyujAUcoxiQkCLtS9wcOKJGj8LEC8LLVYPLKUaKf%2BX3q7idqoJ92%2BMj6SQ8pa8uzNK4cE6D4047kJ2%2BYXXMkteItjDfJYtOAJzB4SzcB70lC2gaI1U8r%2FG4iDD89da3gv9RBN4zkGSeCuAvn2yg7%2ByqYDzg9cGngBwOxr2aPLd6hs7LCMMCJLqKzjGZ6lSFnZjgBjdzoL3KbhE%2Btq2NKJqG5ha1XQYYrcnT4nclTxR8B6tdrlHAxkqQfEBKGq9EvTSI0Wa2iy0AxK4I1v0BJsH0t89iYq1nrh7yXSNi%2Fqspk7yf76Y3e8%2FTYPYJ5C1aCjh8NU%2BKrEolqn4hFWevu7g5hPu%2FPsu23ntmYIAJQpHy1nLETd4vgSuYC2oct4aLScSqobtMvtqjSkE8SdU8BVujvH0dUU5PR7nIANCLeHO7ARVpLQKetN8IGKmQiD2LKvylt3PRFg4sSth0jmlEDyLY3aqNN8xXLo9xZWRWr0KGOUYikfJXDuuzq5I9C5aIwjPscK4ww%2FCRLMYu98CcPZuPXykY7D1wRC%2FqwMA8BzfbtZWSxAszlJMSIv7Jpa1QqlaAzmrmP5CRK5sjDs5rPYBjqkAbnLDKrP9ln9q5hHqPD5BnB2MJHPM5NwwwVlbzCsSFcsRtvrmwW0jQhj16vWeLMjA85PtJQYzG9e39m1tqqpoPMUQpkwU2kvL1fUe2unExQlHdNixzpCuLQKM8sMq6DC0%2BXRre9Rd1J52MqLPCI1vLsFelCB%2Br8qxMpm0L%2FzZJxb%2BPXshaJiAgzjVkdd2d2soDoqsewumeKjAzKszEdmttVQhYxN&X-Amz-Signature=8ba2f32ef0bb4d1e9b3dcfabf5b00b08c9cbceab1ed4f171c85e47d024f71e07&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
