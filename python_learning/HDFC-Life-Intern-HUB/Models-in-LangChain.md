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
fetched_at: '2026-12-20T02:49:01.591Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666TLE6BPG%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024855Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECsaCXVzLXdlc3QtMiJIMEYCIQD3RPvn6qVUBXViLGhRq2e0a6iniLNzxN4ObnYw8qLtuwIhAOvyViS%2B6J024PYDoF%2BM0%2BXaWs7IZ%2B%2F6WepAxgtA%2Bg2QKpcECPP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxC14qLtYOXsJ6xeAIq6wM5q3w5GejWthdAHWjlSqLjuJhlH389YQSnvFI36zxcmsgur7aBjvcK0yEbIQU%2BsVnV7ofYjhNfaxIz8i8uJOHqjAnop5%2Fd1EO3IwVTy1Xr7vNmTuZPnD0CBf9fhVZuH0Y1MFfTcVACiiE5O4PRgRjxGMlsroFVToIRaMWhXrxiuow1gHv2lttpCeL1lPKPGm0IUYgx4cWg8fU11Ra5JbT1le%2B08bGO6XdHrqfpHC%2F4vWvbFaumygR9kFQfoglOgJyGh91CMqpGxjqd%2F23ifwwo6u4r%2FNpmtXjxM7zpyzM6vwL95tGHwc%2BymLIH0x%2FILlmDo3iUD3Bolf37%2BdQsXa4fvuzae97sVTWaY%2FpG%2FoecQYfSUIDJ%2Bt%2BJCCAcwF7k72RjNwyMGGN6Flp2WnynUPtWfl5CmcXavXu96O3OteBAPxkgBhp7tt8xh22YB0v12683z47SlP3ZXJ4Fh9jvQqlBtkrOV5tL4L%2BbdMzAbERi%2F%2BoWRPRGipHNbvP5ZX6Xwus2BdynTdeNII6gKKmU0ZGF6WxodqQFWIY18qU9rEfHBZkTps4eFcMe0fCQ8aQZZhSl%2BMtKV6pNwDBi0IQn3hQ3AmNVU73DTBWtcrzJu7PV8MnB9hzK%2FT0ow1pu388w4ntjkkUNUwNA4GFUHzCV%2BpzZBjqVAdlrfiQAurOZFvX6%2Bin8N8HeIPGMOO5czgQGRlufoS2BO%2FkTYWmE3hXtEEJYp4ji6FE0RZ2E4hikMy5UDkVsDgrOUpYnMq07VT%2BHrkWGnZKZxpbqgL2CfrXoM2EgXwxE4LS4uDy6RHjM33Jp4rRHaUEPc5p33Hm95l0yhIUzoSofYyoh0eBx%2FnaiYU0JQhOm3J2OI1kY&X-Amz-Signature=7916cc8103c147de2c4e96fa3b122a2cd10b5a316a07bf1dffadc23fb8a392d6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=53e93cec14ea5d5c&x-notion-source=api)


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
