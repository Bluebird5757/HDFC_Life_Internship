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
fetched_at: '2026-12-20T02:49:02.346Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SPTBP2QK%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024858Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECsaCXVzLXdlc3QtMiJIMEYCIQCOAYB0u0kkmZOubdNOFTzDWFR1cXLZ4q%2Fq4e3W8q4vIwIhAKTn6euw94dhOO2Jtg012tjVijXiUVqgtmW6ASiD1m0hKpcECPP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwvYdPhOBtwAENu5nUq6wPVPty0isXxiobDwEBvGcgbnZ9j1zeA9h39pLE1bCJlILNnrD5DsHZ9d9WZ%2BzJfki5%2B6G%2BY6pL7amOuC7vtTjdNAdW3SoUtzC%2BXOGUNKGuelPccwoWVcqYsb%2BlAT9M6uFQ2SZ7SKdzkTbzQ9wAd4l2JeAAIL%2BWUroiSJP8D5jGvJg2kOlwa8maGGSkPIG39EYJ1LunVF5YeQZxQhL4JR7Db0tb0nqzHsg6XgcvGxzwJDszFbsm6UaOrMJR%2Bx2%2FJSlyX%2FKx7BqMk8evMZRfRZFwdWHb9Ob9RXNLN1F0aPqCP9rTWiswiJbGZ9RhYPCRkOZ50xEkDEVPa95TPMZLTquezcm%2FCvrchCfZN%2F5Got8N0nNHmT0hGhINUJSqOd98T9ETA65DTpTCoRC%2F991aobtIdzSEPmaKG0dKaBRnvR1UA1fe9ANHg616Qr63vsJ%2FftNjvtTWnwQ%2F3EoebAMQ%2BsF2Pzxd9SFPKubeRgbGxTZclPxNAHGjOpBormZHIX3HDfMo20XmFMDwX329rDF%2Bpf8nh7vGbG75rQw%2B2ETK5iuanfqjiCE9bov0WNfCCsjV8331V8NVK6VGhAtYUZ6SA4OPNr7q6EpZG%2FY95S6IQ0d55%2F4MbqvrZfmJLAzgaHgPeh5YU0RO20mGTVAn6XjCU%2BpzZBjqVATSW5%2BOMnHcKQ8UjlNLAUOLmvSVbsRWcZUwUsEuadL7s3lI7tl31KP7daQLll7txDXNBEu5UhObYmKSXipTpsFp61NoA7rGONFT4AK2YYHXL4ruZ0TpcTQ445B3Ns6qtYLjPghoekIwZwazOaLd6QsoBX9hK1OJk8b8MCzv%2FEHvp4Y8uHMx1%2FAuQvNaTRT%2BBIjsxHWAe&X-Amz-Signature=16da9c85f909f1f545068a7d5c54be4d253d21fd9886eca129eed2362a958e17&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=be5230999973acb5&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WYWFUTHA%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024857Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECsaCXVzLXdlc3QtMiJIMEYCIQDdxRacrBXOu97TQMVOzzf4pv0oKCaLDLEdDpMrj%2FcnFgIhAIJNH3wZ%2Fykc6GUBxsuj94fKmYcPzAWzgNFXiOytbQ6gKpcECPP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwTJGZ%2FrXy9SLmGHnkq6wN6aGjqwWdfd5zWYg0xvpeR1p4vtTfRBG%2F2OnDQMfVL8%2FS%2BAnirP5euQC56xC1OuERIblQzeUNLxJcZ3aCkZNzgE94xazm%2FOwFqzWHpr8gHXEQhFOf6oRdAPgAXPKod4NOhXvBSVL0Lgm%2BP0GVRjejsdE%2F1Z8qOApMMyzWwi1jIID4AEvHbu%2FshJnxa1MPz6iVvHXYJJNlpMkoZBOdnQwFBKtVVlrGv67ceKYL01RkzEERJT0cbV%2F8nKz5JTzp9Iwh70BLlAXEVLmZgf9DhQv3RCJ0uf5KdLAbISi872x1E1UJOiF6pBvzl9pmmvtIV%2BYId2CY2UxByAA0bumXw6n%2FpGgZcYHumdI5OVb9a6oWfiAYz6wfFKeQSde4FC71OvZKzJk7%2Fta2c8MF85OC7AfOfCd%2F0mzEmnBBO423dQDusueYBjxiM385SY9tiwjH3AtKr2D80feGZqZ24tGuvpXa%2Fhbi6HNNleV7qL15HGgjxUCEJ7I5aAxpmnMuGV97oCUpyZaTnmnV190gHMWsbjjmzj3IH8t0JAU%2B1xoBkODKMZJ6%2F2Bp2X0fjEVeRi7MGELOoQ4qcDAPR1YI5gBKPJp7VpsF8irIsfh%2F0JmLe7dRR6iCLfaYKmQIuSpDBtirnAHVI7aGSlyP%2B4iXo1zDv%2B5zZBjqVAbRtiEyBGS%2F3hOUlNNVtzCSoRuAX%2F6ftnsQQPSMB50kqT2p%2F%2BDVdTnrDTCxnJl%2FzBPWRi9dwHrp2aEbqUdUfR%2F3icy224Ljj8evmMR91bxVsVhXVSRZ2zlzyv9Fym4BK6G8mKQcDzsHh9LswQAdFjdW%2Fm%2Fejjw%2B0c%2BGOEvOB3Rc%2BIGl267AFEGoJ5j0MJaTpk721Zb95&X-Amz-Signature=1ea965a0dfb8006e1604ec4ad6ee1ea61c5649f1da9c9e95a694851d018a0f18&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=bf86cc5584807452&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SZR2QYGF%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024859Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECsaCXVzLXdlc3QtMiJHMEUCIQDxC1omt0h1wm3%2BYT4%2BP%2FC0gdRTif2yfFHjkFefIJMKIAIgYpBX1pT8IZBLSI682DRHcIeR5OFRqUFhnSSjYnRqEdoqlwQI8%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLmap%2FP%2B4%2B13b%2BXsPyrrA0hDvnoCjYLv6bv0%2F3Tx3rP8olskbOhdS7lH%2B%2FHCSunsNSuoU0V4YUuoTWLMeN7BwiS0X2F9Eo1BpFN0TlbMGa6oP%2FIEjFlTWu8w2sbbBlL97hpRnwGpl%2FYBYwPg0mIuVhFfj1B%2Faizgq%2FM%2F%2F%2FJ8UiE1S31ixNbmy3Cq6vqa%2BTFzWQFHQmP98ISF5c491j%2Bfz1yvH6tXjr%2F%2F78ovzf80qJhF33XlgHdu9lFbvSJRSVEFV0%2BYW4s0F%2B4ljAK2cg7mVdBABeU8Pg9%2BcbPVhQYnVpqbGUgJ7jSsQSxZAL2in5uPYY26NvcpCt4LBNiYlPE5%2BD0Cl2yqtDtVClKPlACzARf4k0H7YuUYHeMAu%2FCvpqxYFsXTYuH5ZsNyGoH3ibvvIAZkPLEtNsY%2Fjj09ifI5FiQC4PAKTIi%2BMaWUpI9mQ6eIKaZl7TfnizK114aRf5IqeYjA9PaccJ0f5AHtjdfIQF%2F3%2FuBMcbS%2Fm0U3jE4K1gfObM4nAdmwBKMUwgZgWESORV1CglePWATU8cvNW5JZqvDT3h04nHkHI4CXI5uCuMlV6tgXq6XSzzG%2F4ML2w5XqEMRlnhv2EMihdHjW3PzRJzWXt7x%2Fp5KGlbKOqn%2BBcVpT26aOxzq1Vu%2FCcCJB0DO3Pw4zE8ebW8MY0vR9MKP6nNkGOpYBP9g1B1H2THLFcZfmmacid%2BPsPycNM9BKJnOUXgQjajkLM31kme2ph3M1qFlWKla1bGVllffVZpKzME9SQZNyLPhX2jldcBQ8dU0IaDXZblLeeMmVqQ1b34AtIurjlJN76RNx20l%2Bkf%2FvNrMeGduqBY1baOfYDR7wQAUod7QnZG0yiKEqLNey%2BbkM08o1CVrHsNU5fCX9&X-Amz-Signature=13469ce95d7f95131b32eeca780c6e9309111fb1127762c5a938124f973fd98a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1f511ad1947cefb5&x-notion-source=api)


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
