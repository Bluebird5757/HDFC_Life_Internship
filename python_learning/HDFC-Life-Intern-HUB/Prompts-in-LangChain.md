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
fetched_at: '2026-12-03T22:47:52.414Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664QYKFQ2H%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T224744Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHG9RnBXA2wQENwENz3RSh96TILqTNvRHJU7M8VuwaYIAiAWhKuFl8Mu8xMBLzhvY%2Botb6pwyO%2BafrIiIiDmp2pf3Sr%2FAwhvEAAaDDYzNzQyMzE4MzgwNSIM2%2BHwufFIOhdCXsCFKtwDIgpghjttZXn0hJbTDP5SkSRWsNm%2B5KSOiFZbdd4%2BNvdsaigLU0%2Fy7qSO9aKGPoTcvo87cDsYjGlF9%2BJ9eXV1hQkDgBGK9hrLw%2BsUOmiLCJh4WPxnDXiMgu%2BA8HUzlpBkKPidQyhr3ipcXZYhdczHd%2F%2FGAlGSB5BNaT11u2vwoiSmVzl1JlgRU3RMxZ78QGexbZsKAniuAzyZqCqRIUxcW%2F4PxPN1a%2FFfyCA1CWlKi54DI8z%2FCa8pnhEEerGKmC49HizvT62MgSxTHvnF4BImanaXfQGGhY5Kyq6lduWxIHG1g4%2FciDT4EiIlBwHu5SLOfPcrnyDrxB6nvzmccoB4%2FXRH8xiqL61HELQetiKhvNbnmEzoDk38Wufi%2F9l1D22Tt3ab9LNpah6MAKOZQbpMFqGyTUyArLrWDALDWeNPizfJruvOv8Kga%2BUQUhQssQCd5BOyHTxGTou4gz7T85hIdnR4In5zYly%2B2iwRjTVqCcG9HHRq6N%2FLj3Pe7%2Bloyi2gA9UHCz4WNYMippUtUr86hHbe3HDdq9SlJVRjxwQQmhAAWrVmi%2FyZYj2wDel68gKcovy%2BbrfL7zYDR4FnB90lhrpN65riatzcIyXCXS5EeCoG5n3UlfYIoNNPNAQwts7H2AY6pgFx3LXeJ0a7v8VFtfcPnfdHf5RilZxpuPHqSvFcR8vdSAp3%2Fs1%2Fo1ExSc1BGpK1qmxrqBsJOzsZdaEbeA4XcZAktDgnlKeeBgjamsrmvwsmTMxAil8XfSD%2FZxnHy85FkpeBf8ky%2BhWg5v2knLBTFFNKjFVbgDdM3REDLZnZ4fCRXMnDDEBPqpFSdktNJOO%2B5kDJiW5duir6n2e%2BJp0q3LvBuuizVD%2FS&X-Amz-Signature=e62273cf5c4e546b73ed78215f229b748ac9804991901267d65919e4ce21097b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
