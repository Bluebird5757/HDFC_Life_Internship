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
fetched_at: '2027-01-02T04:01:23.426Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RLGSKUMO%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T040119Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGIaCXVzLXdlc3QtMiJHMEUCIEpu4CML%2BDm8euMhmdALfR79b9o4r2gabApVtb1m470xAiEAkv9LwNSJznS8TLKyqWEPyzXzQmP0v42tdRoBE2tZg%2FYqjgQIKhAAGgw2Mzc0MjMxODM4MDUiDHboby3TEyGgRU7HdSrrAxUGC9IsvHV%2Bi6bKCgHfwG1ZWNAcHpOAzPvTwhRKciL84NHhOMXt%2FUarBQ3VKMtqvTfOhZNl5yPEs%2FQqHSjQK4dpEKfypn9RLoFKRe95x7m2SUBq8SYsmzw%2Bk8LZO3eq%2FJ7RmF1neUT6bHgRCCt1%2F%2Ftn60UnjbWPtOSdRaLdhBHOWFNHRz0%2BO%2BY%2FYyxu0L9a3JkJ3Fdpy3lvPGTBqsuEEauv2NDmGDq42A8nPu%2FzA4YjPz0hNVrdMlizlNpMCMacZRkfwcJubbhpbXGEVnMH0x5U7TpbiPTX%2B01r4PQJFn%2F4TEmZHihvt2F%2FBYobklviXFgFHbAouWGuyTSb4aAYIl2D2XixDQFa840xxy2xJGNZefGFZUD1h2uy%2F%2BbNsSy2ived4yoIK7mIxHhRUB3HTYD5IvnQ4fwp%2FMZEXXcwOPGAC8%2BW48YbhwnKOvMoT5jm9y5k3Z8mLWNu98bieAAR8pnHfUVjvn27jdLh2B5B9qE89c69WNUTeBTXaNqmHhUUVfIurg6a0JYym%2B5CLlWnXpDZuJldzm0wkGIu3HNgjP9SidPM6vKEH9PZzywgTRd7ir1XBH8qw1V9Um7jz1riaDFoLNGrKNEiClPJEcZLRYONQ5UPUcE13U1plwregUHYwjqEECB%2BGA9L2zqgMI6v4dkGOpYB14lmYB8%2BoeEj4%2BKZFCfx88YMKtAAFLDBGfZ8vdYZhUvhp9dQMMHyEpiGm3fmIUubyDNlNCAdQB6tzqntp2h72VWDyxegp87uLQ9A%2F%2FrdXyD0P9Ft2T3qJFzXTkkCEb3MQH%2BEqzHKqIqBIWanRBtEf72tan77%2FbCqpVX9VU1O2Np1kjMLPx9n7L6UF2s0hbHdCNlUnO43&X-Amz-Signature=4443317511640e16361dc0d85c8b05ad3df6cc1b617989d033302adb1d69324f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=354ec0c28c214a38&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QS5RQZWU%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T040118Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJGMEQCIA1VU7ijR49WaaNiXI1yq%2Bi36pmNs0uVDzN4Qn1akK0zAiBzBZXze5xQPrXD4%2BcmLagU4q0CW3gR%2FsroA1r7VsG44CqOBAgsEAAaDDYzNzQyMzE4MzgwNSIMzhJ39eB%2FkdGM7TQMKusD6eAmfLi2ZZafMvYJySgUTFsSNnaVWIWtitjpLJp8XNxVB6ZyJKWUYAokUi00uhniHUZZFIkTGHOcX%2BiKaere9l%2FURr3UEC4Y9gNNuTKJlGk1kgAiZCT6TeZiSsE2jdtUeSyizOTiDj%2BkFbcxjfF%2Fuyx13ITpQC%2BFVw1POLKtiCxVrRlnaEMhjoC6iWEOlc%2BcuLUHrWp2LUa%2BeYFONvZ651HpX6PhOdGQQTZFpM54KSbCq4Agg8%2BQHF87SjIkG0%2FlrnRQWWJifvIf5VlsHhw7yRZtkKzgSSJTCvUavh%2F2P7TFP9XBRghBkKJ1l34s2d6EqSyAgFjAqcIvnS0grQyj7ICeHg5i%2Bsn1AWrtIyVzx7z1fZAqLTZewbC%2F6zGE59792w2PGWflqFpbx080uh%2FZ1cMfX3w8F10ja6S2AjF2FjedBe0tcB57d1cUJDBDaZqqi3ypimRKO89TbWb2IXQfN%2BXduurZuTUGJkM1G0buR3HxkhNGotUdmkp3g7MXEiqNsvYTbrs4QVK2oxhcLCmp4Xz%2Bh3auf3sTi286PxQqpD5AWuF77TkbwZAGC67O1k9qyVFc%2FV58UenhhxbF570%2BYupxnboQQzwMvX4k5WUBXKPR%2FoU8nzH0AguyBI%2B3TMtmI%2BP3urhKnQdaQfAwys3h2QY6lwElnNbvfOGYL0j6hvxuUcefUwNh%2FHkNnuZ%2Bo8WHZ5Y1Cp0ViQ9Q6Swy3ZsT4kvCvDh3HIGsNQAddDLxbAbbl7rtsrAzfeI3V4i9RuhIL7x6J5yGcSH8IcZkzEf7%2Bg%2BmdP7EAxMn5aGid8CaLK%2FqC7kcXCNnjxeBl4eRn%2BtOk%2BpUrpdCeHjWX5K0JR19mwcFjI2Ap91xrKUs&X-Amz-Signature=7e81f884967a9d96198757a3d0dbbdbbc573899135c4344024a5e851ba7024fe&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=71fc94d257566151&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663IXOLDAJ%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T040120Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJIMEYCIQDwkg5YPq%2BGHMCL%2Bx13IQ2FfqP8aR6QVWDbqX3uNm%2BWNAIhAOSBmufF7gwKkWwlo6U55hVpSEPl8%2BRRyT%2Ba7dBdbem7Ko4ECCsQABoMNjM3NDIzMTgzODA1Igx1mWsQIH67AKlg%2BcYq6wO3XtR53r1TOOShmVyblZEYJM91W0PKq9eB51WT0i9c7fQ%2B29VzP7n7ASwSaT2S4CLfW%2FADJah9fEHtfG%2F9H%2Fi8oBOZEXftpH4RYyumm1rWmfs0Tqwhyjv%2B2W7LkWKIow7uVfGqhNQXIEOtPn90uVseT0GK6flgVi34B4XlT5JCXx%2Bb6VgzrQ1b%2F5muzw0TT1e4lF4VuiCFQWyp7nZNH2SfjPUClnijsA1F%2Fj9r0TIAZpDTcMQIqDCCOVqpjeALxEPbe8SucF2SIVLyHSsVwZIOqHwPDT2x2pmz0%2FfOhUqBtJTyK7MQQXbtO%2FoW%2B2cfCDzHq2GG8P53NCIfBvl5S22fUL0PTKxTRDhqEH%2Fsb0nxNAHrvusBWSLzwu6VGTCp7Bnx9CM7DD%2FlfrTkPJB7uxf9hIEV%2BPqW%2FkpcSiLOIzyKzr2qZP%2FmJPNtakpxgY7owx0AfzFMw1QejuoPZ2cq%2FQ7Ox13HExgZMK1HlT3I%2BLbiq4qo4Fh2I%2BBexUTRj8X%2FGhoVWIkTwH%2BCegdE88XdidxJf%2FnUxMMzNTg2nHgcGf1AGpxt7L2zxnysqrXCArPVoCLYqt%2BOcMdD8UMad4rPXtvT5mvsPdkCRRJYea1YfQ7rdogRerD6ILsTKrvu3AbRmhogSoMcsvFnMcaTYTCzxuHZBjqVAUfIGwKKhGN%2BOk0KyCcRRw8pSfqCDi%2BDI1Qd2PsiENcyMBa1KG6jlS5TondsQdyhC5qKkvJJSNPMClWxXFv%2BlSscmtgtAlvsaN38QNsDjyuxYFJcSlmscLfDFNqJSVME5Ib3p3ZsT3YjMmtF42OQ%2FON1LpXQXy9%2FWlx6NmlljkjA7iQ89opNPfIo69CLV9I825KWYDcI&X-Amz-Signature=902738711c7cc9f9a6aa2d439397228b9b0f8816cb3f054b3332b73b18ad09b4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7814599ed2be104b&x-notion-source=api)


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
