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
fetched_at: '2026-12-07T05:09:36.263Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XU4XEP4D%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T050931Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBT5%2B0CpKyqSo8%2B5uk4G8jLdP4T%2FT5AJrwbzc%2BkpUHDqAiBM1gb4ub%2F8j1i1gR%2BF7olkzf5rdroxO4vxut39iiEkrCqIBAi%2B%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMO3I6cZ59%2B1kbaJzHKtwDN4382wMVdRTCHbSBIiZBcQP9X8h38t2z5dFwzcPmT5koOXBHFFoa1nvLkSLK%2B6yREOqA7EYvJ3Wuc8bdGzXjHxBejiFE6467C4ooNBFAob8xF9QUkNm478GUJ8oKD%2F0yEeBXUarnhuTf0CPBtxlr02rV3NO0PKbrGvM8UX04vXO3%2FgQoKCli3w%2Fd7cQPrKgDLh4VUkaqylFMEYikvTaQZ9ijR3VmFwAz7RDSmqD3iy%2F%2Bt%2FPmiUivLHFf6LV7kbZXpwuaactZykgtett%2FOyR5vV%2FIg5G%2B600%2BHV2IdQdcl%2Bpqz2KRn1GwaLAHVVw4mfmjFLBmLmqJV6otLSBf%2FQ3rD256w0TizFOQn7tJJnQyhJfGbJhY7K0Vd9jkU2ay%2BqzPWtUkuwpZxFENQAidYPIBA0pbsRlvsX3cfm%2FjIKwk3ocqcqOPvv%2BYwY4Q%2FG6Q3yuuJX8MZvJ%2FISdm0XJ54oR9fI2yA%2B0sVtpPJ%2FI%2BbnuF0X%2B6SdZiZfI1WcGQxz5SHuPv3EPXvFyQQ9CkxofnzPGVaOiZqFzeAW7zvG1Db49qBwepbdw%2BSnz0xhLlhRCmHtxsKQ%2BZncwGbm%2B1kyceNz92o37XzxFJBo9g5cMrf0ZUk8cHD%2BbTctYlnFjbBAcwlvzY2AY6pgEctSC8bORqR1LjHJPwMNEkHvMp1s0spw%2Fn6m6wG%2FRmtWP9jOJjvH9vuRupTUQk%2FMiWSGkxGu%2B4YddRlovxNH1R4nw0X1n6JPytbvg7GB09tid8VvRDWbeQ4OFsWaR5l%2BBlasuQgL68wP1RfHPo7NJY2pEdy3wt2oQxFUI92uNVANNRtJOw898Y4FKD8TzQYkMm%2BqSvIJw0HJvrGur1GV9lIEBehtMT&X-Amz-Signature=105e9b1ae67769f08a5d27113cd23f086bf56a771f8e3b95724958125327abb0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TMNJQDZN%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T050931Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCD2tQhR6caT%2FPOWYE%2B4O6e2j9G7m1fha4OX1c4qx%2FpywIhAKMN%2Bs6a4xio7aXrUcPIVYDa68%2BjD2TvJi1sY8JQ61%2F7KogECL3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzkYqItKggp8U2Zm6kq3APHh1qSFH2ALIpua3JQlq%2BoBaQC7kqM0tGTDKf0fG9zeR5hIYFLtvJ7nyqAIlh6%2BPtQrbOxf8lONx%2BNLd7n8paMRVTJt1h62i6BFiic5QqDRljanJcyaONAm331Zm2VQQedjyOAAxMscw6%2F8ugJf60TnuqDc8EShLk544GEnkr1%2FFEgWqb8O7F7omst0yG5cyofBdsOH1J5yk9fScuTF3HEQdOYqY3xuRaMRNAbRW26YBM5rhPw%2F764UpWVqHwLbCeGaPcxCoi6Dm%2BuetMtY5UHlIDZPlO09S2yrFmk1feG%2FyBMwI6RyWxlr01ITyIwYzLI04UVFkU%2B9AKx6wfgslvk2wOxGTIbbR5Xr0prqXmSy8J5ZJklS801xzVuHdMVvOdW7pzCzv68frmtwrDIiiwDU%2BlLpcpBPIfeOUDbd6aiPvvbrRG4V14qXwdYjn4bIs7w9Z3rcYhffL6RxSpz907x%2BKlhM84K0H3xULt8UfzPxq3SJCsbmpvDRCxd5LoTgHiSwmP013Mst4Y%2FRSwtxTPDxy%2Bu%2F5ZnIXSzoQUYMpYbjOWfkJU7VfR57JuDuVC3lplGCTBnvIvHTN%2FwxbkX2ThQcqpqtJRXA1kjo3DygQyLqOY33XwunX4PugrCEDCP%2FdjYBjqkAQlC4P5uCB8vA6kLmL5tatld58Z6fBS3ag834MqWRVeyHvzXDTUM5WL%2F%2FXxsLtb5cZxT5i8UlIN5AsE9tDpE%2F%2B748rwFx8YcxbLvF7BEIx96N6EUQ8xuaDsQbbxbi5edEAn%2FRxqNzx3C1DgYlPKsyTUmgkFIdbxAoCeEk9%2BjtHMg8z7wuRp8YLkb2fjHPpRZwL4r%2F4MJuEVkKqR1fhpwmwKEKnoQ&X-Amz-Signature=7dc2efcb1b0d22ae89a64f7962c75445c68f265a55cdd159869e35714fa65e13&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665QO2PSAF%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T050932Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICxuiTxEs6w4jDb%2BGFooEdVJHRSp9zztQHT5cr%2Bzxvc2AiB5hlF%2FZi3aq3Ix57i%2Fb0jef4NrCos0E4pXmI32XNBvpiqIBAi%2B%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMxjypO0riO9gpa3cYKtwDHMni3OQLZTrFk8bbJ0X71%2FNc%2B0a3CsbFT3gbJbRxTA5UbzD9zKbJDKsPqZ0tNIexTTZNACalozES%2BLGNt9lv2ZwRcRZQFMqVnWEjMwOvEA%2BcDZSFvZSsDF2dWTvwdspmYtglDsfIDxmpMG6nLE8mRenLCsL0cQsZmCY6tu3Ds7kRjcO3q2NARAuG3%2BOuWsiE7be%2BYBSypZsnWnYNUup6aBbYMskEP8%2FgfOJLKNPNQEi%2FDlz44tSUmMFZztblZ%2FRZmLCxW2PLEjgjn9gA%2Bzr4B7Uf%2BeKuSJQJ0Ld7LOkZMfgWtmtjDUBneutWsm9ww4atRZf60B%2BZc0%2Bu5yarqJkEp3OS78DWJJi9DeVuPnkga2D1ti%2FOXHmywcB5NgW657SMHfGlLrgZVbYxYyrFYlFzKt9mbQ5h7s%2BBUe8RC5CyRPfV0NscgLvpkkKe%2Br13l%2B4mQbuVU2BYiSSp2BTp7EdHDvmDnntDHLpfUdS5LlOc4cDFIB80faBJjfbhGdwN0qcQhKn5EHG1WjPNx5BAyOITi5ehnWirtAaEWZtjoOPOu5x0D9clqL0QLTiVFPxBQZmfPX2749RyALfTyMJQCyOmTuDViY6D%2BmGldkLbDIEA9mlZUjbaf4sLO9jEVEowsf3Y2AY6pgEKsk16hn1zNqUQP5RX6FcM%2FAoo7mzaGk9PZ7QYw3UEDui130naBG%2FzZM84Znr3f6hhOQG60AnT3JEeWLNQQ1y9No0jJUJhYqPFMu06OiMcJdeBU3hZknzbV3Me5EGLTbeSRYfWhhB8CQ9AxAAWHNz9r%2BZihntEBIynh6EBcftvhCIfDvVZ5e3McHvHiYW08lLJtEoby3z8zOfID6vYCzNkAkvcPgo7&X-Amz-Signature=aec8eeddf2d7241ad1773c34d0610d77f7333df17ce826c609786b31c1516d7a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
