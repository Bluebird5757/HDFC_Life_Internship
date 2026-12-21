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
fetched_at: '2026-12-21T03:05:10.372Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TIMLQ7NX%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T030504Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEEaCXVzLXdlc3QtMiJGMEQCIHjI%2FqzJY8bxYy%2B8QWuTPcbJwKheUVDjC1zGc%2BAroaPEAiAUVIOjdL4NcCoIG3VVSAfanbe5f83p%2BlZoh0HyTMN0QSqOBAgJEAAaDDYzNzQyMzE4MzgwNSIMAb%2BVkx1S2Rdv36QGKusD6emtedwxlCbopitxYofNiJE0NzGz05szAonro56ng6%2F9qgqgOYujKVKGjWTiXbnUEz4rhHS6qJUvN0SOjaMXr2mq8%2BERfJ9gzJeearvC%2Fwd7lMcln9oly%2FBdoZdmKfPw1U2PdzI%2BZo41FePqbdPK6MTKgwuHCOw6hZMSTiE5dae%2F%2FVHjMpsJ2cON78pVWwVS9LBSq7FClKQ%2BxMAzGmP1H0k691JpNh2snSMz%2Bi11GKb3ckaC506ez%2FM1uOY0MffTP3z%2Byvpac%2FaTcWZC2sj%2Fhpbr8QfcW3Pa5iWEgqmrLk5UtKfveWzORGeypNNFdGadqhDBTyQXj1jRpumaSZTvnEvu2M9pOOPHK4g2OfvnWzxtSemTgM25ZRK7IHHs30diaXBeLPp%2BBlBrXcxsIICmoHqfysw2XUnOTqoCXH4u6YHxbTlGj6xkVChflUIs5e5jGvI4C%2BJScliADxo8RkbgBzryJ7mha3y8JHSHOKtuhrWxMnnzFAIOJ0b%2FKjgymr8L%2FXKdNDOdmIt%2FBFIPE0OY8OGX0U6TcrrJUmRoqch593mRGad9Wx%2BCqC8dvGgC6jo7bIJ96GkIiGHNAqI4nUwK7bc8Wp23HlrApoPZ5QyJwN2tRbkT2kyeUZhT%2FK8LJ6y8bmvO0aDt%2BMhIT%2BQwsOeh2QY6lwG3Bf0hSs5BQgcTBXoT0quF%2BiDutQ5RCjM4n36y6eLxu743gB%2BEAFgjzk4xlmKyT3%2BKrFBIzOAqQxaNKVHmLjdj%2F2Y5docp3eLZFryF5rJhFiQTwUz2YjkQ5jfPtfJi01Yz5igMFdmSRAfpadIwFZcQb%2FeYKrfw3lqDkWRavkmTFF8%2Bre5xknL3MVX6hr4q0BRtwpZSZ1rS&X-Amz-Signature=c6487cbaa0ae296061693fcd03c7b6fec32bcc0aecfb56e689bdc15ec2d528f9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ffa3c1c99cf2a341&x-notion-source=api)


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
