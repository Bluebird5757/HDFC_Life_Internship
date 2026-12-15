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
fetched_at: '2026-12-15T17:36:09.679Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

## Language Models


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/e4bf0e3b-35cf-4696-b5f5-4630dee93204/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V3RCFHWW%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173602Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCT1gB%2FDNfu5l7Q2eXGuAkSfoEA9tQ6sVqDXegHoNfOJAIgey6f29ge%2FRQ79lm62BOhrE27mKbdzVGZYPVYgp7DvuUqiAQIif%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDN08TkkYQIX8pn%2BBXSrcA7H4lwXjziYroHo08G2LwqWYpJ2dv%2FU%2BI46%2F%2F0Za%2F4rX56tvreg9gbWJVcQrMsjXR7%2BPOkHJm5l%2F%2Bg8xgmxPkn3x3meEOftgBpnvAwS1eDmLhStR2fxPQlKKqwIU4sJA9ImC7KMNOG%2BqKWCsmjEj4ylmJ6%2BRv7gu92Dt%2BvzgrMJ2AfgdwnswFHdPRNtSBdZls%2BMel9CMIB3guEFih2X35SJKd55OuF67%2Bpq3JiiHTAtBg5R9p9TAg%2BqPC%2FSaSyLE0kZZDTd4dIrnP7Ir2cQlDXo4jix%2BYKrBCtd1mkt6crKm2Z%2FdHL8NVbPey3dZ7XlF%2FNs4%2BMEy%2Bn%2FXScob%2ByC9lfgdp7hKSYmzbfFX8daYNdrP0rixnKTdfWAtuPkjhZgZZgr3InIqRCSaAnCoNgMhYX3c487KZZfKFdOnB8veyAMOw%2BmSZgA9jS3zCvMAm1vmDeuIzk4yMcbgAk1xZFC3z%2FBMxof8ADIJJQqchBhP9%2BD%2FL%2BEvLSJr%2FKFVS7ZiWwOugytopdmbkjNDN7aMGwi%2Fs%2BWKRvDVLmC8DzzOlk0Qu2w%2F%2FbOxPiv4r9fUNvwIqC4Nmrh%2BCPmK8OWCporBFyhm%2BWVd5qpXhKr2gAQrT42PkNoVf49tJ89zg7rvMmHkMLTmhdkGOqUBTX%2FSFiutUaJzfBwChL3cpT8AbsewdmMakMLXvjgUo5qpnzb98siDSIbx%2BsvxvvJzqEX2sc01FazPL0b822%2BFM%2F2aDts46BwIAbBGhJ0SjfO8ew5gjpxFXCnjtFTg1Hf%2FaSX1o4xhF4xEqdWpgHdr%2BMnP9UchdJEMSxBAmcdHqxrNuHeihMSjWdGtm2c%2BV6bS%2BfaFarLYx5N1QWw7UApry53I%2Bv7D&X-Amz-Signature=0d1521f481959a1959278867dce57f4455772e0de468f4bb9a410d82adc759d6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5862590628977f9e&x-notion-source=api)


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
