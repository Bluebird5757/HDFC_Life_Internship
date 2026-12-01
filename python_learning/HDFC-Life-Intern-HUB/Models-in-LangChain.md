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
fetched_at: '2026-12-01T12:59:48.607Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SI3SLA3R%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T125942Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJHMEUCICwKNtoYi9hMNlg50KC5tWMJ9HT5z0n5A1FrEsCWrOm8AiEAvNxZdmOJqVm32KG%2BIWQWPvtc0Cgsj65j9moLoBwEl5sq%2FwMINRAAGgw2Mzc0MjMxODM4MDUiDPS%2FcOwxNLZZBm2W5yrcAzIwgVf3L4iS7dlqi9JoQ43tTtpbYjLx0NwKhH7xXCdQTOP8l8AUCMeRT6wOx1ANE8ObjXqr3Ag%2Fq5lHCqybZzwej4uJk%2FsxGQcEU3zzDiK0ruJjT8Xc7rYn9%2F5rpqLSXCtKo3%2FFUD3Nz7Zoc0g6SZRJ1bpvGMmSA7i8mVMJ0ZxclW0g0ZNO6cTGSEr8hvoWBe%2FmpsVvt7UKp%2Bax62SQhFt7NHPPvbwB1pYYdhF9HePs6D8lA%2FV0hP1dR%2F%2FvQIi9lQFb9852wVXjlU4crgPPrpl21XNV%2FbhFG%2FwZTUh1XeNOWVb%2FBWq6d4U01OmYQrBs04t11Ops6VlebfmYQY0K%2Fme7e9UPdX%2FBA3nQfVlYzmWnV%2FHBQ%2BnU9wL41sVnsW2nfWYWcnWJFdoc6NCzDXZa6nJO4Rb4%2BC5zW%2BtigGyMM%2Btv5ZZ%2B%2FmmvnALcEJzcDFYG2OUu8BJb3fJRJBjcYIQ2e3cO8jQZ4H8D%2FsyrW2eTD2ljSM%2F%2BUBq3c2L%2FdbqFO78GOHp7wrBiaWLPXCe%2FzAqdF%2F5WkNo6DkaoZwMFj0Z%2BMO5pDXd8hWOgzLwvns5GoMmLy1bUMHWP4Y3eFoW5%2FcmHu4ggFFQ2LKZkOdjbGC4buPTJf83bdQ%2FuAxdDd9RTMMj9utgGOqUBJ9mL2GgtF6Eab%2FLRa4YgWgeqyDWkhjnbUr5bjLrC8hioOmPiMDPKbmEn04rCbMQfj89lgkeTOyTVAoraTKQJne6sh%2BvTpEh58sduZYOa4%2BsNBtTX9cbK25niNXYJJZWOveD5dANtfHWq%2FwZuxz%2B5C9TXScuS%2B538DO8YudVYK4t9doiSDbQHVdN0LSvgx3wMV%2FxiQUqkS4TfPxby2otRaqTbnfLc&X-Amz-Signature=bf3e8fd79afeb93f26d9300f49ed1d676781a873ea3ffa272058759b306b0f2b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
