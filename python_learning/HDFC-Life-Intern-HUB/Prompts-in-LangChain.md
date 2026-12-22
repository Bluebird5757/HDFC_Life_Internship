---
notion_id: 3c54fa76-9938-805f-baa5-efa8aea48e6e
notion_url: https://app.notion.com/p/Prompts-in-LangChain-3c54fa769938805fbaa5efa8aea48e6e
title: Prompts in LangChain
source_file: /home/runner/work/HDFC_Life_Internship/HDFC_Life_Internship/python_learning/.notion.txt
source_line: 1
last_edited_time: '2026-08-23T13:46:00.000Z'
notion_parent:
  type: page_id
  page_id: 3b74fa76-9938-8028-a9a9-db4ca8197e34
fetched_at: '2026-12-22T04:50:29.283Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

They are the input instructions or queries given to a model to guide its output


there are static prompts and dynamic prompts but static prompts are not good to use because this gives the user too many leniency and the user can make a mistake in giving the prompt or some misspelling so we should have a template prepared for prompts. This makes the model return answer where applicable and if the prompt is wrong then give some answer instead of hallucinating  


so dynamic prompts have dynamic fields where the user give some key fields values


## Prompt Template


A PromptTemplate in langchain is a stuctured way to create prompts dynamically by inserting variables into a predfined template. Instead of hardcoding prompts, Promptemplate allows you to define placeholders that can be filled in at runtime with different inputs.


This makes it reusable, flexible, and easy to manage, especially when working with dynamic user inputs or automated workflows


WHY USE PromptTemplate instead of f strings?

- Default Validation (there is a parameter in prompt template that lets you validate the placeholders)
- Resuable (make the prompt in another file and make its json so that it can be used in multiple files)
- Langchain Ecosystem (chains concept)

## Messages


there are three different messages in langchain

- System Message:- the message initially we send to tell the LLM what is its role (eg:- you are a doctor give answer like this or that)
- Human Message:- the message which is the user gives to the LLM (eg:- what is the capital of india)
- AI Message:- the output from the LLM (eg:- the capital of india is new delhi)

## Chat Prompt Templates


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QJOXT6F6%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T045023Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJHMEUCIC6t1rD5fhQlYN5iSED5NIZ%2FePw0nkclA3Bnlj9xXRFwAiEA2NC%2FOBf00FxKHjs%2FtPRZm6%2BQzSb%2FPVQ7K%2BzbNNI%2BNaAqjgQIJBAAGgw2Mzc0MjMxODM4MDUiDIXbMji2idvi9BfVFirrAwadHAFjA%2BdOwH%2BVHDlx2pPpwrulU6WS4kDsupPZ%2B78ScPUohKRB%2Fa931k4Ik7D7CP09mJj%2BLuMyDm06CHkFZX2y9t3ZCWtXX%2Fu0Vd7gJ47n3ju9%2Fa9qSLQs1%2Bsofc3RgR8WI%2FNTkWfCiNw4TqVwY%2FsiyDlcC%2FDQTtfTUSqk2%2BeEB6oEayqayrandA6MXwdLx%2F9eJ7yu28G18Yh9bVlUc8jhIBTVcFca4pDp5ee1qXNOH0G9ImRP%2FinZ7K%2Fce9slBCgRggXg4ouTXgD5iIYwi03c9mxq3ngbL5buJ6Erz1yi79LHrEA8dEVGDljTcM5KDU6TwV%2B81694p6kZ4vxm0QeVwI97JxMfdogOhIxhIqIFQ11xKsGBneKP2BRkaTMSS91smBZfUrVriDvagaEVv0U6Vwv6nUAQtqvXbgQTLCWF9YqK7x0DoHogqJi3LWJXqUDoKdhvhNZr5yctn0o4vWq1R4MU7%2FCpQGLYiU4y2Bzuye5kf0fGN3wj5KUuuPYxo%2FpUDwlz8EUljeKBq4tv50T5hbScjKen9h6DlC75ZOX%2FJKoDVe4%2FbU9%2FQpY1IB3%2FpO%2FeWzEgZ0YIxVA9rcn1QFJvL5I46xy67rhz8bayTeQ4Ht8aEaRoCQRepXoIuS29w7c6V%2BTFISHh0rswMN3Np9kGOpYBE%2F2p0nxrg4gGgJCnJXmN9qJ2t9XFq6A8tU7S4y1W18KFZ7mbFmODDCB3seBbcvDquo4jAywEtgiTjoygsiTBCqYOdOAJtw23oPqM3H2UGUUad8U1egZ2i0paAGqeKT3A2%2B0m9Qhn9iVWO2jP4Dq%2BOcd2HOcm%2B2IUdPbcVF6kcnDseIRZzLcJcZY6dAkn5u7e2ZxA6UHv&X-Amz-Signature=40e8b1bf87e1d65f933f5e668d494590360849a44fd4440fc935a70f7b1540f2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b282b862ed4a8eef&x-notion-source=api)


```python
from langchain_core.prompts import ChatPromptTemplate


chat_template=ChatPromptTemplate([
    ('system','you are a {domain} expert'),
    ('human','explain in simple terms, what is {topic}')
])

prompt=chat_template.invoke({'domain':'cricket','topic':'dusra'})
print(prompt)
```


## Message Placeholder


A message placeholder in langchain is a special placeholder  used inside a ChatPromptTemplate to dynamically insert chat history or a list of messages at runtime


```python
from langchain_core.prompts import ChatPromptTemplate,MessagesPlaceholder

#chat template
chat_template=ChatPromptTemplate([
    ('system','you are a helpful customer support agent'),
    MessagesPlaceholder(variable_name='chat_history'),
    ('human','{query}')
])

chat_history=[]
#load chat history
with open('chat_history.txt') as f:
    chat_history.extend(f.readlines())# extend not append because append will create a nested list

print(chat_history)

#create prompt
print(chat_template.invoke({'chat_history':chat_history,'query':'Where is my refund'}))
```
