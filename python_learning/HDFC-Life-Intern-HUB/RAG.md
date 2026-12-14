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
fetched_at: '2026-12-14T11:31:49.510Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SCUMEH2W%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T113143Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDD003IfgymB%2F78%2BERlC5DB7QVFlmVCUBLp4TeugBWw6wIhAM8jLZriMloudxgVJmZcRihYJmdQQZHWZ%2BRWnjrx4zCfKv8DCGoQABoMNjM3NDIzMTgzODA1Igydknnf%2FqmIBbL%2FGrwq3AMrhJRgA8yXU5csFVytp3adz%2FZWMo8h%2BQGrJSo6heOmgdv5enZhDz6aNsxE015WUOxzu0dL%2Fs0AZXCkoKLbQCvZvtEUKZDKYy48N41b2B1Z3eEi4RkPSkR4JQDa1SqLPxSe%2FmgzTv0ggxn08NsOw98uSdrlAONynwlGdqupjYdtdCynsb9WUxBi0hC%2Fen1JC%2FtXqSGOFm8npydx%2FlLbNlT7ik4ZNxiQUTksxev1dT0J4IY70AFqAnHSGZRmLRvFlWf5OjLLUrwpdXmUWPxB2QUKb5Pc3ma8uNy2%2BOKzTn%2FAhZ51y3NGh5zUEX%2BgzbRoeiufbk0sAFHlbadKmzy8jHlhgVrhBU7hjwhPCplZXAwxw514hOe7B89tnjcx1iSK7e6%2Fn76YdXp7Ds6mSsg3AyZll7IoZkQsmv479lzkfJqrc5vHDQ33Jc9gibta5SFN0%2FaS9WJ0pzMr9zepuxY9ttP7M%2F4YUZOuNMSKhLDkxHz1k0NL2qWeuGT%2Bb%2FTRa%2BG%2BSL5yPoxpIyROyVneyPxdQSEJ6RwtBw0kvR98nzU1SP5%2Fti1bK3T2JzsR542BKD6kLUb7lvo5DVWm3e34F81iN3QdpBj8GD%2BqRCbcVKGtP1cwPQrcsHJR3wLmYxGIcTDU%2Ff7YBjqkAaqOPjbn3%2BSJ7WdlRKfiGzdm1Ja%2FQ%2BvBZdWLAaskj7%2Bhv%2BGkU1xwtHMWnEO593jQvBKf5r8M2Rzg6CwgvgwA6Cf8hkyKdEblO%2B9RL9ypu6lD6ijgSwqD94YRXbwPIAzGdp9qDfNZOsc3lWnDQ6xJR9faVpHRjWmbjTzU6x6N0lN3k9oZeRyaAPqL5jZ1noo8DFFFugRJCfHHapN%2BkBHvqjFfNg6%2B&X-Amz-Signature=7da678b8ad2e12758fd84c9ca706037aec96d556d4eb5a23d7b2463b5e22983f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3471f22d7fc8322f&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667NNASUES%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T113143Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCICwFeaRT7FUE9%2FgMxGslwPX46Je1xa9feb6BQWnwT8eSAiEAk2R6GdloB%2FVSMBqXallvkD0LMPnScriaLKKxUzlOQM8q%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDOJeavOd0ChTseP%2FPyrcA6soipTYisWJr%2BQG8q%2FMh44M8WMg5SlEf%2FwZ3fZ5Wn0yjaYPhkSzWUC8bZXag1gxA%2BKa8U%2FWY7tvsRn%2FrknVyVHQYQewAY31Gs10UqBVyBM82Jl6NBD8ipCyHeB30D1AefDn%2B2t%2FriA3oRKMJ6XyhheDHymXDw5SCsEbJu3NFmeA%2BM5KuIPGAiDo9wzQVFX4WTgCZCsgG%2FcZvzNSlwZ7UGXoW%2BBQg3U0Mn7OYm1oWywRXfcS2Kmb2lWJCK%2Ft3CJ9hqWFhoB3pr%2BjE7BuJ%2FxqMB7ddz2CHF1iUrEAyinpdMR%2FaRlJnJF%2FO%2BjBcBWBhcmLQslPgKnEDxslQgAv3DWVxy1YLH1KcerK2jPC%2Fi%2BDV9mDKKF7yTcwfoAL%2BBUbUKo3tMGJJWszoOi1QKWVHP0b3bL0S3e2B7vKTDWPMeaVEKhhh3ssRx2WqASH1blSgTv34iTvS2fRkrdI%2By%2BrSpdu8Nxx5mwFdUz8Ht7ii7g4r3XmCr8uBzX8XbzLx5Rq5JdXejuMe5PHx5r5%2BYSJOYfELBxJPXvdrFpv0C1ZLCIOYGayNdBpHfWbeFj9PWqcYKRpVxiTQwjSpB1gjUOvHNNm6Bp%2Fs0sxQFjxzuUyv%2BeJEEUaz0YYdGiy3gwo7HXqMLb%2B%2FtgGOqUBz14HANx3qJorbi%2B%2FrVM%2FrVum7hURjZv2u1sH1SKiVnO0zPR2CgqUhwph4TsD%2FbpCqtiEUSaVsHB0%2BzooUSH5ciG55zuMPLEJJLL2XSkmXTASNc7yUCkwYrR7zhsPlunUpkRZ%2BoBq7zzXgfPSLNlvdI6znX%2BfrgWBWRauDS5qKfTARKI4z6rQwemwshhnz%2FOjPkWEhb3cxQ8T8IgmKnuUVit5yosm&X-Amz-Signature=8cc2d24f83765c170a7fc3dbfc3d301fb8761d3f7eeeba43cd84a5ba5509537d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=765f77ed9cab2a41&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VWQ7SZ4L%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T113144Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF0yNg4do1JHJVs4KIDePSSciTCANBR8NyXXh7FpagqjAiEAijgTaW2Td%2B297pZs2Rr%2BzkFaXjzoUOZaEPDkOAcR0QIq%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDKkx0yP0lY7MPeWRiircA4T9N9JFDSoDOXKXakXqzkrC4x1Gs28EsHFfJvUCQrYtRSIxollqv3i3P3wqdBLo1n9bAe0Ngih7aJWD62cdEk9CBYzj4XCOoZB5%2Fs47h70QBlAukPADYSlV0bf8y3pPRbCRu2tbaNaKlxbj1dClDXdzKStqjlmOFx9kfAtKYp42h88N6PaXjmif%2FN25T4mgxEle22YSLw5gn0dPo7LH8x2j5pZhgQW2qlJ7cqgafVZ1rdj%2Fwv9b3Tg4RKPyGFTdDv1zOwhyCtPL5nNoanQqtHN7Px2eiL72%2Fv8oLTHWr2TVgRbN4u%2FeWYYfsHzwW9IpInPOj9KAOl6aYuZote%2FQd2%2Fn23wUChxgMRUCwMJuzBsMWf2opX6itej6bjPperfUMR%2BJFOWeYqXoejjmyDYO47HevAFfJcrvcM30x08GEGzeM75o1YSKLKld6kDSDG%2Fmt93SuO4dlow9wigoBUXyHtW5mSIAbu1SDyrs8QBaAtGQ9AbBqWk0UC%2Fi5C206dpLAGe4sEAC1o46KbppG673pPjh%2F%2FkV6hsMUWHTGjpeJbnBEnM3p4sK%2BGkYgCf9oMrBG2j%2F6WxCw9sB99U0FarqoSgvWiUsz7U413rJnL0b0t6faoG6kcq3oO85Lw7SMLv%2F%2FtgGOqUBU8Tymg81b%2F2W6A5ioGPZeH6fHQr0M1JyOC5b9XcpxkvomUqE%2FcDq30zp1W5%2BEzWG%2FdahZ59XiuerhP67F%2Bh86ZelIgISjK1YQUJDxBqw9YbZdCzmVoMQdImSoO4PKFq2X8HKpDk%2BdzXUm28Ic%2BL3NT%2F9WjumJ1dyF2MSw1dwGeyKWzbolCOSnj43ZAspRHMcr7LSNDFwZbmEwCcyCMTYhENrzVG5&X-Amz-Signature=9b7a5c430ceb7a3ac9f3fade9f2fd27ab9c0d01d520842c88744e5a1bb6659e3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=670e32fb3a3363d1&x-notion-source=api)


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
