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
fetched_at: '2026-12-17T03:53:27.682Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VHHSQXW2%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035322Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIGX%2BCdxtUfEZOy6y8WbIo3jjoL%2FKLuwKsvXkHixg54pbAiB4CRlm1gLu7TVXv7CYicMBWNBsvl4o1NWvbWCH3qL0WSqIBAis%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMHi5ifG8a18imSeh7KtwDzwpwkJ%2BVOlWBfl9sWJDZPiIB%2FpHMdQP%2B3kFP7ntK%2FnZMjOesKdWV7F5%2Fsb6fPfa865AUa3Q2pP514BebnbEpdB36GdU3oBTDGFEnKLYs6pGg05%2FAhUFlv6roDx0Mbq%2BHSaGVhBMjiDBE1h8UOKaOvgQVjgx3u00z7DV0pVcDwYSilPO8qCdNnP3H5pGY9ZRznYfW%2Bee1%2FuoVK9w%2BneBvb4canYDt8pR%2BOt9CvFMfIGZKblwa86TBlcf2AnWG4VXfb5afMO3klieT10KPKsLI8rR2fTW9kgn5sxnn19whTejREBioIcMvMV7pbp6lj2VrBCkJ6B7jTgQRWOCxTEsNn1jBkvN2off92xw%2BiAVy8J%2BXhnPKrFGkb5W0FOM2vi50%2Bk8VuMZ4nvhC0tRCtz7MNoFXnq9e2zcIQIAmgx0yDMb9N2XKNy3AYnOiTX6NP2GyT9PvFuFSCn4ItWfX8C9gE9Z0iEu2P1SHPZ7t7kBDLXIDUmoj1W7HPfTl1WlSb5vDfOZLPdJ3nOefWiFB7VkJKodNcBRZh%2BAUe8KbcA3hOPTBvFDODGDWmS5mrcxD8p2dahHQeHyLLYHE6EUv7LO8H9qY%2B%2FpP4eh7qwGFO3LMB7jp2PHx0dCMy%2FQv%2FCcwtp6N2QY6pgG1AI7CNuLz9LTd8Y%2BSgOJeLvPpdQhKiJYQkTWDkE1HYZbvnxO3JOot9o%2B5OonZgqjE5mrmgBcn%2FuppEA24vKTRJ1woH3QiDTtqq9450s67bgD7REL5REsr5VDVfjJR7NK%2Fjnaw%2BFVegG7DK4GE335TwOwadRMj70sMDyxBrqgsWzBuR0BmRNlpJDb4pKSSBwkmO1lodMJodANHxO93bg3bo6T0gjrF&X-Amz-Signature=7716cabb36b51f162d17d5a5f3511cb7effb9cb5158efe40222c9969d388c1c6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4151d6c61ab3f4b6&x-notion-source=api)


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
