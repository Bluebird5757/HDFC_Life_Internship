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
fetched_at: '2026-12-18T03:10:29.039Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SWCJ2RPG%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T031024Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBCvAhn6F0UKLdk4ajlDWX3nSSsaPLCADpnARFbmqkS6AiEAhlVXhn9mzuKuK2lwdNx%2F%2Bx4fn5thX2zoLBranVdGvzAqiAQIw%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDN1bLuBesLN94Ro2circA7a0la7UuzIcDgsu9C8p0gh%2Fv5lFTFf6WZaAzxdW9fi9rjwmwyccDdnuJSZTcGkuvSk%2FiYfNvC6bwp5BukHeijAQpxJUyKOreI2HUd6%2FiL7XfYjAAAtVB%2BxR6fZ4z24Fnf5OagsrY6sBhJAK2W5aHA855fy4HEICiWWdpDXnxUfOk4o6oBfDKGxbglx0i%2FBztbc%2BeqdrVmjLklFqLqalvVUINO0ENT5jXsljVAqjGt%2B323tUONPx0VM%2FpjiE6gDQH%2F1X%2FDMgVB%2FjO9HVXe9KrQVOneLsNTJkc4YsoO%2BCi4cchX1SsaigdXf97La01l66DA0Q%2F0yephlTBGsLkEJfrl5RU%2B4kGAf8%2BM761hXP0BHbWuX1E2y8sPDyzEGherq7pSPVgtgPtSCEmo4kKSkpQyHpQFHNt06OgenJQ%2BZWznwcN3WYYXQ8qVmLzeOmX4zXSJSuGt4ORaWbVVdDFjRKuxm68qcIUHpG6AclCqiFQJwNZDKoXFwOfvTC7CKoFO3C%2FNseO%2BHaUO3fZudULkdCf%2Bna063%2Fl%2B4NEKT5jn%2Bugzopq4%2FlYoQtF0h62NGsZaUxWoioqTQGJUoXixbbrXbaA2EQXTal%2BWQBC%2FwTXdNEeqpgENY8%2BTL6AZ5NhtehMJCzktkGOqUBBkvyLzWzlneH4j8MXQDqd3CTohrNx%2FE3lJ2k3zgId6ftTlgdtGCGYGX2KPSxoLdjIQOAgjoA%2FBLKIPrX%2FQ25Oxf56V42lTHSzPyVQGE85n8KkP5cqSsVkQDPREd1DQjzGEabkUV7yQ%2BvVZ5Pq%2BgctC3WwalXlHLN5y%2B6v3t%2BlO23ZZLqmO%2FjSokrXShI%2FGC8MuhTOGxhLRMI10B9WtX%2B%2FmIEt1%2BR&X-Amz-Signature=9fbdcf7ac93ccff23abe3a8f4e70524e1ae2a468bb028854beab2171344997b1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2a36141ab49f839a&x-notion-source=api)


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
