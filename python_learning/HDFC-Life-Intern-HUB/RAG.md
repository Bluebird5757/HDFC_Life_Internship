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
fetched_at: '2026-12-16T10:33:56.127Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UTPTBM6G%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T103352Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQChrVGSkZDjKe3ouKySIqeUpSvbbjA2ku34I%2FoJa%2BTpHwIhAPrriomHJDR88Do16HBIFCehkWtXcWqcO%2BmAhTH3eT43KogECJv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzUj32L5bQiSzkwNKgq3ANqQjw%2FuHZgWQfb5JjeXxbCTvK58vYWjyWwgvLx%2BbYxZVXVHCtwpIwhA4fSzgxZ8RxRMXwaWUgF1laFumoqapJDWTUgD2P%2F6ZGVh7gbzIIYylu9y%2FMmMrGzj6SyQULuWYfpwQbYCp3Armj9P%2Ft3Cbt5GAiOwoGCDKqtjsYrVIKBbauo5QyUINSCF%2FrOMd4%2Fg0%2FkB5Qw4Kz9NBG1Scsa5%2Bt88POeUt8YtFpptZB3ReWDnrVYstPrHOnGQejQmlawN4PYj%2Fqat%2FUmV%2FrAWmtJrvrP1MI3wqIStj3spwulKZz%2BGZe9jGBNfmX8ouCTJbOdlodSL2nY3NKdcI17N5ApkIcn1I2EeNF8TOJom24v4H%2BPfV3IfflGA8dIhfPBL7uUnYfYnFWwOrOu%2FSLltbT%2Bpz4CBa1W%2BHocAvFBXF7jNLrXSSNgDV6yfQFCJlvfTo7zxcT6wUhI%2BbNsXMH6tfLgbYEE%2Fa13tHWbHVHFYV3uQKKwoTYMkfWIUKztcjZojE331eFM%2BP%2F19Ev%2BESQqIhU%2BamRgNuPerjWuIyirBMeZKYoXcuMRpQ1Af5PksTlBcISwLVlP%2FToVcjrINJBd8fG4HrufBWHAad5uMeYW25jhV3DMISrWvsojs8Hc5J%2ByMTDOxonZBjqkAR%2BUMh7lQckuVTVbn4HAbHgBaCO9fBoKBRxZ%2BPq4gDa7vlbiXZWhmSaxvyyosuWEGtjbdkmmv01W%2FrOc3rUskX1OBYWKg7cEf%2BfXYaSwReW01UwuGspui0L3D4Jgvp%2BJSmVGo8iUjndXv8jMOcmGi0ghZqVFYZFeGdphwLxWVk5E6MKUq3si07T7%2B19%2BdQkTolN0oXfa4pEXcESu%2Buu3Adbr3F%2BM&X-Amz-Signature=7a9e387d38ff323818cf7bd6b3afe4a686f8b019a43e38c5ddec0789b36447b8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2b4084a39ca3ae53&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YUUB7TY7%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T103351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDoD53e2IFEOu9p1W5ceI2zt%2FhpKsqNWt28%2FSWyUvw%2BfQIhAMaTCHuOqHlHrlx06GuMp0p9wps9oJLrVz7xAK9Lfrc3KogECJv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxzHtnS%2F3A%2FGp8tsh8q3ANVbH8l%2FQe%2BvOptxKpVEJh7%2FdYVmBogIbRwZzbmuOMK0y%2F2f1riejHtUCJKUcihAl%2BUtY3CEjw4vpNK0k%2BZFg9tQdVyQezWt68buGBNpYY8RU4DEhx55JVLPVm%2F5w2WIXhctnHLA4VB05VlgeyqGkJYxc%2BCakquO4ooASHxvXIltSPbjeQAbirr5rteAoLnN9ZzyaIgjOAvZG6AVdelGlzsoMuslCe1dWad3QavTARnhnGcfizvZCXUyjbCwmaU1IAPNjcnsHwtDu6Yvnu1Mjzrjbw9QyVtVmxzIuSQEQcHLXvZtB72Xvs4HUIVt6Esc9B9nTQLyEk3zrVpNErrvMALEdS00Ooann3hJSuWFLi5y0BQJxbgiyAdzddBSFcsa07VfPWfW%2F7GyHVdOyeYmOAbNVwuTwwsz9e3URrWD85h%2F5sWVAoIuzSOQlvlQ%2B0ksOsvd3Vm7ZltM0u2Tl2OnwVvmWcGcVg%2B%2B1Jdu3h0e05H4zh5RSyuvZgUxlaTTC3%2FSHRgV5NjrbScTUg2EY6k0208TrnWhx6U%2B1VxPaBpZdadvxN4dzqTxV664YopabIt6UAZvZ0lLj5UarDAOnm0qdiC9fnrA7yP0qMwa%2BT1h57PPG%2FH6q7QzmZPnndQmzDIyInZBjqkAUYaQ9BvZK8TjYTUBwE2ofqYQP5NZz12A62%2F3zoPFtV4kBy04KZHDtkvc1bQVThPTBEYQ5zIzTbMoHDOvChW1E0BQG8q5SXXSVUI5AISaUwZnXn4kcAuDyhv0CXBE%2Fz1X%2F4z%2FvAM5261DJBD7pqSAKBTB3tNJYiUW2jKa61SSBvKeweMb8IfmXx5VoTeBuK9Xq8TsWF1pTwFhNIpAW%2BVvBI0EhPa&X-Amz-Signature=9719a96d25b613d5db56fb23a3c90aff3a82fd0e584cbd6ffe48f10b6825d4fa&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=db9edaf36be8dbcd&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QTLFRNRK%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T103352Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIEedu58TSImDC5HJ58FdneC4s5dVE36KLuJWaiyF2pYjAiAavF6h%2BNHHnIFyvwFfDj2nzXw6Qdc4ASQewQc0t6FuSCqIBAib%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM5W115Oaby6oUTssCKtwD6VTgjYpeB%2F46CtIrMAxWZkJCw%2FSiucdVhIZigJUYX5AeoLkdRCnxNfEhGUb1ibHNP%2Ft31F%2Flr5tb7GfJVoZvCX6APzlr2AiSh8ZpZwOEWR0Ta3bLS50ybR7O82KIY6mXSLKd6QhV%2BnCDrL0Cj8s83ysvWl5Fody63LkUxiNs3zykPfj937kAht%2BZkyuNhwWC0SyOmnMH%2Bv8niV%2B%2FIVpeUEMVh%2BPRTebzMrMT3IFkW2TNKFqF7SkD9x3NONeiAt8DrMjw9rYMsslLvGXVor3SWophlrk%2F0KllsgdISV%2Fju27sxCqhT3nWHl%2BpYO51%2BQzkTItZ0z82HqUpeGVSxcJUBtuGZ7kqxot97EnFFHX%2BglgHPSvgNj4ShFBdsGoVPoxcS9RwPRT9fUjYVCK99jSMDgFZrkBlQi0hitx8AmuXbWRepGUK%2FTsYROg6foJgv1Rfd8ylR0Ir3MnKzpL%2Fs71fjBreRnxEJcdecO99lFksY1KJ8i%2B%2FOpmsMtI5x4ILiEwsJv999u1V9WEE5twee4DSqdyh5Nce%2Bi9hslFeAg%2F3J%2Bfk4a4C3dgM%2BnOsYF3Y6ZQN4ZyhTO5TflHA%2FWXpQzJbuCOL9oRZnoq77%2Frs0yYazvmcp2VaYa37ekx3Fikw08aJ2QY6pgEIK9tZNbPfpSonEjpe9fDPc2Y6w0zm5IAVSA6Y9vFdxemPJY9ggLRfEb1SShNnC4A0STodIrc8BehzloQ2db1HyhYFHDi8N7SOu5K6E7jOtGgVwxLydaeWpPg3W%2FUruR%2BK2STZueYtzfUAChJMuwZGz0A1gE3OZkfHKHqXJ2WI26XkbFFNnXl%2F7WccQkNHcAum3Hc284I9uoOQdh9S9np1XaN1CJ2T&X-Amz-Signature=8420f0dfa2245a246f0f4e8b011c3bf20bec26fd2b0b89de01c66df130ff6813&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ad0c6240ea49dcb5&x-notion-source=api)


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
