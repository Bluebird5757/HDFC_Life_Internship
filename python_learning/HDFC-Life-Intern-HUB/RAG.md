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
fetched_at: '2026-12-08T08:59:30.240Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46657CJYFZI%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T085926Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLXdlc3QtMiJHMEUCIQCNbO4nsIDrjqrUkl5%2Fr713voU1fxUiZGnNtVewjp6KhAIgVgGu5YueKzEs91f8MnwKCYQdetSBWzUmWi9EtB%2B7dwQqiAQI2P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDF49HJdb3BpGdUq6MSrcAyeazVY0%2BW8OyeYgtdueEkREPcGWyGyuPQnh4AeKS%2FMskXDOkmeBF2TdTx3FfB4qWxsOIOzHoZoYdWNX1HHanrLsQEo9KQPiNqOd6HEZxx7j6Sz6Ca5FfHZMQkqrpOkhY7rcvqgIZTpQwQTw1Y4MG3DI%2B3LvQS399E%2Fzor%2BBxJc%2BfWGlLOSKMHDb8kuTo5VqXxKkKdKdUUh8RiMQM2nepaiei8b0LWf%2BafwoF3VbqwVm0slnZ2B7Wf7Ezaez6Xm0HxGnyV71PR2VS2BLWyYlxOyk4PtTivtihQoCIyWqXcc3H1iyy1SfYQI0N9AJc1P2iDex3S30fT7Aeb5oiHvqCL4cUq2GSpk%2FNnfquBo%2FcU7eob5NlnrRWjiSmK2tJMqpZI6VT74Mod71oVTUPANtytaJQjYUX2glR9vY7munj3LpP2NiQ%2BfBsmBYE0NnR8HF8yj%2BKzId4bsTDBPyyEZ2YYtHNISCtHNoqZomPaQc1fXIFuz3swl1SaOz59pYo2MMCcfopquCGs1VD8WfabSsvmOYEHSJ8pfPuDRgfrbp4t2IXdclv7rGrZtyzs454G6fjCALAbvAFJkiAgN6kLreMYxHgkHCr9Ubt1my%2B8PVVC%2Bh4Xwf8889fnw2tAKVMLLu3tgGOqUB7J9YqhPtW1ihDI%2BhW2iVdbAto25wFTFvSbg%2BHNW0DbbV1z8%2FUmAwzHCwbdTQQIs5qdY74ERZGi2LQcDjE70ofaha7N5HwLKGxyKQuf7jpLTEMskvZqeqUmd0MUA1mPnLCpyAncyuQP7bZHbhPcZluSpq7AgJ9VJPe2CZ7igP9%2FPmw%2B77jfG%2BXjr2O7j7EuL8DHtSZ5gpEapb%2FEMTnizQCJbIMTi4&X-Amz-Signature=4a58ca2f77ede4c8ebe7f4036e210d2d9d543e2f0737eade791395a7ed82478b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WBT37MMI%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T085925Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLXdlc3QtMiJHMEUCIDi55CunoSGOYlt4OEa87phxNtWyfC04PahjDVjy5pLYAiEAsO5tg92GIi5AIjxhxxF9Vc5L2UUabW5fCtB9leM%2FH2kqiAQI2f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDA2hCp0TRV9G1QS7fircA525m7SAMVFQLxU4x2WWiPsvG5HrCZbRJ9%2FALtpUeECT05jHY5X6EAZCjSyl6Jgn7boHQ%2B1NW2cLh5%2FMrpUKjPWEKNiZ4oZpliIzEt%2BxTsQwpPmvnylFOfUs5t7BZizDxV%2Fv%2FH45LBIOT2aQ0fmz2SNFAn5tVLzb73AFV0pJAxCEQ54r8rriUH%2BJIMpaEx1WGwwfEbxfIyBi11OOiFeRw04Oxz0qDxpeiiUNIKO6iEJgat9cOICa4Z3CS3apzxUGOoZWsAs5Nu2cv%2BcE%2FjDbEGG73n7xxdfjcSA39op2qqGTgwYqNeVzva4q0qHpV6qGJvQ5zRqEk%2BWJkonzh3Mwp9i3dQhZ1gxcxGYB2ofVbFLQB%2BKMp0BlMYUy9S4ccsJTEdwNYCeOrHE6wD3VSfBkn%2FZVfbY%2BUf8%2FXkXkpDMgr52kAV09IzPZ5vFc%2F5BTM6yGoAWDc5YGzdZzMkJ3X3HXsvIT1f2EjjPaBA7j1E8iNEpKJfDv4rsc4nN3HNTFYQRg6LWJQUu8e%2FYUBrQwe%2BxXZUnH9UG4C2gESkgZI%2BGxS9CrdZ9w%2FnvokR62pa%2FjQFyy13S4ZhWvV64rRnxCbgnNKcvBcvJj2eF9zQc3dLfDALKZ%2BxOp8WKNvtstKOpAMLLu3tgGOqUB3O0xSG%2F0GVY3XzQSuRUlODKbjqmmVlJgFA9r8bhj9%2FqU2SM1d%2Fs3kta%2FrU0c23WlYrXww%2FhIOsgu%2B7ioiJbj%2FDmnVDXRD9n%2BszFfRJSp2OYYG21fXJRKr62ogp4IL0bp9U7MuOI%2BQPCfj11FVfFYR%2Bt9MHdTydMzM%2FDo2dO%2B1KqG3itUSCgqCEnKHP%2FT0sPua2UkPfEdhdPfNdGlpIZPmcdu4sji&X-Amz-Signature=3ef2e0f396183806107b4a1bc85758c9c4c69c061a5511e98f810bd7ce3f6e05&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WJPXWSIZ%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T085927Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLXdlc3QtMiJIMEYCIQDoVmxGdQ%2Bv%2B1Sa9e3KvQQctj%2BWBNnUEi6gvCS1%2FOVSbwIhAJ%2Bmn7M6zjJWsNs5ZRnkWlA5tY4yZUMlY0N7Sxr2vnQiKogECNj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igyu7FJ7Fuk%2FIZhGzXcq3AOe6eP%2BfmWFZ0xOJ3eIbFEmnp%2BSkB%2FRbp%2ByAMKbOJ0OYd0AD3g25L%2BTstTyeXYnLGy9B0SrNtGfe%2FXnGntuvmzhRqttYqr5KxFlJwZvISx3niCQOAc%2Fy7xy52cj0Fl7hxHSqSqH2Sv95AhzvCXkAZ5CcSIbICHRZw3Q%2B2qRf%2FotAJ4VBeVOBD0cjvY6c%2BDyg8Bl%2BJ%2FR8xftZXFWxh6VaXoUT3wYv%2BvCeWyY8cD8Z56uQn9HJJcLzudt3VQhgmBSbataTDXk676p2XIPbFddgXUpv85TA987dIDe1i9eUOBiuCA2YHoagg%2FjdBaGxJcbTzL7oM%2F7ywyW4iLGYXzMrTCS7qnxSBseHt1PL%2FGxR6PiIgTUIzc08DuJ%2BSdldXfRQ1OVdnTjtwTiXsYcRumfeZ%2BOhJx%2B%2FjL%2Fkf7uqZmTs3JXy8ehtnypNmfINkRJI%2F4tlRkh2Co8gtrzL%2F8lbyuoqhRTx65UTQzywRn%2BAi8PcxPvAaurZloW165VHSzvYsuvU6WlWTQ0PstzTws0xD8MQTuBmS0sGMwz6%2Bz5x9Wixz%2BDj4QB5PwQS0quyaJblI%2FbzwevsCIR9g6YF78rl0AdPoe71%2BxR8dr2Mqq1f5SXTYiCkypq5a%2B1EObXPUSs3DCL7d7YBjqkAa3QytJUbTrFnb4zS%2Bcy9wkiWIrbk024%2BoqtVDY6pqMxrBuS85oZg3CIExpCdOXe5vyMDrBKZlBE91WVXkY0G1jXUhT0FOKsuaxScgBHDzF7VFs6jh7NxVFHbTHEAr%2BGg%2BJcYJ8wCA0XJKdj9FVNPiu5gD6JsRhl0ZX3tXLYVCR8yiD6b%2BasCq%2BgbbWe4Pl0OxSJw%2FWP16ogxr6qQr42lidSi5R7&X-Amz-Signature=b9f7985cb4503176f81f077809379788a2d350172527db80b143af1135675670&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
