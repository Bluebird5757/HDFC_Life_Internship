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
fetched_at: '2026-12-30T04:06:52.403Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TWM7DIEE%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040645Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBcaCXVzLXdlc3QtMiJIMEYCIQC0A31LBSMUNV%2B3lxktPeIcYoDCQJJCPt8jgR1%2FOdPu0QIhAIjYKeDfvmkyf6yv3LgAYOjqx7y0HgcToZ4kt8AYGMKmKpcECOD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igz7QFzU%2B7J2FHMPFtMq6wNNKpeHfjO%2FmgQv2s2nDUElG9uyDYYgIG9PBclQr3M9hoaCRPn%2BXbJan2AY08S4tYR9DLg5RjP8ePsDH0wwk%2BpAOHKaevuRqy67%2FXydu1w7kvuigfXqzVu%2F0bhk%2BNrWrXZ89N5szCOkKjm%2F93%2FdxNIDZr9WthnbqcO2jCq025eh%2B917djLh1XEqkKmXdR521RPmdagYC1x7WoW8rt%2Bk%2Fwm1FhtTQb4ROmNnsPH8UN0oQV1u8lNbxOlDS1y5ZvD%2F2%2B4TLVYGABEzNE1CdmRe7m9s4Is8MkOmk2Oi3j50xdW01f66xEBssya3tyXiE7zT04mw%2BjMwt3lbx8XEdlJE0XL8KXZOaHGgezpag%2FAI8zBW%2Fb1MZ1XPYFB%2BXcGxP6uOfj5DrHOdKk0zPUV5uPsGPFFuGT71FmUlsiR4xYpcAjufZqOqRJaoWDqp1h2p8%2BOkyq1EVsdAGL5CtYldLu8d4CpEmSOqrnTZ2M27Fj3VTQ4wB1mdDZOuQI3NXC3%2BwuTAGP7NxgruzZncH8UQt0Gk2bYQ%2BOM%2F3QByWwFaMc%2B3a7XXuOEIYfuhiUViMLwNp7toa%2Fd%2BUwdmROGrUN0BzQHt8e5dMpRC%2FE4uqQQkpnX9Vlckc%2FZTdAzW3CbRwZcBu6pSOOOGd%2F6iXKLYcmyeezDt6dDZBjqVAT%2BNY8AdvaX8CA%2FKn%2BdLROOA1dbNqMyqe%2FIzcvnWHu8MlXTug4Q8LsguckF%2F1YN%2FG12piFDGmdB%2Bi%2FnOUG1KK6oPJbNjxLcTOhUAgBhzt%2B340tLw2Z6utCPU0Z8qgP0dCD9D0s6R2u8d%2FcGTEV9QqPw%2BEdrhtrQpxLycrdoYRSlsnBehb%2B89juGerfAgfefmn3cGDzxT&X-Amz-Signature=8f39f214a4306de480b76a8213eb5517658a679f284f8a373d14f4ff7746d22b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2c523a04bbde1541&x-notion-source=api)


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
