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
fetched_at: '2026-12-10T12:00:27.810Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663OJJ6LOY%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T120020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEMaCXVzLXdlc3QtMiJHMEUCIDfGQDym7iEntuWwmMR6RbU18tb0sU%2BowiNjPMolET5RAiEAnldLkuvgIDsVwxXanr3Rul%2F6L5LGUoOoXh4TQR61Csoq%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDAu%2BkQm2TZ6PnaA7qircA%2B%2BtMy2ULVEAGQgWxvGEazxm7RxKHKi1ml7oCmZP4eJBcK8T9g4VkliL65DTWsyGaIReispFTAYVweL15MsJfmsx9MrCGrB8Nf7PWubXl92afpFiciZZKKdgimRVBz6jHPq7kgWu3YvrlJGa5pZodyaS2I8akikfQ0PWZ89QcxGdOG1qtsiK7drJX5%2FrDr7QegiYyiFgSVQgwCVtxFS6Y7xUllx3dIMDL%2B7tugCwtwO64O4t5nwuBKVnIKtRK3MRNoEKxbmNk3FrfJLCtRikP3PYMhAONJImyTDetJ6b%2FdFBzU0H%2BKErvsyD22YqVVV2kgMQvmlibOIVZ22rhopMUWzEVvH2EhLy7lx18NWrq%2FKxM0nMR8SQtc11ZPrReWZ9U6kiEjGlxj4WTJZhN40lgi4CzgQqigBUPjVA1E%2F3pSINRYqBV22asguZLzMui%2Fkt%2Fq7s1Daf4w1QyeBmD%2FVDRAWHny8JwU49u2ggALB6oAdg0jUJkMKjHa2yxRjwiaByfmy%2FXVr8E5e9KrVTvHQ2Ksx%2BKPEG%2BBY9RXtWhFRhU40RWUk95wh8T4OJpt2eSzmaNFVgKG97%2Fw2%2FU4whzL%2FgMY1BiB%2BWNzYnhiH5CeJUN1kMeWmuXtDx%2F2T77v3rMNGT6tgGOqUBXnd8LhkyD9d%2FgYm4ZeKas4x4FK5%2BajBESR8NryS9f5%2FchqtnHtuKMIulvTcalJ6BphrPZRU32nSFk6sFykxBii6ARYnwopybH7vWUT7Y5xujOtlscIEJ%2B3Zhg%2BipIwe6ownZ%2ByYIw8WN0JzKHc7itHWkkSgzP%2BWMofqnk%2FVR9JQsyIvWuejMU5Zd42OVTWJXiXEdURh%2FXDy79ka5ODJpanZpWQ2d&X-Amz-Signature=28c2a41ac1f0fca2a2abaf40845f082fa71e59617ef4b9bd74a6d0154eafb357&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
