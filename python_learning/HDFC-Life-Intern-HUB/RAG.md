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
fetched_at: '2026-12-25T03:50:49.833Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663CQX5DH2%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T035046Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDlhPbf5xQ1NWE7CtZgzFiWdKz7dG956FHZK%2FV8TeKwKwIhAJMWDd8oQUtDbDsUh1N7LE6PFDgxyJBa83cMOiOTM1sSKo4ECGcQABoMNjM3NDIzMTgzODA1Igwn3qiHOH%2FQI1SzyHUq6wPMHIwue2tX0kddP8y3IiZSDQk%2BwHaX0am97cVXk15qqpqP85f1kZS3gTS6TTTdE7ne6ANHvQVq2qharQsQh6ToyHX6VF%2FaScSNe05vrt8%2BgldyOSKgiaOdjgnN14P4LwYIFbmnr9GX%2FI2V91SV3BFMQ1oxHRlwylW9X04LS9hq6D2s4Zxr7%2BV9yEpFgiQLGrLgklzuyrHGSGCNFntJ7bShW0plSMoVwHpIsYF8xs7eaJ2LpHufI515OIOt%2BmEiJEjWW1qz1Sgtqx4sipoLFGYuQdLoAgUB3juF7OxvlkElw%2BgaUTK0XUAIf9eHEVAchRG9mf%2BJYL6bzq6AXHffmeIhz%2BDvXU%2BWyi8TSJNbWtcaA9j2N9EPvSLfu9Pmd4DnYCZX9q0jOqWne2RYa1c3zUaKcAkXUHSqr%2FZWkDWgymnscGdxp0PcRKz6u51w%2B1MzTUYhCUUbcv8lPMN5zc2c8%2BI6P2qXJqsoykqCyknyvJE2CeMqHL%2BBMlCYgvTbASQVTFmhH5xJbSVCaoTV30aM168j%2FfXpQ2SXkybKXx46MBYk%2BJf8BSx3HCvJ5ueRZRpu9Qi17%2FszeQ4Mn64vhRsfApky4eAuYFgcoM870z%2FpKFbJYE5riYCKJmHwbmLXffeHq%2B0UsjtkEghNsl1uyTCaubbZBjqVAfEKy9u%2F0eua4hOq57A4PFLy7IPr3q7k8Xgl6e1TVUTIJudsV9AILGHbdgBOKjTSYg0MZQTqX%2F3bdnYgpP4uDF5FSFoxhA1uFZ8q3p8MvVuUehRYjGy%2FbIAKGJ2JZQQxzasK%2BaM4bKI5OhHtte7pjBjyOxj3z5hej6hdODO4lpIKSvn%2Bjz%2FlPLR%2BNTw%2Bevwe%2FKTOsBlI&X-Amz-Signature=b4e183b599fce24e242714a72cf06d605705dc940f0b758e5ad05c8dacdef35c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ae5f033a821405c5&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665F54YGTW%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T035045Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGnUsYkPcKXG8B9dUp%2FzfvC1aJ8MYgLrx0%2BUiaNAy9uqAiEAsO2QPwAI5EFnE0jlwvzdRasvhiF701VqEqKqGFvCN8EqjgQIZxAAGgw2Mzc0MjMxODM4MDUiDPx9koaFVJQPZagIPirrAy1fE68vLtyk8W8c9X00M%2BPgg2DmCSXcIk6tLWWNuz00Fey27B7ZQJdc4Xmvcuf%2FBpTb0js8h3KINyCyf43W%2FR0VlD0CGlgo2r%2Be4ecUg2u1Cehv4%2F9P9QIS2QAKsdNnSHKDyyhKZMnlamOm4pQGc6ecrwavZRqQxSl8zhsxAbO7J2WpXnuVkosfgge0GcMgkBxmQiYRRQV%2FGK460P19wqZwvHE1wzLnJX607t2pRxyI0ZEcqa1wJnweFQS1iXcFpIqYEM0CiYvLHLQJ%2B5wakm6sCHwhHrb%2BTyVub3l%2F4bOlLrtoHHw%2F1SG%2Bj4uqPAPwQaNmpFLVFJPfZnJUGqWnm4vN0OWgjFICDo8jiYGYqsTBwGtAzr0jQamd%2FihdtUSCRs%2FyfemnsFcQTpsh5%2BtY45E32YiCAqOI1p%2BHKNMTmAs%2FwNc%2FhzZw3kUSg1mer7xjm5gYaklLPIlnS7QjolnAuWPjMMykMGkFIyODmFMLO%2FL1aIUj4kdJOPQVgtmPEqw%2Fft68HAIIhPkR8Mlc%2BA8eGHCKuMJILvJ0FElBQ8ujP%2F1qbBUgu4mvgeGJ5q2PkeSiCFpfB1oGnC33UMoSvI00NrfhPjUysp5JWdykV80CtI4FPNXfvxbLwQgxPnx0mEGzmjkos6CxzSp6UScHMKy4ttkGOpYBY85Vf4FNRS%2FUTw46D1gvh3YGLqsUjzfXgt6%2F3A0f0GdSv7EPqiBHq7xZKBkbATMRMGIHFmf32Lst0NHLfqYGrsosNILUxmtsDPvRPXrl3RkLMIC3nBVhT6yhaWbyFmn2lkoxZN74syOOSWt1zBuFkA9y0nGoUHJEqrPf2sP7tDjm2Bh%2Fk5aby2AHnQ89pnfOF8a%2Fb7VC&X-Amz-Signature=93afe38371165b4810e6deea9b5285cbd21cb2181af91703c2fcce92d11e2df2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3b1a6b5137497e50&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662S3BP5SH%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T035047Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBQRQISKM57MICkQdhSwD%2F6%2BCrBQOrPPZTzbAq%2BJbjLMAiA%2FQHfvwL1lH80xBtZa17tKDvD7pgnR9BbOUqPMVmNv0iqOBAhnEAAaDDYzNzQyMzE4MzgwNSIMSrBd3crrY3N2Z1vhKusDUMJkmFmvOhtZsjaAqRluzzWEf%2FRn6864J7%2Bpfm9S%2FwtwoiIafFMKQeyWihx6ZbIB57xU8%2B3R85peAbn4BTuLXLJ0ZgI8Fm5wrc3oIzK%2BRCsmQl5mcW2RpsyVqTLp7GZsShKk0PNpKKS%2BogxUnU0xVCY9lyy49Xo8KBikyC2p6Qp89%2Be7QQh9I30NVIUz6aK9Sy3dGO1vDJujDyJtWI8MPDiL8RThLEMAAsMLvVPVs%2BuEuNJ%2B0fxRx3jGLLSOPwCDMDlYhHxH%2FsEkeNJRZ3NtTw3p90f1dsCMhHAul%2BdX758y7z4x4XmX7nNUApLc%2FmiW5BngFCuUgVG1zyskfJFnRejXU5bHQDHCgN5JT9FUYqyIVsxhQ%2BR0uR2%2B9Mtea68S9%2FMqcVQ14lz43zFu3FyrRveoj9aQ%2BEiu6IZsXzk3FXWBRkGqffCH2ExcTbRrIkhadlHsmDaTZynEJXRFMwyfKW4XWTLvOcsDBcxfRAjK2Psk7NdyXY6LYtBU0mbipj88MfiDXrjMC%2Bi%2BzpLJ16KtoRwRjBtGaPZcnwhO5W6CuO8h7R8MNJ8XCkP5ZWiKEA7W3VfKGNV7nn1xymKGBI%2Fr18zvs6yRv5CkB76E8952y0w6kvVDbhqj3BzUrCFYKpaYhcIpie36AUxmkFwwnrm22QY6lwESkk0EPmiVKbG5ddnSNt3HfyTp6T7%2FeN5gDXcmlVO5d1mex9xEol67e6RrU1lVdQAiipRoUkaidBlKF484l%2FXpSG48QNL5QKw6blw7eEL8XVJlqmARpnwejG19gxzQWjArVBo8hZatjd1Yz1vJwUoA460CfQTSU8Et%2Be%2FmOY9wfg82CyZeVsNlK0%2FgHhugWOLFbRFk3oRB&X-Amz-Signature=e70cd4e00fd313aa8208e9bbe57bb3145696cd98c49a510a8df6916f326355d0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c95ad78a02a2f4e6&x-notion-source=api)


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
