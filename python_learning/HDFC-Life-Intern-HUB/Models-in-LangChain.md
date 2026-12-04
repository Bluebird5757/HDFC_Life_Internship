---
notion_id: 3c44fa76-9938-80f9-aa74-d8168b43904d
notion_url: https://app.notion.com/p/Models-in-LangChain-3c44fa76993880f9aa74d8168b43904d
title: Models in LangChain
source_file: /home/runner/work/HDFC_Life_Internship/HDFC_Life_Internship/python_learning/.notion.txt
source_line: 1
last_edited_time: '2026-08-23T11:33:00.000Z'
notion_parent:
  type: page_id
  page_id: 3b74fa76-9938-8028-a9a9-db4ca8197e34
fetched_at: '2026-12-04T12:00:55.017Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZSGHLK4S%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120049Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD3NjkF9n9TtAi%2F6bNJfNxhYITsZMkQIUzKDJDVAxEJrAIhAK0dHFo%2F8iP%2B6r4LgpmgbXP45x%2BJGc5pIAYhqwXBpeuQKv8DCHsQABoMNjM3NDIzMTgzODA1Igw5Uo55rdio9rmCgf4q3ANVaHB%2Bfpm%2FGImtOi%2BNbpulTVPr%2FASZnpTlR%2Bp9zOUi54icRg9RfPUfYb8Ijnt4zBr6duIWZGL%2FqxN1SE1V6aivNMvpNwBapMaNjVayG194euae42RnDS33%2FHIYD8j5jFOap0IL8aezrsKkNxDAVCxIaQiO7s3VzsYxd5Lz8lhwlT1VF8in0sX0%2BK7uR3vsSmK4rLdz6%2FQgTy2DTW9kyxOQXZ%2F1RXtNy3ho5oOSIIrcVNlV9jcCO7RpcWtLMDXMr3fZ4TiVVetu9Wn8ETO0xK9AV1oeMNYyzP4bSUgHqfvEntt5oM45EBERTtRlLr%2BBJoooTO7J%2Bii6UgdbZNrQ4v02J1mpiErdxAVPTC62G6Bk0ddyNWlC7j5%2Bzalzz8J4d5eK0B%2FOAWPkE3tZm1BCfAUhLDEpg6eALe20AKlmOzyqqRZ90gw5kSD%2Bv5MBjDlCS1crZHdfz6EI5VHzdddK2MKlW6d06fACuSCvCeahXr4RIc%2FZPzn%2F%2B8AbMWp%2FOI4A7%2FKS3D1coImtKBSGwEPIEk2GM%2FLFkJKwWc%2BNJbSuEANE8%2BWzjOirWzu8n5fNA684yZJ9zAJuLmJcLUtI3ftcchevEK%2BFOn%2FINPTpZrIziMBExJnXSez05O3c7eTNKzCIsMrYBjqkAREfzYHkmO6E52IXzdhFzKUVf6i4doAW0oBKgCp5IZLjwhXK4jfYoJuq5jc%2BKPH3BsUaz9arW8AnixxR0GMSMSxoYgfCdA9fhCWpTl287%2FlzK0t5tM10rgbqxH7M%2BW9kmycReBNxm71B1KS83m0AdKHpUgqqo6qOZh5meoynXqZgQ6sn%2Fc6dUmHq63PyuEt2bDv%2F24uXTELIfpwof%2BwUlCDYUTQ9&X-Amz-Signature=b9348d66687faedff5c5129cb76e21b4da562ef4c804a72cd9da52336ad9f299&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


there are open source and closed source models and to get the open source models we can get to huggingface which is the largest repository of open source llms


so how to use open-source models :- either we can run them locally after downloading them from huggingface or use hf interface API(this also has free tier)


there are different paramaters while making an object of the LLMs or Chatmodels those are mainly temperature and max_tokens where temperature is the creativity of the output with increasing it, its value is from 0 to 2 and the max_tokens is the number of tokens it give as an output, keeping temperature 0 will give the same result everytime


Example for LLMs sample code ➖


```python
from langchain_openai import OpenAI
from dotenv import load_dotenv

load_dotenv()

llm=OpenAI(model='gpt-3.5-turbo-instruct')

result=llm.invoke("what is the capital of india")
print(result)
```


this is the openai code you need an api key in your env and like this you can just change the model you are importing in the langchain like anthropic just two to three words will change rest of the code will remain same only


Example of ChatModels:-


```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()

model=ChatOpenAI(model="gpt-4",temperature=0.2,max_completion_tokens=10)
# we can set the temperature here
result=model.invoke("What is the capital of india")
print(result)# this will print all the metadata and the content and everything so to fetch only the content or the result we can so
print(result.content)
```


this is of closed source models template for hugging face:-


```python
from langchain_huggingface import ChatHuggingFace,HuggingFaceEndpoint
from dotenv import load_dotenv

load_dotenv()

llm=HuggingFaceEndpoint(
    repo_id="Qwen/Qwen3-4B-Thinking-2507",
    task="text-generation",
    max_new_tokens=256
)

model= ChatHuggingFace(llm=llm)

print(model.invoke("who is the president of india").content)
```


this is for the api and for running it locally:-


```python
from langchain_huggingface import ChatHuggingFace,HuggingFacePipeline
from dotenv import load_dotenv
import os 

load_dotenv()
os.environ['HF_HOME']='D:/huggingface_cache'# this is to make sure the cache goes into the D drive
llm=HuggingFacePipeline.from_model_id(
    model_id='deepseek-ai/DeepSeek-R1',
    task='text-generation',
    pipeline_kwargs=dict(
        max_tokens=100,
        temperature=0.5
    )
)
model=ChatHuggingFace(llm=llm)
print(model.invoke("capital of india").content)
```


Example for embedding models:-


closed source 


```python
from langchain_openai import OpenAIEmbeddings
from dotenv import load_dotenv
load_dotenv()

embedding=OpenAIEmbeddings(model="",dimensions=32)
print(str(embedding.embed_query("Delhi is the capital of india")))
```


open source huggingface:-


```python
from langchain_huggingface import HuggingFaceEmbeddings
from dotenv import load_dotenv

load_dotenv()

embedding=HuggingFaceEmbeddings(
    model="sentence-transformers/all-MiniLM-L6-v2"
)

print(str(embedding.embed_query("Delhi is the capital of india")))
```


Now code for the document parser and to compare the query in the documents


```python
from langchain_openai import OpenAIEmbeddings
from dotenv import load_dotenv
from sklearn.metrics.pairwise import cosine_similarity
import numpy as np
load_dotenv()

embedding=OpenAIEmbeddings(model='',dimensions=300)
documents=["","",""]
query=""
embedding_doc=embedding.embed_documents(documents)
embedding_query=embedding.embed_query(query)
scores=cosine_similarity(embedding_doc,[embedding_query])
index,score=(sorted(list(enumerate(scores)),key=lambda x:x[1])[-1])
print(query)
print(documents[index])
print(score)
```
