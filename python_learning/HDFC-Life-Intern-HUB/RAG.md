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
fetched_at: '2026-12-23T03:59:29.969Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S4EQSXEC%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T035925Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIFGfmY0UzYLZvttK4Vqo%2BTo22mf2zBM6v2IjwOaKXkDNAiEA71XORIeFw%2BEnINQz6MlXgktA9%2BpWcZyDeg6Nqbd7Ik8qjgQIPBAAGgw2Mzc0MjMxODM4MDUiDJUTChJXfe%2F6%2BdsCIirrA4Q2pXwPYj%2Bf3UI6MNJpFxjx4zrrLcWfK5DIIKRzs4yoeBhA5ikp2%2BTmfdP852TfXkmLpsDDiUAdHo%2BocWRAag62y8L%2FbxvXMjb7aVvRTHwfPg7G2SYfdcss2twswIbpn40amdHvuxjU93cI%2FIrzWii%2B1sb69s6e%2Fj8jjKgr4UCOk5vyovnCiKjNyhWic32gb9CvUi6cxXdf2pM%2BYtK3qXjyXR5TgFCSNim8ou12HYD%2BMIY34bek%2B0ZqyIbiRjRafJLg7ZDU2Iwfvqyxq0SoD98xGHU9ou2PAO5ujIGefWkQR4OMkFYgwweks%2BsEqG6VLYfKBfnHPp0QqZ5eUQpnWFjERnzqd%2FQYtErBlP98QnsXYRVUzSKDZMguhHFMy2qaXFJ9qEZVmvz3moVm%2BEo563%2F5Lb3%2F0vwQ45JyZBizv%2FkNue9CpZ6N%2FCI9X0dhPDM9uttpggOouLOp5LAa4wWNOkf%2BQ1EGWjkzUzvZUw6ZzPbssQg4qfGdXiODqidDdPCoXeI2acnIZXB2yBrzEvvj0yYSQjdvsYtYLyoJmiAje4Ya0IYvn2bfnpGaDEqs3ZLfQ5uGv0qFwc6xsgi2aWhBS%2FbulbKxAyK6ViYPISzGrYG3jFEsdlKcpm2Lq%2F%2F9bD4op57bobWqb7OV%2FAqKMNyJrdkGOpYBrpT37XPBZlTE%2FycPmdOKj2ONSGfkyl2lCXHEifju67F7fC5Fnicf686fkxw3AYtogGJHmwyxzXi0759me8XTkc5fk6lmPyUF11uluwnFW3%2BDc%2FWhxC9YiGc%2FI5R0JBVeBx%2B08286FSDoMAhbJHBvMWjkxHSGrOzBk5jK0wA2FPg8DIhKCHMeMMzlQJkTKTL49AQ4sKYL&X-Amz-Signature=8436365c09dc0e3c3f58b8d2cb820a83795114a1c830ca3353812e303ba54740&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=28904f7dc3a81731&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SOA6GYRO%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T035924Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJIMEYCIQCWGToPCExFKClipNeRzLi0cY%2FSE4TEyOfcuCovvbNLPgIhANt79T87X67h9pG2olL8b5C27JLPHFJn9IHtHlzMvewDKo4ECDwQABoMNjM3NDIzMTgzODA1IgxN6eO%2FGq1jmH56Bm8q6wPgy5fcLVUYFdyNV8dKPlNrU5dpb7FGQIenpIFiBRKwrMalUsyqtgbEl6RlCsE3Me%2B%2BvnVMaGjDf5Z3BKEy50r6oAvl6pzBZEM4Ih2%2FfC5lZ8Bz1YFEi0d3zL4kqsaUEBuv%2FjehS%2FphzT4Rc0HWq3kQtDWng8yueredTM57x4jcbPdlB7PmN9PdNDzq9N49JPMWli3y14rIgq%2BrzmaiCk1Vk9HH9v1Lun7tHdrCbT%2BUDXrEuEKV8uCYosRhlf1wPHh%2F65BpRQ3lZ7cZrECgYtgKmiFpqByIDsV6I%2B7cJ%2BN7WPBWpZWYYR%2BykUsiu28j5tRbVCPPj4OwKq7IBjS9MfD2XsapZ8fpMIyr%2FRWPZHNhJY1RUhsN27ufeEeNWDyzxVtBMEeZcTMwrf2D8K1zVCqAdC2x8%2BNS1eiiIm194f%2BZV2WbH%2Bkmkj%2B24jQnRmqTTXrlpxbbrf85jVB3dSptuTWOvJ8PrBAU48Evtb99arE64F0PsXehl15eCVCm154FtnSm30A2gw76QiEF5cE0df848v7TyVdDoY3dRieF0TMtQb7f0pyuvCynuEARHbjTwJnkWMf4bMgQe2aRHF8frZME39SLpbY22biS7fEpdxMfpwueO7zw5MWN4DLTCrt2wpolm3g8KEhh14UTljDLia3ZBjqVAdaZ0RtiVUNQ0ook5dQ0Z%2BsNNWtOdr5IoJ0prhbMBIaLtYNZnxYw7pSCyJOYIdcRvaSjl4IOqMt8Ql0tw4uDxWn5y64BsBni9BQMGbERqhDjYjLLyfYY9lJdfd1d5VA6sqX9PKNqwLOPIbJ7un5wbGFeugu3Fw%2BL9T1RBUKqb6kGI%2B15q60nINgK9rN1NzTLXLPRGEnw&X-Amz-Signature=273e13a2a83bdb83063879b2ac0abdc9d3b90017a0dc4d0c2fdf54c2addecb29&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=565096ce3f98df43&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662RNBQ2IV%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T035926Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIBHTEI02sAVR%2FmbFb%2FbIQfA%2BdLQhXAVt0dwjs5zfkL3jAiEArrHDhbQ9%2FjPrLZfVY2lOr4S5IDt3JP8bZT1JI84F3IsqjgQIPBAAGgw2Mzc0MjMxODM4MDUiDL6RdcDgp%2FrOC8Y%2F2SrrA61n4gCPfWphF4WBRPV3kjcNvT1oISe4F67vjqNCu8nbmVk1fpywt3lcPG3G%2BzUE0qY4IJzdsLei0nOYYnGxvvDbANIPIxeP6eORTNB8HKxAWzEg4LAiFvg3%2BJUdiEdaWhiX%2BK2AOl6HfqU1NTdj5hFrojsB5bV54pyeYRft3tKMIUZionL82J0f3Z7bKpd%2FqATzM%2BgIZpSrBAApfgQ9dyPPjOiyDZWGS6BJOdJz3u2Tfc3QhsUhg8JJhmnx7wxQhwF7PLopwJsGNFd4E9FrugbNJ8lmWFaEoWfagm%2Fkwyhchpx3%2Frb7LF%2Fggltfvq50wESLX5RVmN3J4r%2F3duG6gA1li7ScfYWIk7ua23Z6djuowQf5RYR1sYycuhuYiflzAjQFPthvdTMgp9alM%2BQUfgaAzGMdPS0RTN0uKIFC4ye0AkgBQyg7cnabcwky8VyaIM3pTim%2BeSxzXRk7zXf%2FRkHVGBWQH44qLNjClVN8ajBoZx2VQxpOMDp81J1cB8IgmgpnUWoPjdQImWUFe%2BtV6p8OgjHLMRmZdKe75mXDjRffGjVRSM7VhlgiYWbTRUimdV99Hq%2BwW50lEGDbhO2VL%2FjmKCwlL3BQykNjP5vya5mMkk%2BbfTZ0yWAIX5uesuv8Y4Np6EWR8zTUGDfhMOCLrdkGOpYB1GT5cFTmnsGmcpqV8NIeqwQt4WoppKt3y9I%2BSfnTOoqq7fZPm%2BwvgTas%2FWHiC81ZMR2Q%2F%2BAUiWDzUhlRJ3f6we4%2BCRbv6RBveU%2BpEHr%2FiDp0Xs0%2BfUALV%2BrTzLbKwfJ5SgIgBWnf%2FMsuBGVjpub%2BmVaocxj%2BB4nw3cadjXEO8E93R3Lmn%2F3AViapZIggBuOiQkjDPZ5G&X-Amz-Signature=aa3d0f3556a21e69e3b4b6d90565af42e11c2efaaf7c98424a442c0127f8b56d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b783ffb3c658af43&x-notion-source=api)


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
