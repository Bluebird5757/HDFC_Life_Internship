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
fetched_at: '2026-12-27T03:23:45.014Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46674FD27MM%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032341Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIDmwA1sytQyu365OsuMFsuoZh%2Bitapw3oxvBjZOOT9B8AiEA9Hwbwp4SoV0jqrXimG182Ku5tt8NHlMCQ3XxZJzlM3sqlwQIm%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDOV8Jn6zKZUlZqoBLCrrAxExMAztZVc23jxqp%2BZZjZk9NyVwCu0wU1eLXsbj4acfbKoRJy1Srh18i5zYFqrI801sp9%2Bk6P6SR6zcQj4VnfKEx0Ruvikt5xti67BozkooEgYy3m9qTUOZ2k7eeCvbRohXCEjUmS6uork0mbUDA1qz8MyzsLIM5%2FhLOmxnrgFSMDfc5%2FPuTB7%2B1XFZrNjsivb4Qj0F56tT7FVZAQBbNOn%2BJsxkDGvFsdhoPhhuCSK%2Fg4%2FfR3%2BEAiqkhAMAoUjXHad6ACsHhrd77Azazz7TpJL78SGbgbHYEQej7QePurT%2Fa7I6DJyWpi76rA%2Bym8bfui1CmbmUCuwjTv%2BJ6wGRa7aGn236gC1X4AT0tJsEbSsYAoFSgy0%2Fq5l1N30mvtsiHyzQ96OW107rijG7c7%2FSeBMVpAIZCQ53XDp6cylH3S4PNidkxh9xdxS9WDS5eW37y8R2WYE9%2FEh6ZM2W1LGm0oJRmJs1ceWvtFQ0fTnwTap0I%2FdeUXZuMGoWaE2LphmdWVUglZFioFD8YBNt2Boev%2BNTQUXgjH4v%2Fkc7g8VfKe8kDN1cg4elihbr7ihL0SaRa1JWykIQ7AwfCEG8bcCrRvEtA4TBSSS3iDqmjCjmTcUUhjNUUL7ClGezpZgpN5PobB%2BxlRw7WDMuawVRMN%2FowdkGOpYB2hC9sxK9WhKRFPL5GxOSn7KsJawuQR7QEGwY7HTExGsOA6s8PF9qM30XOUYGFeLqjffWidQule3IPMm1jeYwdaXxFg7oTWcwVS%2B0hEoEqKOeJdkX3TpFKEitA07EHbSldbt1M8UfbssigQ4wBVj77zPd8hkFDCxHOoZbv4Vdcw2za78llPxv8Tg6TbEVMQagOSDAWSe8&X-Amz-Signature=752b2550d3f30aa1179be2f6fbcfbaa4f3f8aafe722f01a38c84d7e464e477fc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=decffc572239b28f&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VTZ2LPHT%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032341Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDppC1zQLIIJrytl0Z3zhggXm9WPTHST96r8AEzHcvVegIgLAd5a5NReKKRzkLq9J4R8hZfbtehAa3h0xH2ITzWMZQqlwQIm%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDOw5Tkc8tU9T3MVmgCrrA50mHvJG2wSsiavUW%2BeuEwbr9ClBwV10lTUrjYeq1YjP27ifm4Z%2FSeu7LSZyTEy9Q3r%2BBWaoICV4RqPnodLCjao2GPKrfVznFdvPDY8C2bskKcRN4A%2F0qLY3GwF0nI9CL8KDbWQYXLXO36a886Tj%2FLu95C4GKz6UVaN2s4CKiBychqahQhTUsxUTQz9uAthzlJMyzT3p46eo15OB3hIryHJVGME4clYDZEsrc7LAG8ReWmY%2BPwIy3CcyNPGvxyIFaPkjcSQwJnRarL2vVfnctjievbDTHStuXO3ZxOqxCLO%2F4Xk4dhUR%2Bio8vOV5ZpQIMruvVZjumJb6TVORi%2BUmDe2fMyyc6Q%2FMMPlpwUH2WjLJvd6rq7pSBOlMavb29hk6lrK1SNGceMiXUz5ZPRR2Zjd%2Fkl6%2BRQonD87ZlUMlBBqnkbyOUfHDZICUoHQ%2FuX6iIWpJx20a0udrUVjujDhJtXZXRnNvpkM2KFIYDxAuSj7qDRt6%2F604Onskefcy7IiZDQFEDw607y07ArYRvNwHiIsEU3XU6TRaSKZhiVo1IlyQ5fxckK1b4%2BE%2Bc%2BQC6bdf6ZKGiJlg6s%2BGJ4YyA4uHZg5Iv1Ia1CLHnxAVgzNMHCSCAJXQ66yN2XDxgPfZ0SvUXr%2BtPXxkZ%2Fqp5e4CML%2FtwdkGOpYBAYUDZxcQQx%2F6Kbi0gYumYDAPkSvYhj9yRnt75Y%2FdJvWzLjWBTLFSFJM%2BDkWDvye9pj%2Fl1BZjgN5ev2VUC3QzcooRBsBT%2BE8vPXSRUf0sDoWHYj5gB0eCeCKViVOY0rKllAOfGYa1kSk5AcPyy%2BGtkn2ITAuP3S%2BafM%2FY%2Basj4CELrjJKRobes%2F7HgZPxeND7QsuM4nCh&X-Amz-Signature=10fe9f72bf0030c75b3070c5cafae431dde02eb18d47fcb79617eaacb33ec5d0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=36b792088c8b562e&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WUKO72ZP%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032342Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICrwr64eQBRFufOvwLMC4dU3idadcyy1UDxZ%2BVH%2BDW0ZAiB07rZupJMhkXfhk60Lx%2FCX7tFoYTcVNI2TDKf93n%2B0FiqXBAia%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM9zRG7KZ64WJFmvJeKusDCxGD%2BtrXgpBUEiTbF01Wx7ME3qcUE5jw97jB507mIla2OWDGeiAyOHlEnRhfg7zh9ldHy8hrKMrcadpkzZbuo5K%2Fe8rJHan3lK6B3Ggzp7fs3L0ZrhrbcBh88Se4ayS9rPKEik4RdcbRLZ9b7WUw5%2Fekf6FNovC5Y0ShON3PmGrnmY4VfBiuAuEjnj%2BY2kbqAQOgnB4poVq3f4UU70aUEsqvZP3TdorgytjsfZZi33E9tEWp4pi1QckL5ozZP%2FnIw7glESwq3YoNNZQ8eMv%2FPUw2s%2F2hZMSZr4swJFPrC8ksWl2JoeK8xptMNm0gVlSfYm5Y9kh%2BKo37%2BM%2BnB62e%2BFH9mzjRjTp4ueLQSlneBn1nKkn1V7XgMEd9g23PHHKTu7PrthhihBxkbG9JTNY9WWtt2uaTIMgi9cDyszcyGat5YvORuuPyL5jWtLExaLEjYLvFJFAP8pfk1wHMiYoGXuIGMtEkw1iLPNfccIKmaK1VK2l36%2BNc%2Bpg1C1ZueqkgfpCXCUdGNyiRGnH%2BQI4oSUAIHDFxrDRm0WhnxBmG3R2CZtXRy1o48lGKE1B0x0F%2FFd0JWm2brlS9i%2F54yfRnnbNNfdTwTwwrmXDuAEs9uWwEtFRn1GfRE%2F%2BwYJ%2BJTEWfH54rn6DlA7e%2BhuMwqNzB2QY6lwEoQ0V6QJkSe11GrEVixuapH5SvKNgyI1rCIe4H8Cvdvcv1w9ZFT%2BL8nqDyN0R%2BBCHDswYWGhd5KftebRFpNxvUFcsCyZbblOy2dvFIAQD3rOL5KI6GE3uDL2XAh0Svi14rTKah6ScEM3uHg61REezefzWAEsV6z%2F2uR%2BABCx13uc4CwKS7laqPi3E6dylc01KetKXt2RiG&X-Amz-Signature=4f0eb8f186232e087cd440f3d34627b9ce98d2a585b90e4b288f4df96b78b456&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8dbbb7a3c6edc329&x-notion-source=api)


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
