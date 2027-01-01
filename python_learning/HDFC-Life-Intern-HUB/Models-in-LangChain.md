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
fetched_at: '2027-01-01T04:37:29.174Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W5WKFC64%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043723Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJIMEYCIQDn48fLs%2F48n%2F5rhR1Zv7B7HhgYo5WeGTdb8qrlxQTHogIhALJaOxGJ1gSWQYVnBYypxGRG9mjT9IX8OE79sQjRJex8Ko4ECBUQABoMNjM3NDIzMTgzODA1Igw9ALXXJNrvPFQL13Uq6wPR8gxwItfPO%2FDgFXromPxdTXcU9PhELInNsbEErWzTIhqJs8z7GAKsDdtVBFJqeJJEIFrg1C7IgOAKMLVvRpxjYM2ri6%2B3CSXs7Ln3L%2BK3adF%2FqCsQ%2FgAx3E4Ck2rtLItiF%2BjpTsbPrXTt6sk%2FTlAAz0zFs8uZZkSwzEkHr0Up2jzhZNKGSuRDS0CYvEcLFmgBMFlSulgZZ6fdEbDkeYBZH%2Bm7mG%2FjqjiZQP0MBiL48ZUQYgB38tHT%2BHw%2FBI%2BAfD4TgQL4v%2FbC7V3r0EW577UvABZTtkF69KRNa9cIJQTZN9bFI42ByFcpZ9q28oYPDDmWwsMgaNbWAmz6YzMaONvh02HiBt%2BbxkTHxwL9dV%2FmfqyvUCHqZpwfwFAHwBZjzuNT9jRlYsWoKWm%2BDABiXmF8dCNFGn6cn0Pl%2FaY%2FPXyWSTr6v%2F%2BofMO%2FbmBgqmd%2Fguhp5tQwlisir6Ct4XWjzouoia5lTtzwEtzZ3w6%2BAHOsoQZj2KxzU8I0ie8vsJmwJOxI%2BBoXCzuXLi7FqN0bV1Xfh1kUJ7IWy4kqrlrft5ylc0mi3mDZudjJVf95oojxTlAXFtsRRXllxTkbwJSQvPqlAIYsvYzeOY4eqRSH8kYw0Bkic3yVHvHZF8qlXAxfSqg4gM%2FjhTZzcs2DNzDywdzZBjqVAUo7yPRjXd%2B7EM1OwnpKQ8NDZPf7lVuV3mXFwsDcwkZzqqd9AEwvNYoAG8Tqfs7JdqERp41Od3i3%2FCjLQyPcB8EPYq8kK8hctAjmNRzl188vrsMRb1C3Mn5T%2FMbFvtZ3OQJc6jKjhL62p%2Bxia9o%2BZdw0iJM2w90YbW12uHVrDioSWJ3uNXoPbcLjQLbTSo7yWiMsntwq&X-Amz-Signature=b06a3b747c87a145854a85f68634374a3151eb21e6ead3f85b28e3f5d444bde3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0a71c40f9e7d2a07&x-notion-source=api)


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
