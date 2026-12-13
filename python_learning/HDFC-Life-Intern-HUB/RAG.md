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
fetched_at: '2026-12-13T10:45:33.531Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46652EPTNQG%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T104529Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDslNSKlxgXBv9LcqpD%2FiPr%2BQp%2FjReiur47w29g41CA6wIhALPXdWf7nhLMBSjFZlUvNV8oQuw8vX5W9ogEkcig36VnKv8DCE8QABoMNjM3NDIzMTgzODA1Igz0NRvrorRzoXT6%2BRcq3ANz0ytuXDbbw8XrkJgPU05CcsRUcSIm86QEfFDuehU8CfyoadT3ozcaYVjXBevKB0nH9eRnsnhPga0aAu2BP%2BTz7trzWzAbA%2FEjDI4UeAxxwh%2FUS4yJwycCgZ754j2K5ktnrDo37udpNmsRJOVbQbKQWp1AaDG1%2FibaoOVACidjdQFijcFdZMxZfilmjqH2vjuvmEwylklTgvVuZIseq67gYAc6%2Fvk01HboHOROBZ1T4LV4JbET8puXxr6IIHhli9oDURZXjK0lA7xo3c95frUV10n8BgTFvh9pvArTvuBZV%2FmgC%2FvD0sZvKy9H3hK6zBn5YCxrU%2F4TJeUIG%2BIaqrE3UgSWhhdWRzSX9wp0xSWVaBD2BVTZ%2B%2FryXleDDMryX5Ua2Ycjcrvlif8aAr8HeuEvvwWxyOQ%2Fn%2FXnU5eK0nrOKYfisleBKGL7Hbsnf966AivA6BVXal1P%2F3ibZZIC2nDSPTJlVQpizsQ1qs6wVZvCJjG8jUMM77wuOY66SQs%2F1jOrQmL1LQ1otFlAqAU6%2FrocxPmP2f5cVS%2FrhHXkk1HealgClbRTPfqQB6EHPWCQNn4pJMwFKVS328GSDuhlV090uffEUFFJy%2BL3bh8R0AICXk6SET1RLxB7LenDUjDjhPnYBjqkAen0knnnCjLE6kJFSW19WgmnOB3hPkN0LBWI4xR86WX5803sVNulTNK%2BF1zTW0dOFs%2Bo0X0fU5Jmxjq%2BQchHgfqX7nT10cDfVL8Br6emx%2BD08nCt3UznFHL2dmgVtmKxWtE%2BJnEqEu%2FyOYd2uaSX4T21zuobAU9q%2Bdo47AvX4rvmB7AFbb%2B2xurGw2RS3mkz5c6W5quSHPAyKRtxLBZh%2B3x8thwB&X-Amz-Signature=a8c9a50c2c4f24afd32734806f3d331605d09b6f3da80920df12db90cae3d2d7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=19d16f45d67e108c&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665JS73BGG%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T104528Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIFkj9902ib8MkepVJcFZyIWbXAs3ySy3Jzc6YDtgdg%2BDAiBO9e1NGtBL2OLENECN%2FUjhtzjineh7slBc0Tmtlel9yCr%2FAwhPEAAaDDYzNzQyMzE4MzgwNSIMWiN3Wrt0sRfl%2F33yKtwDQfrmERpZGqGlK%2FnzYlNYfyYDGhRNaZBNruyyhstzBZSv4wXIOhg%2FFS7%2Bi38GZ14M2M%2FeEey1tM3I0QTuaYQ42C2NVC8kifHy%2FEaAkicz7eOChmjAdP0BmFAVuaCF2QNBdDhgAFddpFAg3u%2BUc8ubqmZj1wD0gxmUR%2BMo4VJqGgc4z6V%2Fk08vl0Aoo9ABcT5hN%2FxOjzDDvYw6iAsQlr%2F8bki21XI%2BcF7BDYbZ%2BY4GPAC%2BPrr%2FbKoujx3pmJU0s%2FS%2FNp8iwSZwyBsUl9GlGQUThJFeTWa1hY%2F4aTMMdC1E0f4kM4RABYk7ULPW5NNZpn%2B4ZOB%2FDhDd%2FdzCvHNB8RKQOZuhvEc%2FSUBAcqQK4rdzI2dsurNF%2BcqFBxOcMNgd6mLYLhaJ%2Frrb5IEd7dDCYzy7ZDCJkU%2F15rZmsIyQoj6dD%2BsLbu61Q%2BCWeFlP5gNPOB%2FQ5kqc3WQ%2BL59Udk689x8Q7eAOyuNLGVaBHH9E4grSBes0BzEginAnrRUQUolXjh4P2vKbS%2BpamNkFQeEpyKQGH7mBkLOet%2FKWO2lzDuBbmM9bSG2ooEtWiGYy1r9P5FA5EcILC66WMESrOt6xadKnPYlvZQU5Hpo5EEDSGqHz2qzwzhuF0RoRcwKJdIEw34L52AY6pgFItfgMzQGDQVtx2So%2BS28rMPfs9Co55MRsP%2F0NJyqCbSCwTweQTzU2hvcVJ9G6hKdGIGhG7Sm%2FlTIjj01Bh9KC3M2sYTXZ10bFgemci0IcZbY3hcPDyUvttRXzH%2F9PQJhnBODtahtJsuotDCkHTRfMTP%2FTqd1wJjyBFuDCp8oiJU40Vhj53VQVTvaKQy64E%2FVpQQAMP62kHRdr5HojSZ8dpLIf9o28&X-Amz-Signature=63cfe888eeeb9e8560665eb503ce8acdd6f253c63b651f3d9fcbfcebc682b8a2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=827ab7b87ad11359&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466R5XTWXUA%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T104530Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDnRfQOvMairRjwdvvFZquxd2SLKaXlKx4F4V3yQYR9rgIgFFKPNyVlIkqHPPDbCtJYQ9Rsnwb7gpIuLoEQ1UZUFf4q%2FwMIUBAAGgw2Mzc0MjMxODM4MDUiDIh8Zl83BBt80CaCSircAys6n9J2W55fLMtnDeShc3H3yCnsLck1dLEm0K0h7UVNUV1ZiWM3ONWWFIU8cxGe%2F67ZTKT6vG2F9E9DTtMqmabbCUcxRU%2BkGHaxEe1n2GVV%2Fw2J0vHUeNILVEPxMKhA%2Bem1dKTLp0m0INpSd61Qx4B4SVnp6LljELZ1x3ecDk%2FievXU1fmcjK4eRmjqnzr1EWHMJT8X7cKh0CjfSc0gSsxNyP3JfHlXnWTw%2Fu82o0fl9W7GfDyoWbnkw71jBbGNCIBQQJH8Gs%2FkvipydBrK376fNM7sz2ftFdvxPS6rouGiJJDweCEfxKHXTidTg7JHBdwyygnA9m%2FkAXad59u5Vm9yOcRXp0rOE65betQQxUu2IgyeU2ua6KIe%2FzSBGGl91uicuX%2FftrHEPR8C0emRDgtyNkSCZ5I%2BH%2BpY9ZnQ6OTe8gmz0d1I%2FEbRmcXeDeAfnyV3cQwg3YMezZi%2FGkFMznUsPucwgzka2UlIKxsHP5Bsh0NKhwXL3eA6PAScJa2VZTGaSGHQOG%2BRc6Mp51Ta1mbWZtGa9ppg6CSQfNrP%2B6kDkWhnF1e3Xgja%2FIItIk7cjy6Jf0SzKhb%2FmS4%2FDsXYcLiZrfZLHmk%2FB3iF05GYFav6TqjyQbGIX3iWZ79gMOmC%2BdgGOqUBqSBeRWvoIVNwkceis%2F0GfAFkXq7Cv0IadrHmJWc0qs28oe45itAEES3ScIe%2BAfWprWfw1onxuu2MYjFnRBBN7jIRjDT3E2rd9E4ljBX0a39hU%2FnHgXDC1CkA%2BNcRzyH9ltyQ6aboGzwA2XdOoYjp4lh4q7ryHYTwtNrfCUP0ySjKP9pktjgVmXl87rNT5kQMk7L4%2F3aNbPldC4mLqeTWTx5x%2B2Nu&X-Amz-Signature=927e1eba5b84f7fc6ac2212684bc91fa3a918bdaa6f7823b393dfe35667b6be4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e99d0852b47ae8ac&x-notion-source=api)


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
