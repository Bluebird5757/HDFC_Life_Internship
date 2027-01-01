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
fetched_at: '2027-01-01T04:37:30.585Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WS7FDBWJ%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043725Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIC9nqKLVlLpuA7Z0qgYYeUhtt76uS55udgYGpZe434GyAiEA%2Fm5IGXJz3vt%2BtsQZKptpDQL9XhOmo6YR1Zfk%2FEd50lYqjgQIFBAAGgw2Mzc0MjMxODM4MDUiDG0zR5ZOZZLiZ%2B8wZSrrA5AFCEt27FjJUEnBW9VJqfbdhsNZOE7ZvrVSSs%2BVogspHEXrXk1wyxcoG57Furr6LUhhBWp6%2FS7yp6C2Rzoy1%2FuAvoytojxRrC6x9pK267sQtrjOfTooThN3jPni%2FfDbdwJttNkTu%2Bx49TE6Gbf5TtbYNWCCQFtVhQza%2BNqCugYQ1kzdoRZezRjT5BGLLevNJcBmBqfhgtLvgkFr2uWoPCZLM1xqPCt16xKLzTG3ldjq9a5RppQowr%2BfD2mDkOtZCiL4PEypywfhc18Q05h00ZfqOTvPUbYCfAtT2tSr9FxrhX1NxegwcOqTqmt9OGvTBOdkQ0lQOMhiU79XuWmMviG46ZRjE%2BQuwAVMvJF3l2RJMYAe%2FB2dxSSExZrVfhHOYCfvFxzImSctf8FRhiSmPZi%2B%2FsmcEG4pagMoibEdyZ76zD21UhKpd1LVsyfCJpGpOOhltj9L8YRjqc5KtF9Xbpcjw9EQY5yp0XKsH79oHsg2hp6eFBK1h%2BUY%2BMq1I4wzF7KxGE1uPXv0h9IxG3DeWPzDnYkNJnEoV%2FilncK2yLGB7d7QCIpOcUau0amojjA1KBONQxa1jY9KINQefFciF5qlt%2BK1vKdDAEjEWPso8a3TzwaUNJzCLwLGqKiPlz3bleb5Y7BMReUjo6U%2BMIzF3NkGOpYBOLxFgdbvWOnOPLLd7ORnaQpqyWr166ik9ruV0hhhuPCI0XNVmsaeUY2vd6i0t5MJSlkYwkc7B7pbh9inrryh4i7KSNvQY1cSzPxtJG3648tOHf%2FFp8JQPU%2Fly63qGkCWSaWMpTTb3REqxHa48SQwVBXagxRTwU1KVzBIwS7%2FJp%2BWcbXSOW8PFpoBjYvIb81ERAtiwFF3&X-Amz-Signature=6a6c0a0370a283e8b59b0fbfaa1b7aba63fa8ae1dcce1736ebd182878453e3ee&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2e4911a9176463c3&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZLM2NB2J%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043725Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIQCv%2FOQ4bkQvbkpvDvIDjMx4W%2FAeRIxcJHuMiWuGWC7hzwIgCnzwgoNfUAZfGS5NfaYfdQbTdF0NosYwdjnyt%2F5UI7EqjgQIFRAAGgw2Mzc0MjMxODM4MDUiDAvb2Vu3EYYikE32hCrrAx2BosYV9%2FlcoTu4Y4Qd5ST8iWLxcBvV%2FjImZgs%2F1aNFPZUCEBhqLqv9m2TqOnEIqfEb8PLiX%2B3hZ3HtgMW%2BgKt3hewgszn2IHJKYkBre47Y%2BzLE9sDG8W5CQ%2FN%2BXZp4p4dXMaRMcJfCvl%2Fb%2BMeTEM0TasGCZmsxR5G0gtMRQXjLI2iVrxgkn04H%2Bkxo5lube6yZMQN9IH5bmpHPLTPBKCOd2yEG9C2Ru04yqtXVLy%2Bc0ObS6bl6YImi3S8QW130tkFXzmcmA8wf1rVMY8YVya5pw8CyOpo7Tj3qm4fhJVhuFb%2BBGfclhMYpdbF3KhieQHXUYLAyXsC0%2BKhL9Ws4zfJvP4GkshcNMVdLeRGqMMv%2BG3jEcUS0pfN3dSJjxizr0xmaFqdT2%2FR55VIS3J92ktTWbk%2BXTGdmwyosp0vRHziMGPF2h1fbeC1vwoJhceF7efy6QOqztPGtWPVTjBALrqbbCgFPqIHNzoGkozH%2BYZlY%2BGcrJ3H1Rvuxp5UqbfAJbN8kxMPzPuJbWDXBSYhP12jlcrDmBBdoJkS0vZ6XNqo8i7EBUEDiLYfnvF3ykUqAl4E8DcrZWQKOWa%2FYajXargoYpNyWT3yvOuqDl7CvaF%2FVGm9Ad%2B1MlArJ5dLvlfVGlNTrqsPkAhLwgWtkMObL3NkGOpYBUI%2BjQZ7sFUDbxOECq41UTHsqrtCHycALVdwj4OX5oxZg7UOLnoEN71yWDDODr0XOod7knctY%2FNipDgpKyvGtTdTUb95y79vbPTvv0pKx%2BIfP7fwka48aDZEOxCYLXbXXJY%2Fqf8Qk%2B7pXMILssDWgmSbgh8hVXCUJldWrqNOCfCSRKMWY%2FZIR%2BotNWLSm8BcEDDUPoleK&X-Amz-Signature=443898d7ebcdbc848274a6c38f7d714264ff9907850f37a3d05493fc8c1630d7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a533f2b8dcc341a4&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663N3WREG6%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043726Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJGMEQCIBqxND9q%2F7Km0Q4F3C8vnGK4IwAaSWFVEaEskjyK08DNAiAOLzGvWx6PnyNnQKH9UX1y0L0ih%2BmL2RR18PHdd8k4%2FCqOBAgVEAAaDDYzNzQyMzE4MzgwNSIM9l8%2B0pQ1nsKETn%2FZKusDxFnSJ3IK9rv1JCvLdm7eYABY9DJQf1yqCshRQdcR%2FbbUTy1LjtbPYL6qGw4VVIW1zY8FcbV%2B2%2BIblpB1opmkODMkZBvmXuVq8jHwD7gxIUqKtVYGc0d3rPyK551spaHxOb%2BA21zXHkHup3r4oF6YmjLz6ZPNC%2Fm%2FT1Av13qsHFhl1HPI%2Bjhv8OrL6HK%2BMV4GE%2FmIRaOdikehL8oIvZaFxE3%2FLM5rmMfZMGo0QY9XqjK%2Fi%2Bz5Cpmtq5oubIXtuGQg%2FB4vq7QtKe5yeoJ3E9Aa5gt9stNr1oRAzu7VZeH9s8mUZwCklsmDuQ7TygJ%2FX0lGQgro%2Ft18DyDPNkNDybRRruxzO2FwPQgZLoflMy8VAxWbFOK1J97lriX5ajMbuZwZXT8WCRTBBR%2BXNNtd%2BzHgmkOjgjatYr6Q1u9L9vTCyrOJeLPbOUbd7%2FhOCx1pC44%2F7nVogkOpoW5naRtbKDlVDJufqxp3E9VmJwIzXnH2Ro6lU0omYb3yR1oVNN%2FIDFXLV91oGr2UbHl8NGRG89Qk12A4Fo4870IVTf9AnQodnOxgVGbOVZTohAAfdvx9EKPYD%2B5RM2NSrygGn%2BbWbk%2BbCYMfkBqnx4ISZJa%2FJBZfv1jq5UN6KlFZ16lZ5n5nt0yMXUwbY9wC2FDZllAwy8nc2QY6lwGLJHaAmr9eOskUmLLhzkwMRDgA9um1FVy%2FFv1sztEPIavBmTJ%2B7s7z3FNdPG3INhluwR2oQ296vtGHSQoVMx18qVwMNjCM5VOPEYZkYwIZgU672t9TT4n%2FbaLyhuEnZ72LWXMdyZKLBtuL7GnhTJm9jvjpWqwpdHKlq0L2JZQEFjAjjEsbrvhbNgloKGiYzpLvMIHqsXlx&X-Amz-Signature=2e9c0a4f5e907cf10023ed37fca13de89a84e412919fe9420439b7216cd11256&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1bb981c7d18262ff&x-notion-source=api)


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
