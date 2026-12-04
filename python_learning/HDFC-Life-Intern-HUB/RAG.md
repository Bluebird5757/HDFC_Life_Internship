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
fetched_at: '2026-12-04T12:00:55.618Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466USX3ZB7X%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120052Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIDX7yHTAs%2FxVIQzXINiAoPxm0lzzPK22J17%2BT1YqaIubAiEAg5aD6u%2FZNVaqgBbERP50oGrOyl60%2FThxDCLcOn%2B%2BwMIq%2FwMIexAAGgw2Mzc0MjMxODM4MDUiDAkvsLDMdE3B1Ql4AyrcA440j51a%2FvOTHV2KjZCRZC4ClAr4PWOEjPJRjQ0HKCYALE%2BG9xBb5HrupuVckhhaKklWJYMpadRB2TuGYPRPrEtEqQoYgt4gkHcUzEXL9L0PZYTD%2Fe6aS35p%2BzHwERgiN%2F7F4Z0uukL5ubiOIVIi6uShp7ApLGadrbfWZiRoTL1hDLWN9fOsu7RPS5eeUSeosuvA5q4lNHFWyocL6d9%2F9GcgGVQLZnc9qFodWRutMPTVSgV%2FEmZiVtYGTnu77LepCvt1FnInV8ku%2FWg5KRKluW5cveDft47U1yHgODULP2jA4tVLh51%2B61n927dMvHTdp9xJLt%2FQ3K6HbVk9Ngy9dkOrzoIZNNV6qnfDNMpiAGnUTlAT2T2CXlteBmpfwxHHgcNBXsVL0otGjGFhhB0XVt0%2B3Ca2TaALsUU78tbXiSZMcyP1%2FgO6FxGh%2BSk9EVaFNQrSJOIVhtLJiG1z64cp8j6XsbGUsI%2BtsvPgwNCOHrfO%2F%2FVC5pamJzpglGRPxxWKrHtUiIDPFx6sBXq5xqKwPdZm1%2Bx3%2BrFAFF%2FeWAbDXOY7zGHMVDLZlWfVEKDrinmw3%2FLOIDaZcBJyw9h8knzu4xXwioV7vGQUl3K%2Fu6JNtfK0GZg1sP7WoGF4rDUXMMOvytgGOqUBjh17MXZYl04pK144IlABLEljYnaexeqnZyBGfotnbQkAlb6lYGm%2BoHVS8IyJ7wS8KPowBzSgrq3Ei3%2BdkQ2vigA4gViDqrb3o%2FOFY6EEKDuFqEmTHhrZ7eJM0voEYbJpd%2BPsxX8uKwhw8FtizTR1%2BNjps6SzmjJHqzUT%2B4G8G3EAWcDegYENHZlFeL8rfEKqDN00ZRcXs9l6UVlv8zsGF4yVtoTn&X-Amz-Signature=f21a54e0e52f9f03d4c4ed75e5156154abfee0821aa09d0e64945010bb214ff4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X6Y2CIBB%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120051Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCW9ENEgPLrYoraPsqhv8vo3l81LyYQIwiepfwsQW%2BpTwIgJNjc3BeBq439DYiqQ3brEE2LD7aZTSTh9RxZvpEWYNIq%2FwMIexAAGgw2Mzc0MjMxODM4MDUiDGejox0Te%2F1k6wSp1yrcA1kwr26FoVf1YF2zjY1bH5AMei1tepRkuGnLTuXOzv7qfWpIFiCtsjstPrcF%2BACDshCSeMp%2FcJWN%2FIqDK9OfTypq8zaCILzeVK5J7V61opSPE2lKGN%2Fe%2FS7qscXPzGcyYggabdAG7d8iiDRtXU%2F%2F076vFVQ6pKDJM%2B1KP9kgt8b2K6JvJ0kkijwlixR556GM96Vh8iEZIBcPtUC3QdH0OS2znBR%2FYvVnVE%2FnunS0rCF%2Bc7u4YK%2Bp1l5TtUBeDc0DXXTGaAyV6tXsXfHfnrbZU7RIY%2BVGcRnUJWZw7hFyvr%2BHNlW5beX5wgQe988HjHrPNnn4UREwOzQCkxhKeOXsCociFqdrTvglbAScZw9lJ88xPHwrfCvt7VAn8Tmo3PReVON1VDniHcwiS3lQXJUhQRw2jEi1eATn6X0SPj%2F26Vd%2BPOTHbLDMSJfuXg9Gm2VqYYZG1u%2Fqd8McSYyILnxEDts1dGAp5yjjvEk5B2m29w%2F0Z9gOMkPfOYr3DgFRjcNWb0mLGrUwqEnVt%2F8Z6OK3Hi%2BtpFYgc9bOOSnNTCxxtv2D0IOGCdyTybf0kXR7ebFeTdA5K9dUZDE%2F0zm8D3gUyL4xSkKRPTxl9ZaqtBJSuMh8xVSPOrpie%2FiHKAXMMKWvytgGOqUBpDo12DWnjQJpmSdlm6wodhiXs9O8Al81GvcEGp8dq3AdFDdHMCy9zvr3Tr1o%2FKCGx0WrSGWfCJCjN4F5alqJ%2B0X6XSxe0QjaOm9LbQXlYdyNf%2Bf%2FoIaZpjXx02hMkL4dcxT8FAhu5KI45KzxbHJCELa7Wp52iI%2B9dtptZ8B73yyLu16H4bWQsfri1o3HbwZgNsfAuNOaQ5sNytBMqhmVXzR2u%2B5u&X-Amz-Signature=6701a6d184074c43a7a3435384c6a37a583d609f62c71695d3c79313f7b31ea2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UF5EVWKX%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120052Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDhmvWoUMOS3sKrAQFJnmcdzR1l8GrPzB7gsJ3l2TzK%2BAiBXs0Vh4ZPJMLnxTs7FSXhyLuqnQ99GJG%2FYbJaycEw2YCr%2FAwh8EAAaDDYzNzQyMzE4MzgwNSIM72DVKYdDLlMau151KtwDG4fF78NtWvtbIerq0QhMReyzxcFsARvF52vCO6k36tuCZBeer1O%2FVJSxaVkYLW78yORLxC6B%2FYIqarp9H2QCO7exAT4wLMKFMbmeHbp12oHCCsqbiMsKgytEFrhH5ytkciMUiiNlZyDXWfSoVf7QXMF1B8wAvT5VpOS48FtsICvP0Vt0SDv2MOTvknoklJILquCacqV6qLh4ukY5%2Bnsnezcv5lyUrxYT2OdtrPR7sjCSvESLwSrMWYeYSa96t3oJshmejxbz3%2BaSeRAMEsTl5Ueb23v6UtPi9ZqoKnFeF2cLAXIJkdLK5sx92Smk36tmLGsiraXn6Hna6owxKe3E%2FYXb34%2Fdeb1e%2BGcxUqiEFZfDuHfBpIml5Q4VbX2SPjiWL6RxrlycWeOr%2BjCtgYbRsJklUbWjLC6bV7F7bJj2IPaQ0om5KM0FwaLHguiUSwwJVVrIpT7plR6edKXagmknTLSac0T3ZDwuuq%2FZ8X%2FHRXtQB0xAlATeUlMt3LgXftThZAHshN7Xf13nwaioF6pLx%2BIXtRa6ieyqMMCa6wE0jTQpPltyqtgCUxK9SFpl9%2F7kseLxpQvi1CMXrP90xmvsikNWOSwuxJT5ZF6MjK%2Fh%2FPilnrocTUJd8pjM4Ewwj6%2FK2AY6pgGrz7B2UsYutZ8Stc%2Bs2FCzkKypjOrYABjhGqCUYddAJAU0euJPWTxoBb%2BNPu90xOEy8xoi65GnxkGZbqFYPARqhkhqbdU%2FdsY2CFZ4kP7coixMDIW5oUEOQvqg2qMGq1Z%2B6QF1fxgFS1l8ihYFXBgFrLkei5XxsBIxSGUyehoZdqoLMdmxswIbSlBD37kKRi6ctwshiRaKnWTUYFDAqhKsrYNhZH7Q&X-Amz-Signature=fbd3e4715bf2095998a9f9b7b77415a5e1533c6272feafa12edddd12e8236c37&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
