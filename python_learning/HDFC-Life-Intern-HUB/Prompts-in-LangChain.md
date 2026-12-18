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
fetched_at: '2026-12-18T03:10:29.225Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SWX657EE%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T031024Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDSoEGU0XHY0cDDTDrAUWu137qPQq1CbIxYPoZhmV4nuwIhALXo2Tx%2BFgT7kCN%2FECe%2BzbxZf5Dh2Ynmyqe67woY7k0lKogECMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgzDSCvOuh5sC1PBBVsq3AO9DIRRLguWBporbFsL1isRin8YJgGAXBqdnv2t419Uthx1u49shKg5wqgPQkgl11xw6s07TjMCQDbz0e5XJLHBZX1tkR64UCeYTw8yTsTscneoL9Hf40UfQADNQov24HKNUHVRwrYHQlmAtczDSTAikfiN6gdMiVIMHI5qhgcRWt%2BaRU8U3eOK6SoDR2qVi7JmvPmYegWCWUYY1A%2BQMjk%2B2I7wGeCby8X%2BDN9D1cvcbEHzbjB8n1Q4o%2Fm%2Bc7BDaze%2FDaeWNVvuSGP2W3liIajzqVuD4%2FD4HLQ%2B4m%2FapwJbYqIDOGqROYLvnyKqoYz0hoba%2FHqMIuWTSTph0W5mgpb3XnZrBnDs2ZtRj8MqcfHlvqdd%2FR%2FRkUChwklfbImnJlF78sVUajGxlP7zdLU8iZGL36erdibzGBd1MVmUlYPAikD2qBDDKIwyRrt1c4SKQrudiZARn8ad5mVILCbeMi6mjkRmQICCw4QENREYm9PHew8ry9SScDBsyOgSygrdyEiPp%2FDRA8RdpuvRrQieOL5MoRB1eaSNnsIFd7MfGTencbmWmw%2FfxzHCEOZYuATH8mARLNweE11YpwbV5cpV%2FmIB8l95GzxGqUhsX6F4F%2BKYBbgMUnNeZP%2Fj0N%2FpgDCQs5LZBjqkAfMXHyh5OkIKTJyqLlew62oA8dU4P2Fff7j%2Fn1PgXReHI%2Bvgljsgd83V%2Fi91B1BjcQBPsD6FveDREG10Wm11FzFtkpIb0X%2FSjtgZs6mI7EyJd0z41KX44NcnA5WhaqqOb4x9r6SL5zJVTue%2FAbOuei0s4K9i1JbNdarUZpeMIl9xEA%2F5oXAH9%2BmuH7cpuLa1i1ypsns6gVD19J8bhUlQvVa5Q9v8&X-Amz-Signature=4142482f2f511fbe688290f780cc010d01d5ef1b43deb394e85731cce556a8d4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=484ae7170aae56f4&x-notion-source=api)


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
