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
fetched_at: '2026-12-11T12:47:06.229Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665K74E5TM%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T124700Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLXdlc3QtMiJHMEUCIQCznIomen6pDEhBzfVe%2FE3Y06QydTsuoREyg4z2fyCt1wIgVlBLi%2Fb4okck9F1yp%2F6mHcqttiSTc5nU4ArAN9vy%2BMIq%2FwMIJhAAGgw2Mzc0MjMxODM4MDUiDN1qQ0%2FNAH5cmDtZCSrcA7JV25SSSkCV4xn22o4CNhiBIiSm%2FJbuDvl3f37ri0ZfPznXBe4Z4LB4zuIplWKEmtWGQOIuIGo24O9c2bHWG4X%2FJym26fQVqfMkTBwKw5HA7tX58l6LREhDaK5oahUvdSJl5xOOBXcENQZKlNmO%2FKojANGQUQf1mh67nBV0yNtKUZitAsTq0i2CF%2BsJlB%2FKY1Ppl7jcHLeN%2FvckMAXqeVD1paq77deYaFfXuZAuOb2omnXWh8Q4Q22zaYWleIr9EKQ6c4MHM6XS4QOy06x7E1g8a%2B6jY4jYpdm6Fgci31CiFc2zhnzOKtf2iPZJvFUT6BPtVa%2FrqjpNlltfYeSqdPoZH3EnJmYlcDMq%2Fr6K%2BC0HhGP8VxCLDDgw4cpFwfHN6f14LhjkR5zCKyI020uts6QQQtq89HeLaHoE%2BaCTpzn6XtO4WFjAlIOCPcLkiomazcMtCEwJgezMSYDtIuy0O1cMuHBpw52gf2eGi1JJoJZkj61H6FedBQ6GluLQj1QB4aXuZ1cwO7NNUwuK5%2BB3W5d1hVOFbVCawwYUf7gu3mHqKwwjdc06YQ7I65lfP9tiQAVjnzWNK6Zi6aP8%2FJASl3w4sMNrtB%2BfnJFslOhUm7KwPf039odHhD5ZbPzTMJXh79gGOqUBIrCAJyBNFxs1kR%2B%2FLAYyKt9KYkjcPkzFmBuWjh9fut9jbcla8j0qFoiVPdbI%2BaPHlp2NxUwgY6knVKZsfDeTSHEOMwCgkonQbBSETKP4sXprw%2FWwQE2QFZSUd%2B%2FYe5P2KNI28LDpLXcgUI0tHvDlkX5eXWTed3lbPtSIY6ZS8sp7Bz4KtVjQ0KUjBryW49IC%2Fwn42735Fhy3HGA5yJa3kyvbqr7I&X-Amz-Signature=3f98a46b5a5d727ff11bded3225c1ea0ea6a86487bf9003f658ed0e9531c4457&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2cddf6ea0b9f2a02&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZAKO5MJK%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T124659Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJHMEUCIQCFpLpit%2BsLH8MksJe0Cm68tbzjBcmyBCOJjrY3QfaqXQIgNqs7ylSdYkRaMcQzT3dqjulXwqjbH0V%2BVPqg%2Fe1XVggq%2FwMIJBAAGgw2Mzc0MjMxODM4MDUiDJ4vWuIBhiHWD6FMPSrcA4t6R9ILiOapPIFcswQ4JwZlFpprwuHpGEfDaU5xRsTiiUnHH4Dw4dQHae%2BMwsEhtgt%2FHqOmvqziBmW3Gu3H%2Bu1NW6bB6rYhWtWllFOYM09dAXQqfxcXAYUg1RrZ5pSx5GFukdpA0twWEnGvtMkeiPDQvTWUFmbiTDM1qFGyeSNdh1%2Fz3MWo6NO2cHBF1ooMDnB6FC8R%2BnJo1xJfoUihe4gCAKUx3sVj3Nh5qCssroACdNnW5sqoC3xLl5Iup1TnVD9Rm%2FyA%2BzlPpLX4wq7opzywLR7ulohx9tcb66Vf%2BLdZE1lFc8w7YaYMvGSfFJ7XhK6Rh7nlNwlkG3hYQ44fgyO1tVQa%2Fvaa4%2BGbnVjBVi2NsNwZQTQinIUMQGX8Jnlg%2BvtiauaQChxGx1aB9ZWa2ZDl%2FshmKBg%2BfexDjUG62Uh%2B048h91RJ4GR3Un71xL2dZmnRv07mHqI%2FgiTsmk8vpnEknFa4BxtFOSHnXD6sops5pNASSpaJ6nQ8aZA79FwvELGwg6Ir18dLVzYHCDW5MU3Uh23g7yDTbH4JCEVnbsu7dGnKCAjnw04f7ZNelZ7SWNVR6D%2BGsQXZtdPJFxktEdqhE1xEWqiMityUbzRWt3Sx5TpR4owzLXr%2BpfG4ML2s79gGOqUB3ZytIJiEyOH4Z0vXWaQGrqmh6MX6OxcUuvd3mbiFO8F8EPKWc7z7jDZhSscmupvfHb7RFh%2B4vzKYasfpAvHVtTWAqxxK%2FoUKwUU7tDIeTCv56VpVM0XX5UvtS8XvP08xUQF6mLV2vDjsOItwJ56LTRmLSSp5Uuiw7Sll7%2BNPZ5sD5CpHfkMjNrhFWgioCKV%2Bbu8d4GcatnPreq4uDXAjI8GK2QLq&X-Amz-Signature=bb15401bceb9853b4c620412fffc2978d06672b5d54b6e6ed4d4e7219cd4e788&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3d3c0034c9a272a4&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665K3MMIKJ%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T124701Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEF0aCXVzLXdlc3QtMiJHMEUCID12eeJL2YGMvkYgLWDq9m3O7O4v7j5aVdkbSQara15OAiEAhOFRX%2Fd%2FZ85SrdkFqvO%2FHN4rhtI4AynLsUTxYixILkoq%2FwMIJRAAGgw2Mzc0MjMxODM4MDUiDCSFfW5Ah9lfg4XXXyrcA7mXzojZw8JL%2Fbee1%2Fqt6cv5QgojgXjWhUGX0Bo1k0A37QpWME6ECIXl%2FOxSo2T90O5JqBgc9UBdgzOsjktr5g999alpx1eZFSk3yFJUvyYzDXqzhHd42NveQxhZcr1b7gyH%2BB4%2F%2ByP0cJNWvt%2F%2FIqovsN5CdiPsNapPgpTo%2FEOI%2BOXjl28%2FN1H%2BezWCfnHHBvWfvs9EB1q%2BQCOhn3Bze5MNmDmmP7Sq2cKauxMRybjOQR2OveVrQuTqAqSoBp7UFPzju%2B2eKwBYpGV%2BRqm2WyT0CnKBDfGosbP%2FkLtrNWOakjG8iQmq4uMVLygJtPCN6wyg5aDvswLFBYN8n1ksyQCII1JXGlwKAIYk0u4OUY9kkmgcMGAVw%2FR%2FloEC6YSrBHU3XoxRCIKZmbgIaQ3KPu35TsM13U7ai37vmuOYxl3yt2ZvHV8VhEQQMGWUyVwuYCdZyHkjjuFCUQ7RiIUseubZeedXcz5zDs4hzpFZ0JfbTZQPEfjpFXP3SOv%2BdlTAw2xX4h%2F1r9HlbLfhz41Tgyn%2B39PLNjsD1DcDmwCkedNprWNTgj35hz%2Bu13e7o6YnVScTiM647dNf3AWXdpAkJUhL610FTK2h3rxa6TEaBeKLemsjdm3vJ3%2FjBEG8MI%2Fg79gGOqUB8bxm6zSsd8OPSpgE4MVBfQrLjEVekISSx%2FLij3RggJHGb6NCKx2Lx37JkFrh9Tb4cDHMwD3iWL9y9FDLLeKCz4dKXRW6afQJB5XhnsJQqFueSZddA57WmrqtJ04EKFFOR6H8KRmuSrL38vi5ZjZViSGWoFNPwH9feHg1AGTSY3RKJTJK7eoP04n7g2BvuI14Cj%2FpvVaqf4XeUopbINTQVmQp3nGh&X-Amz-Signature=7fbef78b60c1e780b78077bea71bf6b3482e0e25a852894621eba036c9df7309&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f8ff190c6faa426a&x-notion-source=api)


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
