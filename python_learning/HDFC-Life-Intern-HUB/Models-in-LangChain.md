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
fetched_at: '2026-12-07T05:09:35.612Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46674R7BHLH%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T050930Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCZzoqbHmhT5LZDAp86xd9KBwW7FzBEuOp1v9Ds6rjuYAIgYoJmTR63jHihcKf8zkzVLAlHq3jpWVlCG849vss0NJ8qiAQIvv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJQ7h0uqPQHBP%2BMkSyrcA94KHv13o8rz%2BjuTjYhDXlAYoiRpOO%2FqPDRaOCi%2BYEVITnYYouoIWih8pevs3Jwlm6OXmX7cacoZgsl14Wh9CNzqXiWEKt3Uw2YozQTVEsvLjF54gEP%2B7GiXoDpGY7nq93r6886K4iCEd63QKYoX9zvbwKLFketvHvG8cPPbG1xvhsDPK9G8EU69ysneNzrz1eWbeFQ2NfS%2Fn%2FibntFLRii80Jje9TiAgKoNSXXJxuxTBJT93MYHqHfEnLmpcchoLN9M2vHbLp9r8L8%2F4zzxDSGyfzPvGAE5%2B0XuRcceXxtiC6%2BPvAy74mA9OejchTNcr1vEjEEzq3IkUaPknndeN17wFnPLvblyxI1GYYa6K3HA9tJeDbwzJE7E%2B11C0z4W5L2F8x5HCSqxSjeG3p%2BBCFJQRiij6NFbEx%2B9IGn0NMo34zWSM36aPH%2Flz49nBVswbevs3CXLmF9%2BMCEEGlsMbNWX8swyp62683X1Yum4vvuVZjtkVNtkx8JSgRn%2Fwg6XkKdKj14G4RwRPCyhOpSgcpg%2F3R2enWHFA5OxaNlUYDllZCQSWpMdfOKM5gNOrUKK7%2F0u1YR55YxeTYbwnKAmBjhvTJyo65lu9bzjufjRfBnbRdbdRM%2BC2%2BPnBsaHMNH92NgGOqUBnSpalAK1HkT7HvaT%2BFxfP%2FYXnhcsVrLf%2F7AU07EDDolz7h8JGCaEGrU%2FFw3NxUEoNxK2QRa84FBLaw2fX5E2WyrWiddEpgZ%2BxLxSLftlFNDTb1S8NKkEdokazlLx4ZFEreBDWZsiBx6N7eCWgaKN0%2BckGGlPLJw%2Bt4wiGGFI46NfgyCjNb3S4ZVk2qm5znpIg4n9FkTUjMBogBYsIze3ef8FvfvJ&X-Amz-Signature=15d10004c0c9003c8c585aa1b1f8e1e7279145b96d802c2c14c6c1311e82c185&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
