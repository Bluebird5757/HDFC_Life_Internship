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
fetched_at: '2026-12-02T19:07:53.468Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663AAYO5IH%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T190745Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCtnlaVZ8d7lpJUNkINQ1Xtof6nphl2WNf2SV3391f8BAIhAPY8CSQkat4tRXxX1xWv1s3SoXzMMR12NdnEzNo8Wad8Kv8DCFQQABoMNjM3NDIzMTgzODA1Igx05yYw75OhimIVObsq3AMrFtLJGsj2xK1CTTjREyyXSLDBPD6uwR33M6SOI%2BgI3dQ7sX0DZybYSvHoKkbpA%2FxXiiJ7SWsuOzpHoU8bRVtIirj8LnI75KV69No30hkKyYjuLvUiIT1mG%2FTDtx5FRWSKPVXsHOdehGpGFs7P9uUOok%2Bb%2F%2B8aZmQ2WkrHMugNFZyBJjoRzzpHy63NevBueUBPJ8p4ul%2BB88sxdfMU3uRBTsF0Ombo%2BNVVlhf4TyjVgguYwUobbmkiwyTei4VhADDGpnrZ8P%2BU7zqR%2FbYSRIBnQU4gzgj7M%2B6ivW36g%2F5Jctk1oRyon6ZYmQgdLnEQheuXn5j9CEGnJPFzplVlMRby0gj4ICLmwVTi1Fv5fr5taoYSuuitwXGDhlAqDBpGHuCqMN7Yoo%2BP4DQ7UR6iftwlOTYD3fHOkuhcKnVtR0%2F%2BMLhsV1AjPO2v8Cl2H%2B4RSc2id4zISP14HXi2fAn9uByAnVVkWKwA4W%2BCfBUv35ol%2FtatORm6xDqwdRCVIz%2B1J%2FLwDxz3qS8Fc1XlbsZQo48zgUjnHpvVzosscGyeF2Ir0nhQ6yZMglMfORhOehcNFImtwvCY5U8MZKD%2F%2FRZ6%2FmTMc3LfWVd4UxgFJseSW%2BUsyztcf9Jg0njzQ5lUPjDtz8HYBjqkAS3b4O3d4XF886DzhRtwobT2VmfH8B7%2BW1DydLiqvKMfCBo4RBXNxUGjO2wZPJ4YqwsU3QKwbRXa%2BGHe679pFm2foNUfyhX1uTTU7tBwXtKIyBjVdnDxPcnlT%2Ff6s4hizoQVPKrVbTaBEKcPIF0b6fNOhxCgFcOF55wWV1MBmrdz4lOB9fxaAO1yudYbU4iJStZJaQrYCEBBASCIcGuanjkNhxS0&X-Amz-Signature=289f37620d59f5448e5eaf0d04c3a9a246a75c3f0445817b475e2023d50795a2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
