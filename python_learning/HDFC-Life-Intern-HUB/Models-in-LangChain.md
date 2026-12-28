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
fetched_at: '2026-12-28T03:52:38.517Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46657BBFDU4%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035231Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGVTQDcDB%2BtMoBE%2F902mRpxtB2ahyhT%2BO7Qu%2FlMqxy%2BvAiEA56%2B16PwBj8G8Vf2U8Ry4ffwDIaOMccSa%2Bq%2FQBecFvsgqlwQIsv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDEIFlNiF5C4rG0CEiyrrAzPRkpyz27CFgMJaDVEnT2jjJNseCGwiqnv3LrLPVztQeetmJUmFi6TMQ2qR0FzH5tAd%2FPOOFfGH5%2F5%2FipgMNQVOeH5EOTsScoAy2OYYU3qZYg6CjJsg8OzTYS1UVYUvKte3SFqspLc0Qfm9bHPndeQJpLTIs%2BTeKpDbB6X3agc6OnNnW3a6FDIx4Yuds7Vhm0WQBQ1X7%2F9v%2BZzWJTHteSeNxis4BxRElulMIg789d4PkYd%2FMd%2BSc7ZFSRnEwsSem4p1tm3sWEsXeVomNyRyv9rN1AanjtukdAaIiMFKicHhgATA2Dv3eA7PyZ%2By1wi%2BqR3anSJZSVBT2pCo6ojGJ9i3brSquOV6qE0hFTROezv22x389u%2BWDPZmb037W9sMLZ94MRyJGslE9PnMErKJHdZ30oXV%2FVzDI3DxcXq%2BtkuUxlx7hKk%2Fr1MSMn7yo0Lp3xmwlxjZszzMkSyNMJnzrhPc%2B4T3O5AXiF1aNYxgW%2B01wT%2F4BuN%2BzQRL3sSb1pXz%2FNfoygjV3EROvF5%2BjQEl6ql4J8W1dijAcdbZZNub1yZoHiLGDv8iWaIfGwLSPYXJO1IYqt8cO1EXlct0Gmc3AH9AyBg1wRCHQjLHyEp2nzO%2FLkYxwPUX%2B1SBzMCkrBD19gkb8eHp54MWkH2dMJzvxtkGOpYBKYfniKBXus1RnYiyBaRPU4n1vygEEQCHY%2ByXn%2Fl56di%2FmvFf0DP%2BWGTgA3PA5JtD3FipxhOLNA6CKHcUOyQvyl%2B2XJNvDk3rrZr6HOtvGZdgIjDV8cJ%2FagucT1ODihZfQHdI%2FqAPvyJNRMKgY%2BBUIT4Nr7CJqLIIzt5n6qmgGx0o7960%2ByNacsa64v5QQaDCcCAD90Aq&X-Amz-Signature=65afbea66b74b2e246e43fd9409d514923d58a34c517c152188c9024ea8e0868&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1dc91e6913edf790&x-notion-source=api)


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
