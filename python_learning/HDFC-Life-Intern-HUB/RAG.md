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
fetched_at: '2026-12-05T05:10:26.445Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UUKSLMIE%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T051021Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEmVIK4G6vA84hsKl3G97xjNf0ZICRgUSiDriPGpwr7XAiEApEiRlAgXTazTBP3X4MRbXT8SUR%2BX9Spn6pSMFcpKcQ4qiAQIjP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDBZ4ronmvl8kA%2FyiXSrcA3D%2Br4%2BnLq%2BEIs4nDxOndXouvLrULttxWfYjhXYKINvbWMCzHbAZOQ5ZVJHfNmnXhG9Nd8Ekik1NQhWYWTawOr4unvwwPqomMCj86V5vqLh2ggvIlF%2Bd3LaPO6XSY7%2FJkmvtBj80WiEZgjeHwQXEuOqK5JyAkBdOslymGwa7v8FBPcI%2B4Msis3jA9Nagu0O87ZiYugCexXGe7oEGA4wjS1OsbUu2XwZ6hLfCb1y9U2S8WV4Q%2BD47Lor3f8pGH%2Fm8m9MlFh2y9XlDcLS2797vc9UE6Q3tfI7GyIYHrCdk0obTARNDNfV5fc%2FKKuAgeccESpWWFW%2FpOAoAbJm63UfbFu%2B%2BC5%2Fesy2nMovYXUZ74rk5RZo6YQpX%2BIgi7IFwM7yDki0G5MOwde95T%2BNoqjofw7oHGB4p7taBuoo1rKvSDzuIqujBxB76qdHsGEY7TPsXHCuRFv8MjykFD0fgLIP%2BvzwuJlVXwvUu3NdZSU5fNzSm%2Bg6F3BwTCERFhriSnJYni0ybUdbcovubA2cWFxaUwVkq79%2F5uebJQ21BkxW8VN%2B6BRtNzr34Ix8pBZasU0VVWkztvLixfl9sknA7iaspX4XEWcge%2BjfG3UFnYphSvbQC0ey5DYHetkyAHGx5MLiZztgGOqUB6tN2olJx4WpvUH3KLX1S9Tgt0wWy98Sd5Jqe%2FI%2FDv48u0WOFWWK8K11FBHXdHT399dMl0nFMzRSZYt2G6hwG6XfyGv2ycYlYS8NvbTjgSbdVTOKMDcd%2Bl24BA9rwBWU2x1QuH3oNYoSt6b%2BFiDg0mpJKw5wL8a9K3VllURPkuJvUTMx9y12mbsazC%2Bo6Unj8FV0ghVsfcH4ET4pdZQERgHllRsqm&X-Amz-Signature=9ac1095b7d37fdf96fc54604a74e1f6160251d76f6b50313cc195c6b22827d8c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XDULZDYI%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T051021Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC%2FjlZ6aNYxPxXAeu7GOQDI3ChnUFOAl%2FHfsWnslZr0wQIgF388%2FPmWv5F3KaZavI0HDhCgAVHvfW7YGmlsO5hBVH4qiAQIjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIzkzq0SMxzH9SVA0ircA1c%2FlYMPei6H%2B%2FN9E1G6XHD9XLYlSDFWoBqJL7uAULacSVGywhywB%2FDr8JpQqS23rTCV8IutuISkNuMWaLgEnsBMiK2KXoh72OJ%2BhebX9KSWxM7n7Inx7FFc6o7w%2FisjU8HYv6MuvnbwBYhz1ZdPTWZNf6bCghT24dAfAOB7KNP7og9%2BjZwkAGbdiouvxPQxGHbUJy4%2BjYIqeGDbvcn8RmH9eaDGiK4CQl%2BqIq6wRswyDi5dJm%2FBEcmDR7KiJaTFU%2BXzASEYlLs%2Bs%2F6H5qEoM627Z2O9MiNtBSIjAW%2FmF23OsPIpozq6%2BmlWai0MArP4vboRAeb%2BhyATSRsOIdjRkuR1t2U%2FBhhFGB2BttgnItp%2Bt1BWqQWmsYdZ5leWwYgADi5rI0Klbl6dmvIebpQXowFnFJ%2F%2B6tv%2F06yyhkTisCFa9cd6UrWfnIlQNivf6eC%2FWmhOwSC38FAlPGvdDxNUA3irjxYIrX5PHVLjxNKT92W4SDock3%2FjFPQDh9nlj2nYDfriMkHZl8rM6Vcv8MGsqW3nhYot7kt80BjHgrHTh%2FokjaJUesfQkA1Dlx%2FEV96%2FXUKelsRe9k39y60RoPXXbVr4IXCpGjpI61ff%2FjbYfDDGg84dh8lCaeA7Vh1JMNWXztgGOqUBh0xvoeVLUSfbs23FYcowOCF%2BD9BUfGE%2BqnMLH1u9WUTX72UsWrfM9VGseOmiNmDXFTcwwsV6PV0dTWtmFAFrfIJquunu7SifHiwL0GS28R0SAYNzg2OEC9%2FO3fp6%2BbkIanC67htkhVQuvfr9hJbDDwRAY8nLs9XXOUvjA%2BTbIJb58XJg1632Eoce78JovIeBSgY2uH0ZbkYQ4Hq8RGFXAuEd%2Bf%2Bg&X-Amz-Signature=e3f5b93b34d61b81734d974b5494ecd7e9838d3986d4da69c42cb9554d2e7fad&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QD34SCDW%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T051022Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDJuGf8NUumEItezNQQ%2F7n1gTBRjOC%2BOIEu7ixDIscs%2BQIgZztBh7GjAQf45ocgLwz2AvgjCIhJLJioCijRxUY4qocqiAQIjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDBjZKVzKmYQRCy7T2yrcA3Z%2BiBUf11r%2BO5vDLE%2FNBirgrZn1oW5Wlzt42tIvgKJByFNqqrKNBhjXOH03gn%2BS0HSf5sWugOwa2okku9gzOSGkE0MITvbx6xMZXz9iBO8EIQVRfaPOYmv32iWGTUVnkFdTO9%2FG7futa1Jdbk5PuVOKa6nM1mlisp6dfo1DMMJ9QoiObwonGOaXEejhrlcDSd9v7klDo01yty6V926Io5I1TclOnXSl67JP3cIKrXh%2Fnc6mfDfr3mKjPrUX0ctLtBpzNqIeAxdQtyvhMlWHJgD0XumvBug6zmn0G0RiN4JRdzS38jWv%2FphqHPkJ6kSDlsEP2StWRQlsYJHOSHdfENZ5b2AUdCYbDyNQTq5fDmQ387gdCe5I3bO9uZsE2iCiUaFVuNymwKialpYc7%2BYHqtYo6rs5rfOMU5G4mcdXZex8zjA9JbN29qIh%2BRwWJGwo%2BcMDJ9LW8FAfdeWt34q4kc4qWmsHdPYsKnTB77%2FQZB65mjO3KJ0Y0Oo64e0hfwWQCccGm7UMQYz2wM0CMlo9pugOdyLUUhsczWUANIrM1zMLf%2FUZ3%2FTnA%2FLNRQFh2xXjs9Bb69GOF3Oj06rM2g8umOS%2BuQaIFX%2FJQwx78FuG6yKyk8iT1548unTNa0RpMMuXztgGOqUBwiuHnMy70sYhJ9GHZ5C67YNvBoWJG59s87CQUWaL42EJ3KxDs2JW46RodMOEPuJrO0D7zMqDIxHpQEo6hnCtMC0Cj2Q9%2Fdr9BW2DgfJiubE%2B47TLYv4P9dPWoGy5LyW3KMVQt2xIjI8Z0AZTphMFzgnAkpkS6Y3oeB%2B9hzEAUxPmd1%2FYX%2BfRiU37cgRC4KnmkHhiyJeS2OqI2IlCG4ORrjw9qzrw&X-Amz-Signature=8431681c9515aecfec5ce85f21d819bb3190e2d55880f0ee0e2e87d1c6cbc83d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
