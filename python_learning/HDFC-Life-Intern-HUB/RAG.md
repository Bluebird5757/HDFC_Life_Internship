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
fetched_at: '2026-12-31T04:18:21.192Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663UX6RFEQ%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041817Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJIMEYCIQD3Uax7yykLJV4mdp7G5qq7z5ccdJcKD8iL6Nj1hwfd1AIhANsOwY7ntUtAPf5QnpppyyzguF3CIYdcoXyywGVxVcJ4KpcECPj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzRYQtCFU8SEJfJhGIq6wOoR%2BFABvepzbTqU5Adf9sgwEdZ7I9ZbY9CGA3MPZmWgjfIIHoWjzrMMh6L%2F29qPKFSXT2uGHxZXzouRlFsEBN54yCjtlu%2FC1uakW74jw01iZnt4YueBDtiyBYe6chpXYIS4E08OZZiaGqz7Bwg7PIU1nZSlZY3jSFAamFedm0qWYjI3CBEg45keNQH%2Fz63Nix2zsON5BIzsdVtTU01671wbsTKVUwj5xzioFDv7ChLol3NexlXOqXCVC40yTPkuH1M%2FH9HJZWo74w0kxK0EvtJrgcXTweclI1aK9sedIjOMIvy48Z014OZhfmsHyvYkn%2FRhLRuTYy3o83HH9OjLItD8SH%2FrZElrNdPnORKxw2B%2BGUSYX1SiDnESZy%2BIbnX5J79ojLQPgx0JvDL6czAfIM%2Fm66X%2FyRHX4uuL3lLXhep4MdvgwhRdSssgd3UwsspI9%2Ff0RWLautXuGzcbwvMKHeyWaoaI9YzynCFNZX34LTl4qjS0rUtDLRCtxL9qviVjkfroOop53byyrvwNgu%2F4lQ8n2q0BGXoAIjtCpN9G8E48xoujVZ%2BtSA7orauPCxltaGhFjr%2BzUXsX7h%2F89HID8O2PGe6PeuB%2BUWvLqmKF7Kj%2FebtXLalXBbHFM4hHVQWKr4TMvLUHRpS2HnxrTCooNbZBjqVAd8BACdBLjb5CzLCgxX8yVIuMtdwTC9%2FBBJftox65x7KdWjuuE9y5fI1M%2FIiKN9t6tmiunVzzeVioC%2B7Pk0wRO879Om0%2FG9FIqynL4PFXI0cQRxvoCdX4lscB0i%2B7R%2Be3iV4LClYaIbfAk%2FO3%2BlMYkuTDy7Q9hE0%2FpeIAnB5h79AzUb4MX3nilBX1umjsl85aVFMveqw&X-Amz-Signature=4e3ccf8ab54e5e57a8cee41cf7bf233c884347075f9f651f5f6b8af40a8d84df&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=19a15901928f868b&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662PVU2O77%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041816Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJHMEUCIQDixkgYOgzJVN7bJSQP3DN%2F9gbo451scGLn79xaHhGBGwIgA474SZEtLK4sE6PAx3S84XPPVX84v2yGngWXK4uwolMqlwQI%2BP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDOpdgrYxn%2Fwc9%2BiAfSrrA2kdB7bPWX8PEJAs8jVlGXszEpcidFhuUwDKn8IJs%2FEXHQoEBxLfVGgeHXwa7sI%2BqimcK%2BMKYnvLxO3xiX2UC5FXIA59btRP%2BDq9FUsemtFuA1cEpBQxsgxsD2j9OwY7orA%2B5OWdSTdilB9rSoJVYRNmH%2FKDZ6iQPTpZoFKeaTB%2Bp%2FwlbvB5JPeam4O4lfXjz6klT71g2jOMVea4f122eFuH5qorlCmdlmgiVmj9MINc2pfkaLTUWSaghP8ewAe%2BjkiyNmZe%2BINNjqtPiQXWk6AuF4SdmqxWQKe%2B0tnfBFZ%2B9Zyy4MJPWekRK2AwVSYdsYRomVoWnx2ockrVLsEgsqspmtq0qGDi1JRW5cnNRVmfKja%2B9SPw6gKQLjuOheO431lOJNSzRFyInR4Wuj1KZ%2BW4vGFxTtdTGJ9vk4nYovjK0bx4zCSe4bx3HDp9jZdHFTgCqCMJQI0YGWBs%2BGQ2oUIUzm%2Fn4fEs4aZrMkkGYjRQ7sdu24I7wfpqZAT%2Bi3pXLUsQa8nDcExOXAjOrxuN5UqHn65rijpFNFvFWpcf6sAr2i3uHoMKIZPTMOYwytc7hWohb%2FiUMpK5AZjTamrEIXD%2BuFcr2FggG6j39v1NKbzns4G6NDcMj1nz9irqWCqoXlETo7kf1vsburQRMP2o1tkGOpYByYvzBHjNcN8Dyg3mU2qsY54UH0vm9AZrO10diQz6QHC6rIGAo0%2FQirrkY4n8rF6HmZPmWqCHdHt%2BfFw7SFZo2B54O8NH7H6dU0jph6LEjQTyNfdiAyMjzCSNN4v7RfVF1e5ahxb8HueTE2MkrJ7md%2B8zekPo6a1sJwAFE%2FiChiZH%2FJuM1uFdXndI9aEKPjHHdMI4eKXR&X-Amz-Signature=da55cece296275b1e16c67f0b1368c573e75a4e7106d28b89bd40a981d465fee&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=39ac3b021e71d16c&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665GTMGV2Y%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041817Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQC6d8UY15E3G7FpD%2BGmXk52stbAz2Pgtk12lFf64lBd%2FQIgLwQUGwkbP%2FVYRzfrJXMpAXyaxcuEL7NTXxFggl6%2BMZgqlwQI%2BP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLrKiNXhayTMwRTZECrrA1UmiJ4qpkHHfuVv%2Bi30%2BfHBdDGennlAapqkpL03VtgAEHWdNsUYgq%2BQxlch1LhtlUC2sk53YJmYqcnlLpSPHQrMfYSLxDUrD0zvSxP4ybTnRACRGGCpAtFAkQmgAK4lnVfhAfMLZZZIzkNzf8cqUAQiWp7F904gZtCwTSpifu9BJRWP6RcSL2jRTDcnFyRyrwoppOMMyRjZTgaWcQoKrk0F4fIE3NAd338JQTXQyk98bc5j4ny0RvszlYjbTb3LyaiDa8nnOsYymlBc1zLg0FFXxy4%2F6Zhs16gdY9qiJaKt8dNGDy65toY5KTReT7jdgB53bEumXM7wXwx6NOPfuCfZ3%2BLkLezVkw06yp6pl8qHATeiPZxun3CeVJ1EwEgaQ%2BMu9buZWKHb2ntF%2BTIqrSgBOEJHG%2FrSUR4EQUpKQ66ILOs9LYmWHkFZ7SFtPw5vnXblA0cQRqruJXKylghQOCtbjsXlSbNyxTwKxGFnPcVCmem2EjDaBsQ8aRDy4iFqKYgywxwoi5JjwVYyrUnl1Bz80PlgOyCvwSu%2F4aE0ZazRNq9dI6D7%2Fwc5OkMtG60Uf6YnqHyU3crNCEhVZaTnygcbQMYyAOB6%2FhLlp4%2BoYnba7IfMuh4mav6Y4I%2FPNNA0NZZW42k9ji9Y839pMKig1tkGOpYBathJi3ZK2qPSNAs2R%2FVXWRUi3vGI%2F8omF8KIryqq6s8x5T4y9Gm9VnwiUrY90%2Fwz8BT9LTfYWN1ZZEkrAVlVNfgKkoApgFzSUxax%2Fg7tCCLXleoBE7q3O4ymivuLGUzt8uvZm%2BgoQWJdArjnMXJN17JZQloAhJQdJ%2FPOmZhx4elzFXZJhpRltaAKdzIspSAs3mEFBkL4&X-Amz-Signature=a1eafd51c8161a6815670e78d04c1e1edf2e1a97dd76631725d39c3d2d560588&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a68df2282b4179c0&x-notion-source=api)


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
