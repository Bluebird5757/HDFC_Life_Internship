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
fetched_at: '2026-12-14T11:31:48.280Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RUQI3Z2Z%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T113140Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCx7zIQVovSZcIGx%2B6K1UqaX9Mub6ckW%2F2usVtANVuXUAIhALjEHlibJkqFQNhHAmCcq9YT3%2Fi9FFlf%2Bg3M8D3F1zcMKv8DCGsQABoMNjM3NDIzMTgzODA1IgwLXYM45%2BpswAIgaFAq3ANGcHZDQXM%2Fac6dE72S2xa%2F%2FTQUHFPB5rzoaAYzGfgP1meIg2bk0FWgbUiweMzN4%2Fx4jpr%2FBvNgEa51PaW99NDuiUqv%2Faw2ZbG6oLaq8f71VxQ5PePlPNl0dInS%2BVw4G%2F5mudkQy24evpZF2KRxc3axhabxs5YaZNcGtwm8zV2VQ5DmfKK%2Fyqtfihlrhf%2FYVPxsSNH7BKiYkMtBUibzJoQ6mWm6yCE%2B6dsVwNaJqaFdyY4Wd2UPudsVb0gs0%2BjmLkuAVnunDqZIHT0LOhqB5%2F9su5gT7OUWAlyj2KA%2BWkQouE0DOWGmfIE8lpJ9FTyXor%2FNMUcRHf04pjp%2BKKuADdIWMqt23Qk%2FRmhVqCsfm2HUZ3Q3BDqBQiOAtvF6NBOq2lJ67VWYCSSMHlA%2FFJrX0X3cEtOCN3LeSGsGvbjZVk36BC9Gor%2BweiiAavzkMlb7nFgyDucblfHOAJtfB%2FZWS%2F2hKHbmHW%2BsdorDCloAY%2FTpgTmip4gLl9pc8ncbDxE5Bbo%2FfT%2F8dFUomXxGvZh3i4cvnYJUYVSiofAe6pu0zm%2FrzRmWl0zNtdmXqSAUzVvZX26N3FMsF4%2B0pcXmemgJpmP2wvJWpUWG%2BC8BU0CBnUBDuBJ%2B9q17Ov0a9i58kTCE%2Fv7YBjqkARWDO4Q9jqVs1latu2AM2lqscJMc7%2FNQMLq9IT7lNp8H3AS4d2lbKz7nIKHXklQhc6zzdAMYC4kjldQyaRVo28ur809HoQahdisr54amAElZeWA%2BI4ESTs8vZrJy0Bj6TOlR43xrrOEKou3EQl8W03c562WhCnCPJgOU01%2BD8iYoE%2FU04CUB%2BpVDF02sGb1n9J%2FTl6Y2reJWJiSVmcD1gNJPzYtr&X-Amz-Signature=889b2374d11430f65ad3a93a29a8613703e09472f917ff858ceebc16fe4302f5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=03c34d4f56e43984&x-notion-source=api)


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
