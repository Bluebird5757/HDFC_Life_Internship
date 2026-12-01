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
fetched_at: '2026-12-01T12:59:49.204Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X7RNZINQ%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T125944Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJHMEUCIQDQlMRiW7OtS2C5Mb%2FHoV%2FMwx8hJGjxaOE2b%2FiQDnxwXQIgCwiRcYg%2BOKz8FHAc6WXIeLaq6hmFY3cO%2FaxFWpJjvygq%2FwMINRAAGgw2Mzc0MjMxODM4MDUiDObmSV%2Fzg8Ktpyo8YSrcA3kbPgUTtcn3h4ZXMdABsvYF2sn5vVx8O%2FK3IlfVVKesFlB1yliXtCaBEVnsrDbaLNCil76DIUvybhC4vfrPTHZjbRdt%2FwiQy2xrJFQjGwe7%2F76PiQKScswrmmBj4oNmlAymGo5YZ5Kd6UXVeS5kvgKCh71z9lC0XS9hG%2BdQ29TWadi7hlKfuJine8HRY92BK7AyoTb%2BMtsXB4lAopgzrfy%2Fme9mDlBbYlCc%2FRQ2NEIlanhZLDaPgbatiAYAK9vrm53TIH%2F%2BiOmH5%2FabiYAKB%2B0cFtP7128Bwrm0ASflm8WtzAUDwOHB1MTww5QbsOx%2B2vmz8fvCq7ubA3L3nC5g%2B4NTg0L5f8Ge7YonUUDiGxgV8ZVQmbIsGMDuEgNmByNxtBuZka%2FjSsYtO%2B3W4bF7bHG9zuJ02YeITz1Uzs%2FmpBwj7U6Vd5gkBHlSDDN7pO1Hl%2BmPdch1rMvIQTUZw4GV9ZKnH%2B2fOecrsgAJM%2FBslIa3H1hKxCeLwgV45CzO8FaHp0ymSIEBhlMQjwAU5l1iDgFAvO4B%2FvkN89aHhH1Nq%2FFY2MD7eDymPkdhiRqxHlfDR5rvQG5%2FCnHNgkAWrWA6PdQX3mXAWth%2BhEQbxNLEyS64knucJwhPDJ5EUtJJMIv9utgGOqUB4LANumUTGKW%2F5mqwAPHAVMmLYRoxhJzIzaim6VgGNMzD3lX3NQS345l395YVHWeSluXgPYnFPxFOlAbzsbEapafD2DOvjzBse2MEXbepdtZNFKwMcbO48J9rnIjdIHMh5rARGnbSbNunIsMsJZSwMsBTigkrcobvrfh1gn9AXi%2FZZIX7b65EcyZniHE6Hn5MaBKUJrXpohQDAvPV1cnTBn7p1C9I&X-Amz-Signature=f0bfdea5e0e1916e99bd96033fb8377cb5a3e7b8a956ed13eb65530a41e7915b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665CFXQ565%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T125944Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJHMEUCIQCiVMAJPwFao9Kle99NyGolB8RN%2FVjaXAigxjbDLTJv%2BAIgNqOrlZRMdcjWLRHH1UgeoWPMyDvaDZnEICXL6txTGUYq%2FwMINRAAGgw2Mzc0MjMxODM4MDUiDPBM2GUhSdJPSBE5qyrcAz3evzVMZduhvvmqkz8ExYazMjZGOoEaGHODq%2BG%2BqSvUAG3ziv%2FOtDsgPCdbFfPGjAclOpXhOI40jz3KzIGG2m0qtTOtL8rnjDxp%2BmFFICJK6Dpix%2BR0BIbB8txEONMlw4ChOVvGhV7BRxWiSiwv35nKL9MAuSIyPhwhgm8lwuLyFlD0RY3JSf22HOX%2FBQR3HEgh5o%2FYtcxVm8qgEXQ0NiXQssxleSq209BTxTFDKrG7flJmZM5Ie3B0im5shnOKeNZcXT3FfFGSsJ8JveM5yu3yKCRVzJOZETLuN9SueXGiOIQs4b9r%2Bq%2B8izwEBkSh7Kr8oaY1gApDYD39jI3g4NW48cW5fXs0fwPlyYNGJFEq0gjosAUzRgbnYC1ui2l2rHpcC66X6OmGOBc22zbtETThUagRYr3FhiPxFy1EHvFu1WU6pR%2Bi7ExZlT70ktwx8InNYlpGtwgCRKEzuE6qELAz5PnvWnjRhPmPzmrkXAu9%2FdnYsKbZIQdF17HaTy7cQ4PwTDoD7z9%2FaOEwPUamaEZpIf3yLfDWzdgPNjb1a7sUJqchsreQgyxMvyPNlnaWkx7Y1rjlbUTtk9uSwDE52xL1hWWRJWGAhFCiqtO0CiYBF7zip8fhfxhsZWFjMO37utgGOqUB%2BOSFDTM2hTvKvi5yrvpwRPR5v6TQMMqDjX9ghaahgTQ%2BXptQQUxt7mSTtK40HO6Ue2oou2ZJaCPhLiVU%2Fs094bcC5BiogI9tUNH1%2F2Wx%2FRKy8EhMe9kyVSC7pF3%2FQFJTQwY8UOvfsWu7TysDMy%2F922fsS0gmBQHS%2FBMNckf3mkKWNqJ8tiDFXv8OIajXsA59QpSBbOPws6dzTFYBZaRaE4oxuqCF&X-Amz-Signature=18587c2ee5d02e577a4f232979cc134f88e8984cf417bba7828e809ec5ee4dcf&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TALTR4P3%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T125945Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJGMEQCIGwIEM60Z8u3HMJ%2Bvy97gITumQGyqdyL8ehVOuwquqqPAiBnWlMEstICpJ4cMPuYj9Y9WW2pkz%2F4K8Mh5BA7w9YwXyr%2FAwg2EAAaDDYzNzQyMzE4MzgwNSIMqS1rezcNwtb1m8GEKtwDlfrOCwG%2BbACA9aoOwhZTQ1XdNNEuGJSc0Vv641lM4ptDQk%2Fzj5qI10Ay5gtjRb27LAko6ep4q8yrIATSAKRg9t%2F1TtqF3lc6pofwVkmjYvPTASvxST9EFErUa4fAeUtFMbP5p07D8QGe805C%2FVtUHL%2BbpAINl6UZPFp9a3qoZB3xY0NPFNEi5D0jSlZ533IY9XBRJudqBMzTddZrN6qESvvd5sVmvJIYK3bWsus2dbDS2btC2EZkHsKAU%2FQTCtIcGaqDpcgPqXj71tmPGUuADFYnIu6oFXCiLGV%2FCBKtAHParJBugte9qtbMd7HYGvUdF%2FXkpxL92tebxH8PHqEA%2FcXs9b%2FWL9K%2F2MiMViZzHb%2B3t8H19Ku55GaZ6terwsvKEHMpC6zmhNNPggvkk22skEY8ILFrtYAUsCI6h%2FQR4S%2FyjpvJqPOlNRRlFh%2BRkr7SPLjoR2iKSXau9ppmqjcWf72VuIBIkQjVWkJaQBml8HTlv9Ey%2FWPkqqfX6fGiok3GyvFfCEuuX%2Fh4Bq%2FOO5Esvif1ZUSu%2FWqSpXqbScYfrIgDpEq1xcdwir03t0DVbM2J4qBCaU8yWdEkUjQIWd%2BgYwGWPuNEhFTxLuBe9OvP4Tp3ED3JM0kgsR455qswj%2Fy62AY6pgGnkzH%2FW3J1NhANh2DqKDtWOUSZvo9b7uq01uEhjAbjnH3T3pyvWulYmrjxig1CIvjNYxGwdx7ztjiCffxkn9wYkqBsdx27Rf7abNbA0B12fw92M063dxWfYw8GQUY4SxwmwGPIHaeMWVt2co09hHIo97GiZtq1teK%2FA5GzJtfE1Lj6ByOOuWN%2BffADAn0tjZQrHOloGjtxP6xAI2No0gtdUzFg8KuV&X-Amz-Signature=780b2611c38e7ee9c8da1dabbb223cf032e1038249dcf4a555157f92a92b0d48&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
