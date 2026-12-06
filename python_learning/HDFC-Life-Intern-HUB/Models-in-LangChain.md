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
fetched_at: '2026-12-06T04:49:55.527Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46674NTIBPF%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T044948Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBkCQtPWrsThwGF03%2BHx%2F4a%2FIDvBFRUw0eotM64KXGgeAiEAz5ygm7pgXtsXh5NEUMFOZl2eO9s622MRC3t%2FXJExn2gqiAQIpf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPUlWyZDFs04%2FnCzgyrcA3pDcidCCcg7CHQCSR2AYxTGG1ijnUt9v7AT8wQ33LdOzNqSJ%2FGDYk31xsr0%2Fuimp0vWAv2HOKGKmRGDsRZl9aeErRzlIsL4jmhkG%2F2kGdfnXNqul2RdrnjiPtevysBhmpu75ojam%2BSBwPu5ukL0vlVKfG3dHGVyvrOsAPDmUE0%2B3VqPzjNixlUKwdbRgITWhYHOW81XUdczv5BlPxKFFbzYJB3oN6TpNKavyLecmAdoXflfJZexVx%2BufOMLTcWlKiHG5cSr31JZPsWW2eElyrzYA0wDCpqR5370islhvMsjRsg9LmWWvUeKLTRquz6FHb3zHzgrCUIskBHLJEhn8NaVujvaSMxt%2BuQMBnuseB1d9mnHLzgawzt%2FT5sKcDzj0AwP5Sv9niMGTT1xE1hmzRJfOdPQ9cp2IFKfjJgUtyY8FHa7GyU%2FyImf8kKXGxzxC3pEbwG5OruexMkaj1H9nuh%2BC67tkuc%2Bf8JZF1yx3TDgpStTMWWf7d9fHjC2XgfoBpZApltdq0yyIEe780211gYz%2FXDInHGVY%2Fj98GnSBX%2Fjpb1265AJir6Yjtgu66cAhnHZjfFPHMmW2%2FgG5PVsh5aMl0qeCGq%2Fo5imdKNrFvD5xDe%2FWAlwq7aG0Uk4MPvE09gGOqUBokl9EEUsF3Hl3A%2BLycw2eaq9Am%2FRWDAJfbpo7Sf68bi5lcESnYZjfLP29FrPiKprrqnKfvyJuvj8LqZ%2FHL5k8tYNGuIinsuk3jvmHzbBihcqgNeHiF6Bn%2F41VskhMZ9YY3BAmUqWl0VWbVvwdtURKOnk4RglWPucgfk6EGN09EsxjlQuljcA47Hi2FsO%2Bp%2FoF8t7b5HfP9Ox1zGUtBNfWhf1cV2m&X-Amz-Signature=8fcf8e418029d4ff2a26ca9531910b0e7880d91d7c602b8e6342cd6804bffe2d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
