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
fetched_at: '2026-12-06T04:49:56.346Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XOLYY5MO%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T044951Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBQXvrOzrsBUC8Ba9D8ZPgWvQMoYNq5iA%2FFqavSG3HOZAiEAoAIDH4HrZjKR5S%2F9xWCm5kX19cIJEpyZvmt5LKqAj6MqiAQIpf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMR0nP2l4iFvD8W0%2BircA4fHrxEEWbbw0M0vzJ10Okf%2B6IkPSWWyZ4RDmPNvlIB4eXbjCgwgABbcInW%2FdV2CDJAlIr92Ff6OYK%2Fg4OvqycPeQqh4jXfN2g7AxwM6ApV4%2BSmne7KfCEWtqnPaYsb84IxOySwLigh52KPjF%2FmwRkotIcha%2F%2Fr8UHjpGk%2BDmgkIkRdqUwwajZLjx0utmGNQUk7sl25A8l5l3Xf2xPvEo0e7Vc4QyylluSNjjtWBTDsdZYQdAicWDPzFS9fK1qQtiihbT9tN33UQ8Fs%2FI4pjGL8TkkzZeTHgZ6jSRWfPWGvHy%2B3ec7PFmqS6UCJCHXPDiv%2FEjQ8W4w1jxRAy3%2BOAkVdN1dLXPXZjHhpKRLupz4FQPSh%2BcH30JloNl8%2BD4KWlI47LYXsd0D5y7hwTqh8D2icMxiYdEE%2F4b7vY%2F2AdY%2BovD4NAOMNqTwAcQtOtsG1CjasXOvL1ZZaVO2m%2BHQxi8mCk63P9KsRbKCvH9%2BLHp60xfP0iqRZOnea0obBX69gSj2KSFlEgb0EZDWB2eUm9K5x2Z%2B%2BvE8%2FIpvVChnUbgNjpJDfVy%2F%2BH3Y2wmwLIyRJEAjwNrWjbYtmXPSF0OaT%2FB9cs9wSM4Ol1m9h87qu4HLWpZjxiO53q0a9oA61JMPvE09gGOqUBg8yWps7dZuqtnPS5iIpsuLZFr8QrY0rgwWDF5CfctCzVztlYpRJ5cCGpr9mEQe5bwPWi8wp2dMlWxeMF6M7SxuwxHsdpbQCX6XNok7ZOvaqQzZ6ED3%2B%2FAP5hqwSEYz2DP0PLi7G9ODopbECGmep0rcRl3KV%2BFxiQ80efMcer4Qh3hVSVc7RJLH1AsA2oIy671kA8pZfIYOg8LEyBAuHZ3u3Bw5ey&X-Amz-Signature=55ada3efa23fa79155cd3482647d15e066fe54ddae8012fd0bb9d9bcc6b73606&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VHH2ADW7%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T044950Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDQGlqV5MdCBtTlxOoUAhP%2B%2BeyTPGujUp0jnmi79mZ1KwIhANzdGxaZ7AzXBCei3JOyOEi6lpsMDzL9T2pN6DLZuwS%2BKogECKX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igw9Lw3bxfssCJLQUhUq3ANccIO%2B3IpUXIAAXcyoBgPCu4dHyZaSXq0mOyI5nF8RvlPEkihMvkYU3ug7qcYZhP4jslvoRAq5yvLJ4aXCWARVaDGwZraORTA0Iu4Um1XZFdV7JsrfIILaTKVi2Br3SM6M3SimTLKx4Cfc9sk2WQC21egYpb2sEyVoyiSkAh8HFPTAYU90aPUL5Ums1RqlmK4f9dinOUrG2VGcQMRPQQgwNfkyOj6QkJLG3CQkrUsRhYVhKT2pCl%2F75KVIA7U3bItEiJ1ipIaVReTxOhmlkPJDn86hA2990kb1W3E6hXC6fSA8DHXklNaR7AwmrmU05J90dNVhusnerse%2FBN36NSfAgar%2BkLM17P%2BKV5cAmO9V9rwhxOq%2FAzABHqz0Qyn12GyxI3wkBpw8tNj%2FFONOkxAJIa26I%2Fig75iyJt%2BAZJMQn6DFXUX88xUWyJmSYTCqR5kH7pLEsXiFCsUPED%2FFDu7dtSMqwXCpk33crE9GRddJQHjPIJZLeGOlvnJmRMlo%2FdrdQQT8QS2005nICaAGWO4UUoNsKcGyiXw836CL%2B0%2B1nraJ5iYATjyYtVQBOoSTT4Bl94EhPZ4J1qhYzaTy%2FQ4Jd3y1cVE%2BUvXwwVw0CE%2Fb01JQkiCAqCxF2qBZTzDEytPYBjqkAXWv%2B9SDOYSH2wLMWoYMQZjlc2XyUc2N4jpFXoq7hrv0JwOjvvXxK08mEMv8WmpCWe54CAIIYFZzSBmlZ85ON8O%2Fz8gHXDMWiFcVCenB3lVegzhrmUPg2EAwPYON2JOfVHVc%2BZfj%2BS5mYphxO9Kb%2B3K6U0VRwfrG4%2FQsikUXnaRhN0hQOylTmGVTz9af%2FnVFZbsR0HWl7JABga%2BqbnuXcIlqCbAg&X-Amz-Signature=fe79999349b416be2c72297e21997f1b7d708504aeb573683bb0452cb0aea836&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TDV34NAR%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T044952Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDauxkMGvISPauO7855gPTagSy%2F0HiSLArq7Yxeh%2BA1HAIhALJ49TvpIjXaBg78wuthbt%2FwBh8fv4iH8ATI4GT2G31KKogECKX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzjruL7TDY06ydjoHAq3APtUgUPckwOLe4rvrMRfidr2ogtf9JxPTnNXs5Vrs7t9%2FxSAnozx6xAb01ApEzIImhlYI%2FwDmPcpviYRKmS0MJ0L4hOPvNQw9Dw%2Bd6BK286rEs%2Bl7MIMNsTS%2BUOR%2Bm6gmIAxgKSqBgfVv2Sb7oTWDrxTM57wcxhWe4a28E6HTNm4tBxKyT8DSAlv7Zogz4ue1yZKx8mLyr4X3kaTmeNI%2BrYL%2FjP7k3I3eFLc6siDYc6aHh1SyGdcAOhDITHzidce%2BxJfCmqgL4bfyRp%2BpcplD3fIn8JeR9D3WXPtadUrDcqC%2FbAwfHb3qbdsHxPBNsbp0U%2F0SrBLhIy8fMc5fbSfjjxEthQhAg%2FOs91XqT7CiJlKf%2B3aDNJkcke5JURMNgRicWWIMRdZeSsbXwnzak5N1HFB3UKQAv%2BHE7lnHWXS0NpL2mMiz5dioxGBSXjXeO3H%2BVjqVPQtJ8DRQVqKr%2B%2F%2FNzLyue8E6k9l7LDYwjBaSdsIbD44un1mJEazn0xg0kgipCaUD9j5tTF0W4D71Ym7%2BCcDRsMBFWgvTAwV2Dun98PJ2YeaTvQQ5VwMUy5A76r5YXeyruIQsxGfDqD3qrXZc%2FKRn9ub6npxaPh6DLLTLDV6ouNn0s0h4vvmUH%2FBjDBx9PYBjqkAQBzVdESDGb7%2FYzZsWy65L9%2FtMJCSr8ybbPv7iJVh%2BOUAdDOZ%2BABBeZlLLisHAZPgSPu6sw9K0HpbqGqmt1%2FJJbrDkMLmxEGm6u4MwYQxSuq0IE1L76vx74zr0ZDWig%2Bv3MmECh60fTs2%2Buf3dyjG4d9EHN%2Brx4Jqiol%2FosXJHYCkccb6E2mwm%2BT%2F7jcaM%2BxUgKILxA%2FgfnGuTsdM6J5qKEqo1tA&X-Amz-Signature=7f3c3a9cd4aae66a060c3bc155f806a088dd641689a2fe70743927ed2bc13a2b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
