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
fetched_at: '2026-11-29T04:35:01.563Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466U6GVEZ23%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T043457Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJIMEYCIQD%2FA9eSDPGXsAnjsOX5TNiX09LIw97Y9w038dpUY%2FXv4wIhAJ6PlAqDM4Z4VAa6TmjcwY5Ys7TJZPamE8EyqjRyzI8FKogECPj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgyB6kb5%2FnnPMafpGq4q3APpZsCjPuJ3TwjAS9u5%2BZ4kNGkD5WN7Yy9i5GNxDzJTm7g8kkR8ji3MBO6VR0y3JX%2FsDOkJsPAEtTjpEDVyZUVv56GKldKwNeGh86FFVHxW%2BM%2FaWZDpMDIVdIvQ3iawT8bgcemCpPH0hMrWqeF4fjgcXTHzDFzodvhcpKsKHtkEHBeT%2Fz7bm3cgsBInlspt8r78q5JYghpdbuimI%2B9EV4Y7%2BlL%2BMYdJu5iaZ5ecRni6bshaQL0Maq5raxP9KONDeoXm8LT02SsDmsqE3jmqZNiCpMlw8Ioytaz6Ef3Q5%2Bu2eb8uwoKG0tiAE%2FaN9IaNXimWhlJDSPex71qlzr2x9HOmIM5lNJlEFvStilblPqpeYK6Z7DB1LrkZIAuckFtF3mAnwpW%2FTzZJc08juH33yj4BvEZiXazXlDVqmIkQx1AWPdBlTUiu%2FttC%2FzCYfzu9JTdIlew%2BDcvYNY7imLgFUqwo7Y9Y7RhOtDB%2FdKSpVRudpyt%2BRi4XqKZfrm70RwYb1C8wAJNT6GlZA37DSyGZtFxQVafzum69DjwneOqcbWKrhq2Q8fWmvj6hzYpo7a%2FKO2bXu4rk0JW%2FlPFBKzguK8QfmAjOWSKW3eXOfvdCgr55cteuJcOwXWvAOt3B%2BzD7z63YBjqkAajGHXLjLYAErrPkNebTpwTej4uFKHFjvOLhFj%2Bv%2Fuv7c4xQubX%2FRaZlStCFlLGn3NLSo8iRO9%2Bp9hHAItih2wm2RzOiyl9hEt4OLoJxy9uTJZxz8uDcuhWYEQ8U29M%2F3Py5ML1Llq2Vq95Fwf4bkaSZ8A27mWU7tzD6EB1QwlriElKrxTUNnCYZyvck0H%2BT8r7YJWiTT1X4LLsshfrCQC2ViEM%2F&X-Amz-Signature=e078c9b8646a422f9d37e4ea214ad7979f0d5ca40db1e920569a7af5f7d4bc9c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V5OJOA22%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T043456Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJGMEQCIEdHSgsJXd5ZGLMlZlSoUo8WnVHY9HsGLbQy%2FOFLxzKRAiBKroP2VikRSOuSI32wjJd2jfEuV3krwsu6x1uVjonaBiqIBAj4%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMF9pmgGxVw67SRI27KtwDTuo5r8upm78uhyuEgovHKCJw0hl0s%2BTAIE%2BTc9RRPiFrhmcQPg314YDv2wNPu2Qrr7wiU72h%2BOFFOTq%2FnojLo5%2FclQYt9BjuLrSYLl3XfPINqTz87E39j4pdL9uMoxyP3fOE5CB5Baf3yXupitg3sebibSozAB81Zvj2YdozH07dWmEpniTG3PaJ%2BlRRvBzP0hdRVBUJv8%2B5pu5vw0w77OvhfXTps%2FQXdMXZEIZQjDxIOT98I1yIFaCJYZ6%2FpsLmnICn30bQNkm7CGWjRH1u0BIPIVx42ZjhjhHO0XnpgbrFLa66agrnsdR%2FQ9FedXTpC%2BXVJsji0l2Tz0XeBPUliJSoouZw52W6DLQcrZK5HsqcWHnJDsgpEY26aWOGqVj3J%2Be7wPY%2FFE0rCar2Mj7SxmLHtnQZoovBb79qMJ3MrSMIGvFIOo7esXSfTuQdi1cms4L3Mg0xcsa9LAoEMqTvRJOqvGk%2BZlOq4dLps1JSh3s73mEeMIXi%2BwWvrA9zlszpwZ5qQNdNyj6mSS0aWvLqiBG9SDBCokUghi5kgY0eDeAwWN9wxM2cSi4ze8UySJEGCWwjgbeWgRA%2BTtdQE2ispRitOC3zb%2F4XUmgdo4QkkD4iAM7um1WK%2FIiQNmwws9Gt2AY6pgFlYgMESOOTl%2FnERNeyJqfb9M5GbgfH%2BJdiLCuSRGrxteioY4bqyVgwNxu6cDOtP0FivnjJYNnhXnWWkDoI8wJ7Vrn0UqOLNHX49O06zUJENwl%2FdGFajdzKDAZi2VC9rUt1hb0CMUaY82hHObyQ1UT9rp6kG3ykzGa79snXcVGotSZbYERSxeBJbpJFlA3QEGuWg9%2F%2Fx%2FFdAdDjISGamYD5omvVjpM%2B&X-Amz-Signature=542fa87ba7a610e831b842535dccf95974d93b5f7e20fb0bf5ec172bc99fcc84&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46674NICY2F%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T043458Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJGMEQCIFreoUMEkSFW1oljKYjBwoHT8D9IKed1%2FGsBBGZfn9iCAiBYN23AfMr3aTyChO1j5Y6iyFHVgocTgF8siGtey7WcXyqIBAj5%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMIjRf0WpPU%2FkCu58OKtwDMJEvyyNMRQJr4iVNqGdijMHB%2FZnsr%2BqZG8tjVGEOOaBhgsIgjurO2ig0scg3cpxRC13WwuP7CkXt8OPsB7sUKpWeYBg633yVMx4NC7UoK085Wwh6CtKM3s8Lter0MOoYK3Fomf1n%2FQcdTd89RIW1w1JSAko63BetEr4oCd3uL2BIWNpxoPU7cIfjw9PHuGlGW6So%2BxUzGcEyhccNMFVhu0yqm4qUwTf23zSgd%2F42SY%2FuTJ2wX1%2BtDOITt1FZ7bU2jPAVGWGDWadrbs9hkuKE9Ra0de9ESTkYOg4W5AaLX55s7uzQfnZ7FVa2qEES%2BHTLtO2zdu%2B0FxNk8xR1rmUb3AbDUpqLi4tvgFs3Rm%2FhESMFMgfwhiopj4lpxO1yjIGbLCN2lnuM9mwwOXVKFJgNsHBnmmZxzvHn7993HqrhaKmB6UtNsKjhr4Kzhh0Ojez%2FS0kATaGcJDfi%2F9%2BhVi1JplqOUIcmTFox3y7V6X9uscXU5MdwG%2BN3%2BedGFwKO5%2BWgj7bV4XBEm4ihvmkGbYcRvMKctHPi%2FTpvIcVGtJdChkdjSSu8YuLNGdyaLkJk4%2FjOig0xIHXq4dbHDFpB4FNS8jztLSpglUz8w9Po%2BHRkd3SKPHi%2FfAvia1TySxMw1dOt2AY6pgFJVnwzDIsb3LTEVDHmnjN2yzMyoj9i3M30ZQ6MMe9wZzbAKSMa43yseEEWSfG4kdSpAUB4%2BsNyx0dICvopRnaHMQ6wTJXsw%2F0IPdIIF1jP755o188SmQ9QExH0D79W9mlb8vy8qS%2BIYrsOFDMtBuKYQkmdFvunj73af41v2fyZsaTBBBlAliJG%2FEUZ0a%2B28tubXMEk9byAjBa78Oyftc8lxo29rnCj&X-Amz-Signature=7f176706a0ae93d9c5c949f905d88f8a0f61dd7204560e42c2a9f77c8dccdef6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
