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
fetched_at: '2026-12-06T04:49:55.666Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466354WFJDH%2F20261206%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261206T044949Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEN3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHI4SEavNzf%2F29UtRN4chQi7MApksSuTah4rHwWOCa2CAiBLjp%2BZ0ObJoQMWQqsh46Vn1dpuC1MylHjYUxoYWgS1GCqIBAil%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM1VditR9HJS0VbFoFKtwDtfSV4S3w2JyTB2i4Ya9ZKnDKdwpw2JkO7IOZrmJnH6EkrMO7kq%2BP%2FWNk2XmmwdnNexjY4Blj71E%2FWjL648ZxmW%2B4%2B9eg%2Blm0UxOUvtQqCd2WcVH0LmylnoKEqxh6aVlA5QVP2C8Q42P8A7Lk80539PsOL9GX249m%2FkWqW2cDbPSx9MbKOVnGdumvw3V4r69HfY5uAHP1j3ucW4dl8mJiVI%2FV22x%2FdItTCiWfiIjmXe%2BpobhaUAl6VNDpvzu%2FYGNj9x4eMKlC90w9fGS0ZG4YHCwTY7el%2Bw6XO7ZvwusRi%2Fo7vOuk065QXSpx0d0tXJcbuJw9YMhsJNOQvlcp3fWLrGWzj9%2F303xOpOMokj3WiHBz6yOAYXYo%2F4iukXKaTs3ZJcEQbK%2FVSVg2g0gH%2BtFHZOympixa2JWaVqtaogs%2BGQDedlBUix0YltMS81WUd2XvLgJMN1n9Wjj6o23o3cSlFRT1cQ2n7mpEV76ZZfn4cAL2sHgDu2gApBM%2FbnQy%2B7ElfGfRdkJYAfUzpqaaQyFyNOnazn2ycoOTQgB8CHAX%2F1lAZEaDwaup0hOZ9gt0IaQPm2il4C5KZPwKHpCuWHQzUXjx4%2BdNcDHu9zE8aUisMCr4W1BdSodS2rAf3bcwm8bT2AY6pgHrLxBKWAAFO4A4oOMiciFVPp9sWER20u9oG%2BZAvPK8fwt7SoRaRrQeLLXJAa7TJaNVNHqcmrGZInhmcPOhQeiIaAPaGG7o%2Fgjic1fdz%2BJGk8SODm3YTOWuwCSezXTM%2FJJZGQtQuFUlij3mZ%2B4fYrZFPCaJyvEdc6H9DF7nkTXwuPOabz%2FzILotBhLMJsTJ7aYA72Y61fHLa6ILgKYvb41coOiuczVS&X-Amz-Signature=58bafd75e2b32c7ae7c49c8369927d5424d70c7595c97e763bdab281aaae45f3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
