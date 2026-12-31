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
fetched_at: '2026-12-31T04:18:20.693Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46622LIB25R%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041814Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJGMEQCIGbxzIldBjIyrwgmoh4xQwG%2F9JB3J8d0jzZ3s%2FgFB117AiA5EeDy2e8RY3MRyZh7%2BZG1mHZkEOzPMRbTf7Jeb5wbriqXBAj4%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMlIUcpAvbW6GrYxnmKusDPW%2F83g55cY3kTpBC5TtbPcqkQFmaUQq3qSxbGM76ZZNFCp29J8RuuQfxsM%2FNJsHht%2B6ZG6vMZA%2BrBlQgDp8y0NlPqU%2BYViuIopv9vM1pL1Ya0e%2FR5aXnXLWBe4a85GGwyM2JYp%2FYBxFpdcgFUcucdOTQ5Rp1mhsPVVtav9p12cxZYhuBV3mtTYRp8CRbQ70vaf7H3URlhuxqnygr6jAG0neGGwi3iZwRO4M%2FpDfDpewXjRyX9vIFbddMDOG4toY6R9BN4bQyF3R1q5Fmld%2FyBzlKTpGH0o7zbw98T3SnP1CbCciSCdE6okon5cQun916YJh0CHkkDy7x77WSSUpnC0W0PQq%2BUL62KQmvLKBSNNUepqSPdBuNjSvD0GstMPWM%2BB%2Fmrx2MEhRf6jUO%2FeV73oUMUnGtUI6Oic1g2VJWWybQCecc4G8CquAeowASSDepmjgopmmUo5QSgU9flETjgi9jB51EhKv7JvvKOaA6%2BDImvhi3O2er38KAQmeTG55GeVObo3XV0CGiSbFcxU9QY4vKk%2Fc11HgOZ46uiYw1vHlFcr%2BM5rNHYfZYc7ecF0PV8YkT0uphv2UTVwqwyo3G%2F7okj90wNcr4pimGOsP85C8OBoPiT8kr5GpLN%2FlM7s7GVSwBU8D4sOu1dHcwj6DW2QY6lwFvbIfXlwljGRhDzhO3oFaD1UL0MxqXTYhcZDSrKl8GrJ468AX5AiTdsKaJNmS%2BTZz0gF6nnR%2FwZZfw4JlV05IXzGwd5RzZHWJm%2Fz66OT%2BfWkf1QtAidblsHjkINaP9paepmlbACs4GnFbPNGvRRoCw6%2B6EjCRa8kJIN3io8F7IbkD6IYXKvT4h7HR%2FCuNEhbMGyECgopii&X-Amz-Signature=d827a8115a3d94dbdb709e9c999e4e6d8a4c685c4a12de6d390b59515ee5f9a5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=494f7027cd6c7dac&x-notion-source=api)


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
