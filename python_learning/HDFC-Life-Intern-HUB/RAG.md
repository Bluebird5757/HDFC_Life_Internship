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
fetched_at: '2026-12-17T03:53:28.358Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664FKUDOYB%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035324Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCSsKkxKXcke8%2FdLMg%2Fh0cNO3iGZ8UkQoknS4rNwLoUrwIhAOkTd4dADwHvcAIdkSwUbyKjNNT9BJzR1l%2Fkg5Yj%2F3JDKogECKz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igy0hr0Zr0CUi6D0hWkq3APtdU9L9dwkY5v6tebAU8%2FlbusFvkcsLDCBnwC%2F7GC2GlJDaKh1VPhl%2FCtraHFuqVrspT6fKXzZWz%2BOJRxRQDl%2FWaDDLLOI4SJPKsdUtPFUWUPvpfVDSrUFBk6vtk4XS6jr3w6xQGeXryHH%2By4vmAf4QNhEajNuT%2FF84qEpMLpvRwhQXuh%2FryjDASovls1HtyjI0QBgKg76yYj2lUljMgqaOpeHbZ0Y490k0HAPk0G1eeVY0sRxCaINraFZDjdOvY2EyiA%2FuYe1WN6S8OmjbkYOLEpCqnGHFwS4I3oTXzZTWM2x3VYHdbsfcQLmavo%2BpCvQkmyXqdpjgo2AaCKtHn%2BcWBaCnFGiK3DfZKm3S89uiibawHO9KPbDtmnYCUb6LHqe%2FZRrC3%2BbCJP%2Fg1ph7ZGS2XmqLVnKrCldkGF3Uh4islYWoLRakSCdohoHw5OWQ9VrXe%2FCzrup0HWgUOs%2FakfOOVzTcr43R2whTUi%2FdzRKUPRLAf1ieVMS5jMbR%2BBtqAXkzl534mpwE0uNMob1w86huQPctNF2jNIBePTDHheLlL2leJI5nEGy%2B6dbzLorzlsYfXYlSXu92aHKi6YquTeukNW%2BQU1tXccbKuk%2BPMxwi4N%2BCBOZ7y%2Bla%2BdXbjDzn43ZBjqkAb%2FyXzIOGEhd4xY7Z1GtxbN6MqsmMx8NExyu1iYPWg0uv4M%2BXvpBAW0N3kV77vVdNyrcXeWeJ%2FjVGu6PeXHCs9RduDAKtS8%2BqsEqTEUdXNWA4ZYXR59L5dkeaP3mT3tNwpu%2FP%2B2Rxy6D6GjCcFH%2BJKUKswem%2FT4bgqtbhqzS%2BcDLNo4je4QqcwY9HzDA%2B8rrLKFfT3FjftJgzBa6I0Z0nl4dzsT6&X-Amz-Signature=56aac6749eb734041368377a47f993c9159f369cc4ac78b3f785a45096215fc0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=01ddad0ef1451501&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662YAKW7TM%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035324Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBRzz3j%2FPhSRvmQXGwv9K4lAai2pgSslBgwYsMnL8XqNAiB50va7jQMIe4S0eDO8Mj9%2F98ANnKdRblEgYjM0DPdBZSqIBAir%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMR3jl0xTziSGweTWGKtwDlzCWPF27%2B6edFYboTXOBP25qtJ2pj7ip61bovhodCMMFeFwSgQwFRHzSwJQgBWM9J2o78u2sq2TxHpsY9soEDy5Kud81jbwQEtz1dko0n75%2Ff3Bna3thbtzBo6%2B8DGYmWW2DQLBoQXPZCEkt08SXZC5e18VFHEaqN9BeJNuVt5Pw0DDYfyku%2FVfVW6oVXom%2BD6xS2uvyjZdkDJx3R04pnTvzlDDQKMoSsSIt3LAcggQ6g9Uuq3cvytBSdKLSWqVU5W47hy8%2BX7FOtEsfWm1ELPodn75V3I2D5T7bthj9uJRMbGP6grw0BAZDCTbYBbY5j71VDM686L%2Frr565RenEKFOnwvvJsIU5G6H6t7ENlHy4shyizkq7jCLVWs7qyJnTgPhe76Lg%2Bwce9kgfFMKntxZoBVmwYHGlGyE0uFH7HdTfQTJgIJsS2RT4xUlDfOnwU9qVHMhEQgGCVk1AO2S49uaRFKdgl9nKz9GiVy%2BnStQ3ubnFBvrQJP%2B%2FmnBjcY%2FOMDHCXcDTKl7YRnd9I1D8jixDsO1J3MSgkB5sAQCKOV1Gbsecwc9nIQXXd7sdkgokt2GEv1C%2FYl7CeDEAbh7axi5zV5IHtfod%2Bg6hADZ1OvH3SH1D%2F86JFBpAN%2BAw1J%2BN2QY6pgGjV7MnRRpCBLEdQbMvVql8WLiFq5aFRnBkgvJ1%2BA2BElAbWmrjMmlJmRQ2JoYrAqhC3OXr%2BvaSKI9EqQUHNQ2w6RKDUCKmayqb1Cgo0Jwog2bvKyAWM9KZMWly6ybeebw0wlUENcI1UlnY4nRPSEqYShRo6%2BAvKIg4Fgfrtxg9CS8U3fLU98dE4GTavGSjKPRD7FutypXclI0VvPEPb6mKcqra%2Bh3p&X-Amz-Signature=e51b00339053d8ce7c54a60625edcaac9ab1efff37c48cdcf897cf0b113c2543&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1c1031296dc81261&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665GDZJ42M%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035325Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIBWoJCVHHGv4vcmOiJmM28vu9Xn8Y7jBoL8RAa6RuP6nAiA7I5J1100gS100%2FGtJiA2hWJftUP19K7rLnu0GdIy5LyqIBAis%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMTR2j77lQ0lAIvukPKtwDINjPXTbfN%2FguLH2IKqZdGWlbeNpSwx7GQuXcr1tgHbwSGyObQydvqWQHUmxIm%2BsxK3SaCnPWBr86aO41LlpJCo%2BjycSs%2FhUfEZik1WCbqs%2B2QSWO6CB7Xqv9E0KeufwPdbvZHq0eoMddJ%2FFTBxmxaIp5UIGLv1QFTN12OcDxz18NTlZbiRrWsJkyOpBVxi4eE%2BWpL%2FAGmsQMp6zUbnDndKwvGecKxU8xmzi%2BegC9Ld3gx4mw8l8N84cF%2FemxqVUe6u4N6U6sQahBG%2BZikwqBa6o8gWa29j0YBJEZkx%2FLttqJEOmTNoA4GCMWODJc65jbaeIT%2BAF%2B%2BZ9uB3oxoevs1cON6HGJAIVh2gYaWyK07mq3gPmPQt1R85P6C8pEFqTnnBiSUTYOPufSK1jcY3yGw3Qz0IRqudMrv1MyRVjh0V5GtTdrd9vYpH8jpukG6O2q%2BmZTKwpGIlt85jXUxFWfHPm6Ip42LK6GRbLlDoxXgF8Z8zVBlxvJRw3RWucmHfF%2BmwneHAPLeB5glNgAmAQnkWTwxKoxtHjkq5%2B2fOPU0y8z0WdLQ2hAONUR4zGDc9Otl3%2BCNz9C0P%2FOK2ttwjPsfdbgaZK75xFGHmJku6DBUHk3KxpbfEBU1wKV968w1p%2BN2QY6pgHjCgTruVkrKC9GMNjjINQWenqLl5lOths2AsGzPjKm5xSybR62UbpaPPBKHXJSvXvIPZ4SpTWlTx8MgivsRMEhTSze28eO2pr%2B683NuYRxWn381f2PO4dUyR1e4%2FpEtNEpIjvV5A6xPebJwBpo3jDgOWio8q5w4LIszizU7o2PZiY1TKFJ951PndoaioS9OdohFiQTWL2SBJz%2BBeb8%2FQsy9DRObJOy&X-Amz-Signature=a43f1649c7c90311f063258dbe96fcb7b8c2f5b0e6202984b992995f099f5c05&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9401988abc64abfe&x-notion-source=api)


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
