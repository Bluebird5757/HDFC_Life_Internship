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
fetched_at: '2026-12-26T03:48:27.277Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WTPYT6UG%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034821Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCICVhOVuo4T3gqtZ62En0JloSGdQ2nncPzA8oAVvv842nAiBHkkfpnGPZwR%2FT%2FzpI%2BR23Q4lBzY0c1Hzt58RZxhfIOiqXBAiD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM3yCAnSEI%2BShHyBQHKusDAXTixnMazaVO7zgIFyuO4ZUHR2WwzS2t2xFCgfyQheSoxG%2BuXS9ZW2ml8Rb2ETF3X0pS9j58Wb%2BLx4l3r7bywU3yKGDIjh08dKGyf1QLfYYoXMQPLBXoFz8rQSA9ndmm64z8UeEFFyH6KwTcFlyP3wavHqmQXiYbgnVTtOrwzmDnWN5LX5%2Bx74nZMMkaiwG8SBYaLdnYup6cByosBQXmmE%2BL8NzcjLu%2BCdUw%2F%2BN4v7tcsYjobZRSA9IYrBxTH6KJs%2BnmtusI%2F0zLVQOlcdnhW3VXd5FLeoCbSAurYytktiE892UUid3TuQ385TPelFgiBj3Bnp0hQ9zQYEeGpsstjihAYnF8j3BNQ1Yh4AbuNO%2BIRcZ7MR0ObVoZNZKuemwXy%2FDRd2%2FQFZonrjRZLOZEoBNXt%2ByPNvT5BtNzMAts0ji5%2BoXPgQ5nNSRezbI8UYp%2BCVwnL3TH0R%2FKkLmDepHHYurJOFA7FIl8MpPB8cT8hxl0w8tMny1WRgJm%2FKRyOlTiaQQxC7PvOszY4uUPYl73AzPgirisiIxkB9W0e56trIoMp1%2FalfdT9%2BnszHZ6JDeyweow%2FLE6CAr7Zxs9b7lUH%2BJq5Gmz1T9UVrJXvu9K%2BfGruMLqofbRSaqtZAphPrs%2FERVrYVpi%2FL2QcLcwhOS82QY6lwGbL%2FgKhLUbb63U%2Fgz8pWgqUPu7g9h2qYrHs9JN07GXOyaJXlj4eAnDfLEPY8joQKd4LQPmx4bGm2SZVQ1ddVjD9IB9zUI0eQjdVtsgXw6mGc3m2YCUIPAX4wnJOOyId6sifzmKK0K3CCTcSzv%2BCWCxmhB6baLsBQ%2F9x2pngiJTCJ8TEvpdfz8qyx3wmoILwEUlPPCG11b3&X-Amz-Signature=a3ae08129201e7b3d2e4e541d730ed1b4a3742b70b0ba8a49f726e5c3155c978&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6fb5babca94bd160&x-notion-source=api)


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
