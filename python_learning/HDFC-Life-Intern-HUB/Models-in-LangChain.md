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
fetched_at: '2026-12-22T04:50:29.029Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466U5PK5UZG%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T045022Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJIMEYCIQCMfxqj5l2iQIuyptlukKzL%2BcCz45K86yWmxHZkf9u6VQIhALVfADqR0LnEBI3FhabOO3S6tmI0UbRTWBgiK87U62LlKo4ECCQQABoMNjM3NDIzMTgzODA1IgxrruuAqYBX40dPYx4q6wMUCGAFI2RKGts03ukp0hZN7QSq9QkWzi9suk3f3Fih%2BkSKi3yYjuyQVqmeE%2FBa%2FTeiEZrv%2FJz65jGOeFJmHWLFrxkRmuYGlEBY8azjPJupBh9wRTtDiCtp0djG3Sao%2FP2Fktg0VGnLixGxVvRNx1sEPd62MZMF38TAQj5OL2kbfkMxPjfx5eefcmi7UHunMPrtox4BVg25D1kOgZHxOjfnYd0Sj9J3d4STNL%2BdDmz5n6SlwqOLR5vnku%2BFsuPqi14BVdjYaiKPQ2qqQs5ebKV4wttt04BbbzH8n3e47PJ4gGEt1VNSs3SKwUliDclnl3Bc5GDDD7FUFlhjzOrCbsGgAcian%2F%2BqK2s%2BYLDYUM5l7RLtQ%2BxyffcWaenqL4UDfYEGISnC3eSf9CMQhQeZi4d0L4LL%2FdgI8AZBTy27rDJzxIDSCQDMgwdd7yAiRUTwPLANc8kTeGwXoy3Am0H11ihv8YOOxV2qfa3CesXaIrkwMee7xjnpd0WfC2%2BNcJAH0ADiAB7ICPq00rfHVakGjY3lPDGPeQ841PyEuFfzKwiGJWVD9WntohnrZiCswcIVXnbGtIHqaLON%2F41lD3c%2FOX2jH8QYLufwVbR%2F651XEQfoKipbWK0XgCxiHjGoIrRl7iQscePGkXoECLmnHzCuz6fZBjqVAd7L%2FunYtDA%2FlzLEEWYSjczUHGDtDTh4MRcuCl9z1xI%2FN483%2BXl2xyisz55R4WCVY%2BGkqpJVNRhT83WEvFm2Kk3qxMELNHWQCKKAcFLJU%2FKBL6MDNFJyh8tQmRe19BVY6QHzT4QYac6%2FZ4kxAAWIt512VaxuGhfuN9ILfXr%2FU70thy443ybhmllUvhsMnJKf%2FduYQBzK&X-Amz-Signature=3eca88b272ad77877f3c37dd090b487f59119f6ac617db885aa911120bf9da92&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8cd9767dca4afa7e&x-notion-source=api)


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
