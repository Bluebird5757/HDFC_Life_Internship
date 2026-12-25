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
fetched_at: '2026-12-25T03:50:49.421Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VJSXDEFG%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T035044Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF8%2FLrBIYbPY%2FnSpzMr%2BQOM2oM9qUElkMH9fNl%2BpwiLZAiEA1w3y4p93YznIuMvf37tHL69FkK%2BbI9wBzIw9mcytMSAqjgQIaBAAGgw2Mzc0MjMxODM4MDUiDJm53QjvpNT3D3jIXCrrA2p1q9weTar3OAdAiAFP0yrn3TYARQD1HHKcw6%2F7QRqrsrJVDovD7eFbk16eoCLfR0bNEUSiC5MIIGsmcCNBqGpu%2FhAl1vOGPK%2BFr03xh7qA99dE8LbwUe%2Ba6WnxtFJImTQ%2Fa%2BfERtlVJjf5pe3lcLoCXwpbljZ%2FWcP0YzJeCYo8ineeZWmx%2B2shTX5mG%2BhLnAjw1LKfj6dPHY1Q6drmWSzwnFdeqzpFAaG3N0rmozo7TXldQFfn74FSA%2B%2F1Ah5PzOcfyUU5zYqVvTAdok1FnV6xqUdMe5LytZScDR5rgvLqKoSL%2FACbf1%2FPXm6izJV6nwsH4XngOyezS2yutRAF1t1jmiWpjf4B62Y1RLaP3eyvDjH1GgfJl4%2F2RhAtn5RQrJhbXJe5Q%2FUVqh0yt1PzY49Qtxvtv36eFAGLmvmtdBTeuPhFLw6OXG1UVihTUmqVf1ht%2Bo0%2BD%2FKngXJPqcBgfGQso919f5J7UYJdeVefPW9vYv%2BvJNsfmXDfe7EXUsnzqKZIgJ3YiTxwMyt9XFZQVx5Eka57IyLEweWQ9GoQztYRwSRFyH0ziA7ZR5NiAxwWJcNZbxLZnJbBxSZSzJyZzgngHjOstjwmk8YlzU%2F2RziRPByBU1uud1BeNvmSXmDCBzwNwwNRXVHWiF7xMI26ttkGOpYBbfXaBq636auyEjG4TaUBQ4ZJVNY8PMMG5pnhhbzH3uHfybQ96jPeOOT6%2FAMHwZe08Fx2MdIPj43R%2Ftsjy678OM7jbUAU1B%2F2suV6KzlXT4VymFonDdvJKTkdBJi6MGLJkUs4DZt7CffbRt738%2FkmLV5T2az62F1I4R96zlGVMpLtvXjdpxHnVyrsfzXIno%2Btm4fJ%2FyLS&X-Amz-Signature=064cde8016addaa00f769a74d2e7d8711008f510fe74d8a14dcde611aca71b55&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f648a580c314bdb0&x-notion-source=api)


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
