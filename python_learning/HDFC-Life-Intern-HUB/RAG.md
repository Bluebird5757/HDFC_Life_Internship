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
fetched_at: '2026-12-29T05:16:03.725Z'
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

        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/ab421347-0f53-47de-af9c-b98e350eef48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46654NLY2QT%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T051559Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAAaCXVzLXdlc3QtMiJIMEYCIQClIB3obRnc0iH%2Bzdm9EeEp1SRIxGcItmwz7NKUhmb%2BrgIhAKbwZFxDlGeCuh6kxBAAgguvqCMZkgn7esQfTa%2FJDWO%2BKpcECMj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxKfBodCv48o5%2FnTqEq6wOAnbwn5wFTWi4ivFDiP2ZILxdA%2F7jk0VBAt%2FLFWvCPP5Cbg6p8IhV8Ai3dh3kyJySCx4KPlWR1Lg3P0gQ0gDwThXo56OMlCbK9q0DGWLPtdLNHRG9YOFd2WU6fGM5ibWudv2DhkLDlcb3Kb7%2F%2BBGFHQuoOvc%2F0uHqq34AFgXur1LfeODFY7TnLwSmM6iJKcNRvlEo%2FVk%2BaaIjnlI8hNuSeBw2wefS9pqswCSBqILN1O1les%2FKBjagJmxU2HlUmQ1GpJMWNdEupVVYEH01E9Vd0WHLGKHBI7lxHDnQrqZ26qyS1xjZ7j1ps4xZbPl7VxCzgsnZm0Io%2Bnv4iqcfNvFXzFtp43p42QILfPR1W5VXYbqzgq%2F%2B9vvYEk%2FH0GQNRDt9lcST6WaSZxLl4Y2ZNDZcBaaxSLHWtMwIotnWGnIOgWJssBK1fTCWA3TdD6XMjIeMQWY0delVkg8HsTRgqZtJCZPxqbMIcQEfU4jL%2F51IG%2B6aN1QetCggPHnO8kEJQ6aKqDctW8jBw%2FmMpV2JcXJax2M1xJTGkRXWSWA971UEXQic4vZnak7ZSTb%2B2%2B2TEDWgRYYncE3jl8R2tcpRub94HQqCPkABBY6sAlJGvWlFdlraKcm9hj9hwvf0MEBNlmMxaumrEnxDqhE3bmDCU5svZBjqVAWEeN%2F4GdbKUhUGi0CGmZALTEnNwuYms9YFVhrrATPPXYILWeds2%2F8NnG5PYMu9EA93iDOtyNBAJiqOwsCFOloKQoY4D3UbbjagHx%2BWM4eMlyiwsGSnPhftNIbJ4%2Btz3WAGrCwYYzM8IUCQviv5grDvAP8s3rVG7ALBsrsnMpmyToMaItIZ%2BPR4CnRzF6%2Bk4gK%2BbD%2FeP&X-Amz-Signature=602c71d9b3af3a4b8bf997a1a824e02e768d10178e630871cddab9b5933c4866&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=45357a4dd469e205&x-notion-source=api)

    - CSVLoader

    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/4c6856da-5f7d-49ff-93af-fe22c177cff3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W6RUHAZY%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T051558Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAMaCXVzLXdlc3QtMiJHMEUCIQDAIg0qh%2FsPAFlqghk96Wuuu5Ph3taSr2MPFw32ZmrZbAIgSZEo8aANY%2FRLAeE3lRdK2837sRa6Jc3Ke8yQAuu3XxoqlwQIzP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLXIDtiIUktP8IJq6CrrA7RrNaUV5BVjsc6bWpgS35WTbhtCJcDgm%2FbXkTCo2vl0xlFjAznAa%2FullvpIQci%2BAQYHsYvw6qe2AsDWYykGm6f1bK6VWmQOUhC%2BOu1aNUHujIarssvPyAq76h8u47U9zFNZdcU9OgQDsVkPe3EjpTPGX1HFKOMEAwWeuw7GcjsCT%2FgfwrMtINsJxoJSkZuhzM%2FOxdbXApxYmDs4o9l5aDZF4HTjPCxR8tNXDASaFIOQy4natyvCfqiBpJ27gwOnkRkmtSEBka6d3w%2BQqhzbQUOS94MkRcozIzq2wY8gP2JEL3icoBwchVAcURpZG7diZwMDCZ26xJP3mei5BjlyEyhI4UmIaD7s6iY1B5MrIxB1epGrl5QKG5BgL4Z%2FTw3g%2FIrIQV%2Bfb03mOBvY%2BZX61MOh1fZai%2B01OmAwFun0ZhMniaERbqes6btOYuEorNR%2FJ2bxAHi7nCZdelW1bIpki3eF1X1CI1CZ2SiboGczHZLiNT7%2BcYCtL418kOnFknSukI2yvFOuSNG2fD%2F7V5a%2FBQqflpvjBwj61K4U%2FAmyNR5iNV%2Bs1NyjbPjoYP2H%2BYAPwDC%2BE8Dpes9RyzQMIY5%2B79oo82XmzHO7ye%2BQrUCOM0N%2FZBTbIyrXkZg3vH3Adot5kg01NJlnCIVXvnXJMMrDzNkGOpYBxhddDpJj2X%2BSG4dMeplimdbXcqnVKG1upkpi4unQSVXoNYqktSr0Trr%2F0OUq0CxZb363ljres7Pv1WaUVF6hl9%2BPwiXIpiNRBRRGzP3BDUGtt7o4%2F9oLRHOpJYQRRs%2BPyrLO5AoaICw0sLda%2BidkJ2Dv1Z6Fs2fxszmUsVgXdumzZWdIuH6EXWII9XIJgpnGoJu%2F%2BEKl&X-Amz-Signature=25d1afe75728aca54ce97c13b34d548862c68e2c183651309274c398b1c46ec8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a761914780acc2e3&x-notion-source=api)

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


            ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/929020ee-84f7-4fee-b918-deb0caf14b7a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466X2MBLLUC%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T051600Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAEaCXVzLXdlc3QtMiJHMEUCIQDhVvy3asKiu76SGpiGBgaIgEVcmaPo2BC7301hcscbIwIgZja%2FXXPPEQ7zvWUgNL8mBx8SaTsek1TtrpO00ZYQ4PoqlwQIyf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMqVVsR%2BQ5%2B4ei9mICrrA6AQijs2hLGY0derJ1UAUjm6F6HkQrMAIJCwZKsfRPzg8xJNwEJitiM9vqSMdXo5SiYX3LJIieAt2bWOY5RNm8j0EU1Tt7ifaB5VMVDyqeleMD9jBnHCSVhagu7KRFczArI0T63Z1pDaqEIkvX8JJw0tKXDEUpEIE3%2Bzb8xCJ4woJdvVVB8Ws92u2LyyuqksBq%2FSU8zHItA4ApwRdV6Cy1OwVsA87ydiYsvEvMSR2u9FBOJE31F14imG5d8dKY%2F8%2BIwn90Vu3wUWVdQA3pThQf3anE0o5imUmSFvEMR4alnQz3tgDWjnYRbg8QEPm%2FhtGzl9AGyJ0JFrxVT%2FN0DyQecyUTXIlx7vx4JGLh%2FOv29bx%2FF4Jp1YQwMQd53NgbVwGAevzDwQ%2BsURTdMlunjNR4%2B5eVssfZB%2BdSqj%2FlSi13RZ9J6csK%2B8w3XwZsL1NnLIvr%2B6PFUwDZaf%2B021tKyI9tNCpxSHXu1evhij8aLjYY4EHYL9xHe92f1VcdIetpdwDV%2F%2BazrtxYr2t1MIliib%2F4uLGXoiiK2gZxplkmOpzgBWQ70UTyr12hj2mc25TYfDgkRN%2Bk2%2FeW2ECe399OcRaOMJ6F4WTewHNu2LemxuPG%2FvUFWAlQshrLytQAlRpaMiI54HbXvh%2FOsG9XZMMI3%2By9kGOpYBpuRHEHKehO8mfgfVMCjTZ9xQVrp3Qr978dIJq650mrOWDl5BsVCl3h3XZdmL%2FkGUt1wLI%2BXR2lGBkUpP02t4u%2B0euvN4ggDsk3JAdgnsN15SlQDfCY7NASJyyGuIXogjYnM0ZXy05UZ8m5yFWwTqSyPQ6RQPP7Vy%2FwqgxID8raF7VrKgw%2B17iQcaLXJDlcW28G7enyyD&X-Amz-Signature=784f56e2dc4f61eae2cc76c104b4fa0e65572eb3d55f05fa4c5f5715027e237f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8e4c2d90576547c6&x-notion-source=api)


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
