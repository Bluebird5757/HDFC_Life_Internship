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
fetched_at: '2026-12-26T03:48:28.073Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662P43SDGN%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034823Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEJFCS3OTK0Q%2FVH%2Bfoe8fTOhAGkbiZ%2BX57MhmjFTnWMUAiEA4Xp4vxZvR42ncREuF0nAiQcfp6RFmljKxdW5Nastd7MqlwQIhP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDARGOKCVvIylkjBlqSrrA2iZyrCLYgoLb87%2FL4%2FrPfXKJzWD6cm8B6378c2wNPuGf2WL%2BgrUNnvDwcEN%2Fv6Gr%2FUyArldoa4%2ByEEwBjOTYP%2FLGjT9y8qeGYCl9lwjRZWdHF7kgYjhJbnG3mUHihc20qyJ8N%2Ftvf%2FGalw4TC%2Fko%2FyWbCws0vJybs2gOkeyOHpJEJLJvA4AN9gxnkg6P5BcBGDcBUTWgt2x3qVFS5NJg0mhCw6WcPya3GGmb5YQQcoiWaZI5geylhndgutDKgX94SuJdqO1Kmu6vizMMtYAg6KaXkIXqOr%2Fl9Lsaa5%2BDY%2FiRIGZNKOMlQiB0IHqFXXqBhcDafjn%2BeqtvyptdS42XoAFmOsiZm8MvCfhO2F79eEVWWiDwyX4g2XvrpQAM5uJ3gUBl5bHlonh9M2ip7bWFir7yfqs4cMb9EvFipQkj0u4CpJQTwA18sIy5uYk2ZEjOE5M%2FfN74SH0Lh4AUWHdr1WgcBYDO5iO%2Ba7mifTCGAaUTeCh0Tj7GXWaVguRwt4xgso1p6dHmVjNT9ZGK7rpheCtExMIKGSQMzLsJnd5VEKb0yuRZu1MYKircXR7Zd504mCnw8UkJpFwQ%2F8jnhq%2BSFec29kb6ru2qwx6RTT20JkvCHr9VoeCWoiOY2E1exAnqtfqoRBrs%2FCPs5CRMIDavNkGOpYB8mudngnG0Codu%2Fl0elg1cyYGoL7EXi7WgORLeTdqW6R6u3bHm%2BsIGPelytX2M8XeVUCHhpKyO3uhVLwN68H%2BXif6KQbIeLWiGgacJxz7fQ7WT1W%2FtgV%2Be0pIqLRL%2BR2lEamRfm4EZjbZFC%2BO0DrBGWSat4EwyGNQGc2W8XuJxjV%2Bbm5ZMa198Ci6R23YuawlDZ4FWHXX&X-Amz-Signature=1368f51a25a02822f711d55fbf07823d0af0b5589c50f4932bc0d16f36daa212&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ac0504d3d694c858&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662QLNC342%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034823Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIFstYmMZRxuk0Jl7NuY6i6TPtCmgdsdv9RBe3CCwZKEoAiB8%2Fzvx38cBq4m3yw0N2oSe3zUmHj4XLjccqvCeVQEl1iqXBAiE%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMvNbCzyAf%2BmX5ax5CKusDLhjiG4iF%2FUaPmF6Fkb3k4x8wHeetzYOiO%2F0UZrLKKh0J8xAKvXTGdDYwf2PShQKro8YChq1H8to3VCk52HfqA%2FbZyDn1m455s5GDDCkjBq9fgz7hChfDqXQcwfwfHthmGnIR9cBoV3eBt48zMvK5BJFVm0BjQrm4Zv5dG7STKkuXzpxehyyiGh1mldKBYZZP60tCZv79cJHKuqS3yFurJqB%2FndtM%2BA1LLexsRGVpeHhYoj%2F9iVmuHXBoVTcvV2%2Bvym2hjVWJmpXhbEHZZUpWYg9jHYA6OhnSLGtQUzYlCJLtLVqOLeo3XPGUdbDYtmheNpexYrQV1JLGJHoReg46G3rWtuDB3CQSHehPZst4cl7KBA0MwqKq728TQo64KRB5JRCP2PTmpOZa2hH8PW2vXRKxxPl95eXcCKUy4uPKbXfg1vyDbMzdA2%2FOJhSbR%2F3UVRBTReo8Eg%2BuzRKnYP8sMopAUiUl5K9CLCIxfLKYp1jus1CKqv9ehkSCTqns%2BbLj5JUCLJZC4lfRpG1A59ArpISaZbwuaLGv%2FRUmv0G6qASlcaXZi3QOBy%2BgESqvWAOxpS5GhbPc1NR7EH0TjnBbLPXsGBVQBEN%2BB8YDLD4RExCWMV5fGYjghK3OjsiJF6AgUOJ0n194MIcfVM4w0t%2B82QY6lwFdKsS3L0EAwwQQerr0CYyge4a4mxc%2FH%2BEfwcHLrn2VgQsKv6TcYtpEDsuEBxgUcnoKkE0vOsdP4ELTI4836myLLCr5QF1hWkyvxsEQ6Y57SFFpCLf7L%2BBGN%2BZklfef5dwU9WPBnpNjgdZk7pzTmdt8pnLIlxL5E5SNrz9cwGUEgh%2FVcZp4AyRfk7lUHJGUp5SRpwrkpXZH&X-Amz-Signature=1057f65f59bf004aa1839b4d979924f069af0cdb236e8bb56379448385d63af8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fb2f2d7cb0130b3e&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SJZDMV63%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034824Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQC4Zju%2BIkUT6z%2BtXD77GdABMX6hpVOZM1feQeFjSsYfGwIgUQgmYiw1vPoObY32uWh1G8d%2FTiuc%2Fr8qSBs4GdheSEcqlwQIg%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIsAmkmF0iMH67w25yrrAzPBMD%2BM0Mcmk1iHFwwdssaLrLiB6TfggnOy6mj3t7jGBB%2BBNwMCDqUAv5oBBt8%2FK%2BjfIjrzaV2u2vGHntG7GxUIOYC8QjH1qfelL%2FmArLiYOx37JJaZFVOfD8I4dhNklobbCJyjbCyIZE6%2FvwEtqIpcD1dhUK2bw7BAY8IIMG4CYf1KjL0I%2FIPXnbnTBAXgWUIlPw1X9ivTwHKG5a7HRqDYWTo9o09BEG3FAKgOVDRZ5cdO4BpOIrXLZxMXdL%2FR2Tf%2FaTTwWGhlwMa6c3jwuSCvzveIcUQTVLnFn2I8FcrjqBKYWXhx3hrXR1eou4NQBn04h0EEEZSoKhIygahNRr6tiWofX8bPoN4JDss329Sj0OxWO9gy1jpYVP4V9uv%2B8TLMl1%2Bmp8xFIt1BX%2FyZ4IAxvNQh%2FDnxxeHJ0kHxlO5cDdn9HwVBmqR8zSYo5lvkd1P54kW2rui1yUFRzB5CY4YRV8quweCgQOIlkfkMU2jvXDXhA5PSkdQFwst54rHduGEWz4H1CxRNZt37UZWZmQEvG55kUO0iWSOzxd6vAjLkIe0sB%2BFOuHXTE9tTN91rfOsYBlvmAladMNBakY0QXxj7yCf8o5BGY3kjiWJK8rkfLRBpPASf8cNi3glQfkX6%2BsXYHuFHLjUcVz9IMNfbvNkGOpYBjfAmtsJdib%2FHm25%2BSm%2BgZYqbQMrP%2FhXwAW%2BS5n%2F6YzJmEWzvlzWH7zpPuatz4ukU7Jz1wdCMSQXMlRAF6mv%2FhEMPDZw0TWlUBC2MRkBD%2B1WEz8l7PLnGOaT3i%2BJkVE%2BHs4H2qEchZhmQi%2FvaDHcqhDbbBqJHYWWK2RtVGb65yzHuw0RlRixuvQoWkk%2Fi%2BIBzOzax0B%2Bs&X-Amz-Signature=8a541cd0e2cedcbbe2b31d5b05163064ab848b086fd9c649f634f9198b15a701&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e0714f58d1bd032d&x-notion-source=api)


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
