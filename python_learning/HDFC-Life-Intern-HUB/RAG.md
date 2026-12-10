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
fetched_at: '2026-12-10T12:00:28.577Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SXU77MP6%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T120022Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEQaCXVzLXdlc3QtMiJIMEYCIQCu%2BehZYZpYLgxYS0cbSaNx0A2U4TLracXiwPhgtAiYhgIhAKX7KZxJOlshG3XwcUl3m7UZT%2FcnlrFtK9MJEJLPZM7HKv8DCAwQABoMNjM3NDIzMTgzODA1IgzM4leyZU4RNTxcjRQq3API5dsbi3kQKN31FwOvH2QMoagOYfzjfYonUPMvGcIufYcZPlLnhy9RPtLeLW0ywKAYhzuygPqCgwG3%2Fd7mgI2dDw6scUje79QbeJ%2FNIKcdQQ4h%2BtMhxT%2FyH9IHt%2B3Jx0Vqb%2FjJR%2FZzkdfwKooySzptS1oWLiQwbpF1iubsj0dhNEFaCoP359KSbihtFepLEP%2FCMTI8mTTmnRvkwGM9NPO76JOVxiEY6pAf%2BvrigjlR%2FYXp9bHWWWh6zSyFZuAiDFFtc6KHJMLV47wDOpRYqQ%2FEM9ieLFVsQyn4Mlx%2BZjDQgLLu2C%2FPsZ45A0OR%2FSMP5BmyQn7RbPII%2FaLrYdfaf48lqUqaHivivLNe07%2BB%2FruEkmgZwXFklrsypXKF8Vl60V3Yy8monCu1TxdRgcERaK0JzSwunFd7HUTL0y18zzgqmtwBj7eKqw6Nb9Sh9CTPxZ8ZsEHayI8Dh3nh6kltSloFKLqaYFmRSb8m9BJhm7pS%2F3lhZSIBYpk1VVc3XsDcf4D0xc3sS0hmyvcBbuhYTZZs89jg3eqlABWhUJVkTTIRcj2atnDfqL%2FQtzsObxBd15uhj5M%2FQXhYurmlyW1sNv%2FUOjmjQZpMZko%2FBh6mTDQ0n%2BXyxVSbxMMrRlS8iTCllerYBjqkAZqq0a0LMrwm6t9N9X3Gx3q%2FMkVWWcbsT1e5VAzkd2Tf5sSfzwlHo%2Fqi1nRHQkKtJaEieemUXgVwaoWcH2OAFw%2BC9hRyOjDi1K3jew5i2JyQyYDoVQ5aQHGDegLlt8nCkrQqTnoT1Fc3OisXOzjAW5e7IfZge4ehZ4PM0LMG%2FiqV%2FieRg%2F6MPjl1t%2BEmnU9z5KY2JQ8uDe2kxXArxOhsUn%2Fhc6Xv&X-Amz-Signature=8ce85ca937e46ab78e42eb12aad6f5d1ed2793e329d44a9ed36c09e4531f663f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UYKUGBEZ%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T120021Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEQaCXVzLXdlc3QtMiJHMEUCIGt1ldyfOW%2Fu0L5sI7JhufOkWQizQ8UT5bd8zIZFfxcHAiEA3Hb6X0Jfv9YjpSo2h3HslLuxy4kb%2BxZpi4pEjKoRjEUq%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDGIeKbMw8dwkZOZuAircAzgUAus0%2FSNseqBLuFVVr5t5NzqjFI0OYxTgtFIMsHuq2b5iAUV%2F62dVrLaj6QEMF1ZGqqECV8bmami38GfYGTrxJmQVKUkiQ1ZAvlBk%2B7ahPKaBgTfNoKkludsSxUfuLFwwL%2FU0sn6yFl5oj3MdSS78xtV0exCieHPnfoKjzOO%2FFhpaWD64hhJvdjx%2FFSs0T7Ulx39IF41bqq8JCPLDIYHvKe3%2FvgiY0zImmHRH6n%2BblAN3ysakJX%2BlDIxTSiQg98Q2oT%2Frk3jIQ89HD99lMcVaLAEUG9GEZler46K2aTxdEk7OZ2Ks6gDdFIwr%2BpdkcPEoYKOMPrzvODGk9ubZi7eMe98HoIpL5WCyswAK3XiRmXSMyFpllP2fbVk6GwwSrJnPvTk9N%2Bh%2BFqNUOOhwyfafVVnO823T%2FmBWPiZzanvv5ckRcaHeFQDi7kyQGymQQnTgSOR3Bwx8gyuLo9P14JWQS6XqmMLC3kuyznIuDwKGp%2B899UtXuzhbCoY7kWRLjwwLBxcIAV%2BVpkUWp7UXwqWq8bvLZaJVGHTC%2FY7fbW%2F8CDVreXfiJB6gnIWWYY7GgjbOF3XGHtaqeLRrYktiblrDO2daGmyvchXcp5E3CV8%2BxGCsylysni88TR8pMPaU6tgGOqUBpBqKPO4Uq2QPK0Ue5uTl0WlAI253bNoUEvpE4QjkeQNMS06RNP5zKb1koizC1oGIoiBTiI7qYNlLz94%2F%2F3hJOBQGdfSrDhvN%2FCeBSYLUr2%2F%2Ftmz8AI9gDPBwW7OwklHFVe91UPWTrzRoTfyKNihZM2F6F8Qpc4%2B5mRvlIEF8jvvkgFXT2gkOd2hh9hho0CyY93DMb2q6RZNb%2BZzLQqenjkMljq7N&X-Amz-Signature=373c1d93ae609d459ad7679cd51f2734436e766cc1554d71dd7f6052177a6ba6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664YRQDAHM%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T120023Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEMaCXVzLXdlc3QtMiJHMEUCIQD%2FX%2BJCxsudqhev%2F8WmQjnLKAubVJON2UK7QIeXHK%2BTfAIgPkVDKu6jhOsj0j7uNZCT7eZT1rDqtlG9rrQfFsdM6AIq%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDHA9eRytQwPFKL3ZuCrcA5oIzDpDCHQsIFtVFAzK31kpWsp1RoaamycfxcEfWslv%2BRwzU0zW%2F1qTlqePh8ZbgWdEBFSN%2BpxuiifJLJvAcUB0xINc2hZ5w1TogBpWU9qnRvpp1sWid876%2B5zUljCVAeHhHWjjAlGetr489zb13JHgO0d4mk82xT%2BRR6eIOBr%2BunMndA37xdKW92YmosKy%2BU4RvR5WN%2Fj%2Fp4dqq9go870wvBk78xOCcZxvXUMU%2Bq3%2BqkPRrL1VSa3Ja7Pv%2B6BQKQHEtH9MKE%2FIEQiE5Uaf7aBBAYnggmHE9plj%2FpIjPTxqw1PqkTFSEbLARBO3NvF8r5jmhqQBew19KWfP6z1IMi9STvZSH9M79ef2WbrGU%2FLy5YYGWLcwuLDtVD2HDfd%2Bns06mJqvGelvfGsxNLtYGTzengBzrhne69Mw6zgSlpzSXkaFcSQybGvVDkoONVNfrABeA4YCBcGVmVTI5skxDTl6u%2BUx7MU8rTArZZx%2BHvuObT4HDP6P%2BO61LXWr0YzbNJxE58ATB2Cgf1YgR0TvkdvR5J2%2FCZtKKkoQ4vxkOo0l%2Fm9p1QkJyGn7FxBU0mxv%2BkmCd6DPCC1N%2BADqPmjso2jzFvfGVCGX%2BCO2LdPPRf0sTa3k1qyqi5dadkc0MIyU6tgGOqUBufBQ9vKoz2J5MXD1ReBVzWTXgM3uZFnDG8X43ANTHbo7sPLNLCIKQfHxF172x9RRN6P%2B8%2FMYXioCOvxmPjeTw9bWsnDYjZLhGsJicYKy4BDFRkQQrHoAujiyt65NuTQUGxZ1vEa6ym51dapk1iOM8fjKpwpcYbPAZMUUX9Inx0Ma%2BUhqp3pp0rWm1uFNCgEDhK1yZ1M1YTj0k12xagGVGyZ7Kajc&X-Amz-Signature=5466e4e9d4bb95266c6a3c3d7a5ae8faf718fb6fff166f0c04c13b140e6fc8f8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
