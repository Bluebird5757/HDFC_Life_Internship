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
fetched_at: '2026-12-12T12:57:34.842Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SNJOITAX%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T125731Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHUaCXVzLXdlc3QtMiJIMEYCIQCiqLQ%2BT%2BvwgCQTsZL01wO2X%2BHv%2FT%2FBm956NZul2de3HAIhAK7WgQP5U7iG4J1FJdVVwOB5hGe%2BHP9nSkK9esm2mfwtKv8DCD0QABoMNjM3NDIzMTgzODA1IgydULfar4bCfuPqYgAq3ANRp1dgONmQwJpqbwm8zW7ELtHkJZbhAszmrCoYPb1OCkxsk19Ovzbyn8IIUpmkcUzbF4OgeIvkQ9wvvU80Xwntl5fdh1MeyAuh5c1Tzze%2FBFFDIrqqnuXKcLap%2Fk2bRfaZxi0hi9NGu5hK1JTSW9aQe%2FBUvdVWC0L9etez7tsTZhQcmgIxbee%2FstfhWKesZ393NO4PKzmY9IX0ngCAwtL28jZEp6PxWmEeQ53ECfXECj5LTvgB1W%2FGT7haoudH18n1URQTclItuRgpAKEIc7wvGh%2BZ8b%2Bx0hNq3eA%2BrFt7MfmzHbDncVLQTq3Q4nSG4%2F8MID4m9CEmF%2B4EnS%2BB256MngqH3%2FloAzafA8irGxIs5E1HJSAIJGvhUKlIhoZGP6jIiQrb2qcgbkvxZrIPAVnB%2FjjTdEUl3YkGmmItJp5xl2X%2B8PPY9BdxE4PMrKOWA6VHoeqEJpf9sXmWxERYHFGzUdsR9vAzvgkx40aqBvC7V0Z5YS05%2FWOvRJc7QVpx9m6zF8MHT73Dnmq%2BRut8In5IgzukEgWVRxnqNfkQLF0OrqdlZCkkv1z6H56eIivL7xOxUIp63ae2rD3YgBEGdtW31aldFLp9e6BiyyrUT8mMRC11M%2Fz5s1l9P0XXsDCPg%2FXYBjqkAflPiAlARvjWJizDF7YJQKPH6E0BmA%2FhCO64SIeodXGaU%2Ft%2Bx%2BI6MeE%2FsWF5nasatuOtvH7qJUxWskElfGyH%2FLmXvVqhf7Iei4xwWHunbwqKW5DsEV8aMqxa0oKphUn9Ls8TlDoLFtCBIIvNhSdISBcX43PEyKp8qenif%2BPj7%2FUgHuItKoMPsJ97hW%2FqyUPN70NDN3k2xnqtk%2BtWgGqTgfXmcqLb&X-Amz-Signature=f3807b026e018b6c1fe02ee25b36ea89111f535be4cd3b45474293d3b846abb3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8e4a6cd0f09dd086&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QAFH3LHM%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T125730Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHUaCXVzLXdlc3QtMiJGMEQCIH%2FUaNhEuC0CzB3WZY8h14vtmzbzKFyjFYipWhHQK4jrAiBEHocBMbY%2BbrqnE6VnlnxqQ%2BFTCA7aHvCdkmvqTgvoySr%2FAwg9EAAaDDYzNzQyMzE4MzgwNSIMu6m6dEwTC4%2BDiiNfKtwDZjGnYPSEr5NIQ1aFG1xeklhpsS2ouk8SZ%2F5purMATO3lrwUP1zszJvppAL4diZttZLTAOJa28x9harRQv2JDexC4OnPgV3oEOPorB3m0FRHaVTxiu0D9ij3z4vUib6iGPDtn71WfNjvhq%2Bwt0FNBd60E2zhRB3KUUQWVzCE%2Bf9VG8FKXBT%2BZLrzGLSmw%2BLTqUt0kpyjvwBPvSHCjMHtlHxXUQ6InJrqGl0jsWpTpwHz48tCxmPQCXwQBOWLtnxRtGfab0HLja0pluc2mwXTuIKZwCgfvjwx2H7DYCnJgnQc0uQMfY%2FtKNpx1rMaAYSMXNRB1gMcbIphFFUFSOmCMdQX%2BPY1lqSO4I8Enrb5EWhbZ9yYH4LHju6aDsNG2TvdQIo9FIy6Emto8dDm0sWL4DwVkE9XFcfJKtUi3ag87Lg%2FLe5QDLXMlZjDqaNG6oHbo1K8ylWBXHJ7pOL7ThUuuE%2FzMs9KlghTmG%2F9XjVgUiZz266ijKGwy9sLn4smglAzX5jB69UrZBTXiVHoE2zpNPa7OPNDFJcQKR1IDmjtqtMbzBEeIC%2BZ13QKh4nvkoT0fDgcUZoZev9KOz5%2FAiz9udT67SbKaOn19J7gLCo6se%2FsFMCxerOO%2BBXyjsS8wuoH12AY6pgEl5NclxwLUEejhfO%2BI%2B%2FWJDo%2BGmcLjOPG1aOUb%2FbUM%2FiisQx4q1NVjgM7bU03jKcix8szV3GnmD9pSfctVPkOj%2F%2FOq%2BmMXJpjmGhg7zNh9eYazpuuItwpRdZ%2B%2FU29kCKoMYtxFMzhbIoVGkfIG0zrSzAgv0g08T%2FSE92d0AO18yA38NkKlSgi%2F7mifbTXmIy86bsSaQ97lkmIGLagjF9aCZNIge8oF&X-Amz-Signature=883506b7940be8dd01381f984d6a2604d75690dfc82e906728361e7148f8edb4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9584f214b2130287&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664VEW67KB%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T125731Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHUaCXVzLXdlc3QtMiJGMEQCIG6SpiTdT4%2F9dOAEGeVOaBw1ARZ1ZZUzFvUvCiWmPTS5AiAcpWDNr1zQpaQCaPqLLPRhM81btEQl2abk6gQXFz9rRSr%2FAwg%2BEAAaDDYzNzQyMzE4MzgwNSIMNc0i7aBhLLpl3rEtKtwDJj6OVIep0LyTlgimNgkl2Qwu6WLaaKntbCw5l3K1nRiIWwXe2M6ygFYIIALEmDNzCTlnf2vWc3NwB%2B4lE1HvdiSxP2VS%2Byu3HelPKHkPpBnLqsy5dKi5ZsYxKqa%2Fuk%2ByNC3HOy6t213oC735pf0B%2BTORjNLkVTIPjNRD0HvL5VXwZYBxuFMb%2FLjfjz9en6XgIcwhx6UrFjP10bTSpciV8VcbGSSlL3RGnWWKDeVGP1D6pblilIo9nvd8giQkwS%2FZyEEVMwU3RvTvHFFgERh7PM%2FvVxPVMZQRJSnVqi%2F775g1g%2BvhizMIgBuLe%2FZMaN3HZkCfYgVK28zQvxfcrIcb48iFXHVHO%2BXFnwHAx%2B%2FRN9kNWgeYvUJB1ytqwDc32vkauArPeN3cU6eEtedw4vt3yea5bxXsl3dbeULrwlBwM5SIpHJfWODX%2BVSo0FSfULVEi8cypjCt3Js4zHZrHyByeUKO2WyxiLRplDlKXzZzy6iI25D%2BUeWqqmBrSFHDKs9wdCg8MJKkB84blsIKi3o4qWkaF4ymz6b7p6xbBFOi2OjJtx2TMm7XqUp7semDTyPfmrlRN5YpzyCNlaYEq7AChEiLN710Thtv1uHKPWMzOHhFRfinADuWSY4DWBkw%2FYL12AY6pgH7%2FUWBDtFCPP02esPF3wXO%2F6Bwt2HwlmOK02o3ChmJbPqKyL6KLxrIEX52DILcWHhmNcT%2FY%2BUhCb0DVNbZDArbKp9xGddN08W0g%2FdXkpz8oTeM%2FN0f%2B%2Btcq8O2nWGfaAvpzjiJeJupswSa6z4AdYNjZtF3ei1hAXE5zgCWZW0KKT0PnrYBmKLXs9ZhrF0QSb%2FDxZmwqoAAsRi6ZNadJ9Qs60NJ4F4s&X-Amz-Signature=a23927efb93769f62b34003cdc1dcd789fb5d4ab8144c51a9cf3113412e650d9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0081221116cba1fd&x-notion-source=api)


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
