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
fetched_at: '2026-12-24T04:04:41.096Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SIKT7QAL%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040435Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF1h0SqWvEO6rDsvXZbaUFFzH8Sl%2B%2BW%2Ba87gdT%2BM%2BsTeAiEA5qK7ZJ3byTLi8knBCowssLHuDDm1qYebBhW6tvc1ZUwqjgQIVBAAGgw2Mzc0MjMxODM4MDUiDH55sHlGCFqwVXFM2SrrA2tpC%2BURvF5smQn5VcX3x9MGK1i67h0b%2FxjLn7pKEYb%2F9efl58S1%2F2gR%2FT914zcwF%2BtHZ4G2swczn3MLPHz1pFkwsjR3ukqmoQz8oXx2pCHEUOiAM7iZXFVP5fLJvoqzmwM7ER32c4PwgjXntB2gUjSPF6YEvhw1xs8UBTs3zAFNm0J%2Bg2dZFi%2FwKVWwC1VOq2r9piYuENFFzKgfSK%2FCkiq%2BcBGrstp7mT7CNR6bE7z3ZFyi1g7xxiwEYCYvWfiymF%2BmxIdOZBq%2FtMO50pvC4kMZBUyN0mheNxWBZDLVuiUlswqDc2FZUD8%2BmfywBkORUflNjyVu4AzVJcSq0RJOiCASUOBv81RFMUF8Lvh9%2FvBJCNZ2eCgne03aUrHNEv%2BveyBtMhGCaIS0FM4HlKR5ZK8AINOeNmSteR3VWpJ5IgU0YJxnWPZ8uVCBL2Ink7sdz3Nig4Uf67XEJgJok8FAZWAy2c1wrBqh0zgVCVs3HZDwJIhrIWXX925VSGEHmoBkZnK8MenWvbGUiJ4D%2FnyvoWR6Q%2B3i9E8WOFKq3pAgdRrqxXeECV5iPAA0AeP0brb9u%2FHhwv5lFgMHuQrGvx9nTuEV5RKI6zpCazEg%2FgnhGBMxVwPiA2xFkum5qEderzR4NUbNJuTiVRNA7xcHMK6XstkGOpYB4KD%2FVIR%2BfnNiRirJ0UNSSncRN65suv29QToKEF%2F3i%2FF0fW%2BQ5n28bHrdDzswFzb7D00852H39RIkwX2tZb7Fm4KO%2BDkH%2Fyst8n447MTUBkXGqA1TuvHLRGEkolT%2BMEZRqNU%2BoivTfQvbDmmNMUbUPF7r3DFoQAPOQIdAgH9XnfU8XNAHWYq8hj56ujMBnE%2FkCXiXt5ZR&X-Amz-Signature=855640ab331a952e63dbea8edd1594a0f6e9dcef40f3ff924682825f02157cd6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fd92a0a4428452bf&x-notion-source=api)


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
