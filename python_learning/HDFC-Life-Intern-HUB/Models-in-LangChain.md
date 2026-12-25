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
fetched_at: '2026-12-25T03:50:49.241Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WVQCW5VN%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T035044Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCID9ct%2BfbP%2FA2On7%2FKeqMQpC%2FkhKdiCpG34CmdPcG%2FFwNAiEA7e7143FF%2FZubxd7exanYQorIddrrnqgc0rRsLBlR9aEqjgQIZxAAGgw2Mzc0MjMxODM4MDUiDIqDLlz9GsVuiRCXQCrrA9%2Bz9IjCWFxmB8mudai0cCsiWtO50oQiGm%2FLCE3SMi8jcC0euZ558P09Kl%2FqiP62a1Bg0ho6TXM4Vwr6MpS42y%2FIyNBmscx9ksFnUQeMBYzpPYEkjmWaHrRDnd8twSjEb9rZtPFFhjCWVxDz%2Bkgue%2Bkm2ABhwlGgqjUHl84%2BJ2REk%2BwDnXxY3ybAHbwJ8p10P6IoWPigOrMpbepRXy0a2XBsesnDnVdnfROzDX%2FG2%2BgZvj%2FuP4%2BtvGlR1EzbNDjp6KnGvSiUdaguKXiURu%2Fc4XQE7Kgdfi98ddod1bVmBFkYc0D4aZHkSKHkBaAuA1QLeQrSkgjc2QJXgcpoCEvZ058sUWqh5o0waRVhzVrwZsWdrhFRNSsmIkKdaSILo%2Fpu1%2B0630ilMk61FuteXgVXgDvA7F6ckqqnu9fiz5Puc6tR7DdocKvFFT55v1TA9%2FVPc3Rgldg1XzwiMiTf4IZq88jC%2BPStZ%2BXC3affjCZrFx2dGvIeeGytN3F7aMmV4LPVu%2FhzPD8wB46KM155L41ugzWpSghR6KImFoKzCYVH68IlJiENqHzGOqY1YUPve4I6zgAan5If8RCU%2FjGC55MEjGMAMm9%2BcNhUroBjxfXun1PraJC6G5ssk%2BWXLM6qeiK8%2FrQ4puJ6qDwmyHu%2FMPW5ttkGOpYBI35j5U6YJMYYg9R9BYtZZj5TB6zk1Y3nDGeqUkCaTJvirtwFqI9tBGuSZ8akfwFeBVUuIw%2Fh%2F%2FNdO8%2FKkl0n44PN2MaV%2BK9LUyygjRqdr%2F0RHuMLFqLqLHBE0kmOSK61NVClcMdudDT7OCMqWp%2B5XrJkkjQoGsGtJk4AQk75GIGxv8XGkVkBOzSELvzq7maM6cG4UPta&X-Amz-Signature=a7feba73bd2805fe5adff5acd011d613b345cba1ce0b2df48994ac880b784815&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=621d2cfd4f7b7fcd&x-notion-source=api)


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
