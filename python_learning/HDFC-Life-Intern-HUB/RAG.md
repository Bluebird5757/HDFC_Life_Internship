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
fetched_at: '2026-12-30T04:06:53.222Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UA2ZAGQR%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040648Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBcaCXVzLXdlc3QtMiJHMEUCIDNur0CnPx0WVtqI0UIn02kuphjD%2BJY1MELvgBX15%2B0GAiEAiysEbOOxy6dZTpMzGPvq181DGKEv%2Bn0PMr1qIwRmLzkqlwQI4P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDBOCPDqDHQqi76gzWSrrA5HV1kaiSJPn%2FLSH1TeHrrx4zST7xgvE%2BX5WXaGjgypqyfpERWrd068Q00n1W9O6GL%2Brh2JPKUBkEJWGoJjRbQAWg68WL2jSykGL1Fh9zocN4fr%2B2oJS%2FNYGxcLzJ3Xh5MvJ4P34XSxlT%2F4dT4KtdbkQzmvilnhUhxWmbqgJjwW8%2FaPZsEQb2kkwJdeqvs2Q3u%2BWCUG7yy%2FHRl%2F1vdFIaJBqDB0B1ZIuk8ndJYbOz2%2Fz%2FO%2FLKY3y50EqyN9ZnwYGWeqLsK%2F1mMvpjZm3QeX7CQ0ZFh7jATqh9ZQdJwzjhvP5bCSnvTB8mgJrDgbpRWGIrBBBktXfzAx8FzWMrAk19mTfLwZBswgCn3n%2B8uk%2FirVHDqLjSm5uzQrqyfjynbeTEp04MUapsFxZ0ArbfCHq%2FwEEc%2BVOc8MMV5khzeqV%2FX5GSq2RwH5kF2hZwCaatnatx4hBEQooVI3WGFdphg0AYFSYDlJz1RjE51JB9uuH%2FMueCVRzp82jqrVBos5lGEAfvl3kLzVh09Xxw0BZcoPXWvrKoy%2FMNaQhsR2okWzSYuAfcLrWEIFNXeO%2BMAwqOOTb22%2F%2BFFIOr%2FDqwcfcCcjjOpON%2FDseOOWic%2BiaGkCt%2FDECbF4rq8mdefb9FyrHUc7qwwTY4rdxxd1bY1xmMO7p0NkGOpYBilYfPx7OnG1M%2BWigVWsHhgVdkWMbszJyB1OQWo3icmDuFUHt0OleVz2Dy079cSFCmt2Kg7VG4ZcEtZGtzoF8CDbWaerfsQoWTaMZVZ2WkRT4e1NAWYoPwyyyEO272AJmAc8DSjw9AADketTSWBRLsvRySQEVZ2b7e%2F%2BvcwvRj20iyEKpGmpS8yJKz49n5oOowD%2Bj2w9N&X-Amz-Signature=9b7a2145d223f52318f6d31b8a04b12df8f7421e8ff731ab52ff39025e073ee1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ab841d11d8329d95&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664I7HOSBK%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040647Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBcaCXVzLXdlc3QtMiJIMEYCIQD7UIj1s5mXwGtuQeJ8ScrCDZVe%2Bz6tAueV9muEQ%2BDNoAIhAMGVaFJLz2zP3Qvn8cl87LPCLreOF%2FKNnDq7h1RBmASuKpcECOD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwsbQBeZC2QXgxoH9Uq6wNbKegRy0ELRUpDwuUCthpW9Kk2NH%2BCjXUIvHxyhC3pBOhg32cLgzs3RgarGJ3990iQg0ZQvBKhB7PZyRNcUeSpIi6Kl0RzzOFjD5M7DvMbzM0W3gg0qsh8%2FqmVzw5vogKfaOmsJMfXBy5zlmbGjaC%2BwakQLPtnFqZiEhWEdXtqgP5Z%2F15BJ9iqiHQXiDbKZmygj1hzuhRSnYSM9zMMUCvk6Zmt9ekKJxz627Rku3MYu2%2BibaQ7cEBJcfJkZiRhpVEhfsebM9jEErvhVYFmmOxbwqhr3QISQCsqQgPVffkFO2LRCqtpObe78q9K6Ed1tTiZS2z4OWC31K4OnvOzuaM76WW6U94sDkPMG7%2BZm1jv%2BM3C7ghYhzQXNTGOnTllVkoAlVue0sCxSJAu20rvdRBwAoi0Kgt4ihksfjLqlm%2FaXPVBkun2z95iPOG4RFFoND7luk%2F1hPmWpj0CG73pGrn%2FKDFiXu%2FwUIkjzTs1uqs3MsW6QS2%2BSn5rmZpK3FCRJ54RLA7NWidcr1slsuy4PSAxyHrB%2F97DnuxG6Y%2B00z9miZIUyaGe9rTS4JLGkxk9L5YKvibgCecfA4RpTbTkGtmSukBXAxjfy0pHJo83KaFLIK4H1guvKgzGr96J3ljzBm204RkDadZUoqwdPTDA8dDZBjqVATCMpnIOHNba9ZxcN73gWenhPM%2FSyfj2UK8GekhBAiu3YjiXHHT%2BUYiP5JJD9tCPoTiauH9IcA2FPKEJ0XL6pO%2F8%2Bf7IRHHl%2BjIpBhQ5dT%2BeyPERga0v2BRsI%2BBMG4tmcfi9wIlowv9NaAwcBLWt3QkTi9DrGd%2FzKL99I6IjMl9tz4OMfTRrNQ3HYuRHvqTD9uzEdriV&X-Amz-Signature=a45d78fd47404f52c68beb210ef26ed0980317f7d8333cfd4e8a91ac78842648&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=206f4f75e80475ae&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QUBRUTKQ%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040649Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBcaCXVzLXdlc3QtMiJIMEYCIQCHXqfR4yf%2BltmqDuPfBuXBL%2FOxmi051YWSYc6Hlx0xIgIhAN023kFKtu9k6ygnIPifycVB2K%2BtW1KtrWK%2Bj067DAEPKpcECN%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw8E31IYPE4sc9Orf8q6wMZkKSlr0Ktkh7TBM%2FymnWPJt3BBEOeWtiWpkjHcjxjRrdk9r%2BiR4ZIv2C9GF4yfWlD2yEIjP5Voro%2Bxx3mIuBf0ZOzyftxnW7f6Skiu6a8IUNAivU5tSMyyOBAW75KZwdpItUZc7Hzj9Bd0luLIdTO7rgOfyM%2Bpt0pOQqxSst65oN8hodEp92rraFomkP7vuMXqkbIpxholg30yhgUFIKCwI%2FjRbaYNSDWyfoaUn7RenzfTcuTMTrBgvd4YIYQiYA7WWv7IxDxQUsIc06vXPga37UJynaKGdK8%2BcgsKo9ZDyjCqtnX19vq8Z4o4UzoxFqe60L1PvpiOoY%2BKbxzCa0YSjleRGZqtFpHeWzJbzXKHzy262ZOkewUy3LKum1taGOThVOxWJPgn8aYCaFb60IakSVJn9DFDjmMLZNUx2jxh2uIPot4zHMjj37gVLtS86Lvp5a3gWMFZb4OkrjvNeTWFeqOngHDiyCY%2FNkJlHuy%2BG98S1LvNs%2FGIYW2KubEtJ%2BekEaWAnkBR3o5IQ6YoA6REQDhSMAJqvrUZVts4K05oFlp2pg1%2FJMol%2B%2BoO4SzO6aoIv91mAUXhQ3H%2BALf8O8db6cSCTskipbuWYafspkbN7LOE3BZPDv9K1Ko%2FJ8UM4p%2BnbiB0nBYizxuqzDi9dDZBjqVAUfqLaMoQc3M76k1UH1POqWO2JyU2u8jKpkSofBR9SotFt1MD4sO8aSgQWXHM%2BwNxR10ifTu5e7sZKN%2F7ecd6uyyRr4QKJ0sgnI%2FoMxSqOwqyp2oo%2FURWnHXiCV4N%2FUMthTgXWcP8KAw10dNY%2BWmvx%2F6ZoKw1DaAxB9sNjRtbBFyDuVkTUm6BWYSuFhJpVUa6YNQ2lyU&X-Amz-Signature=30d38882a093a0c63caf01e70978aabd836a71b6ffdd4fede84539c91abc63a9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5141f9588baab4b5&x-notion-source=api)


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
