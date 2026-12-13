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
fetched_at: '2026-12-13T10:45:32.831Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RQAPHZO7%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T104527Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCZXwtpAbTexOn80y2Ldy5Yndh7HK4fbmtv4o6Sec97WgIgGDEHUTeETVNmZfrixLcyfDkm%2FCa3gTXV9whFjolwokgq%2FwMIUBAAGgw2Mzc0MjMxODM4MDUiDKWVVqaUFpG9iKYWAyrcAwhYDt048qt7UpfCPK1915RhEwYkiYfHHtqvkXpFjwMKC%2FU6oIlfu%2BTYi%2FEVYr%2BK64x8m7jk185b2rlnkFBqefH76bx8nGZUbAwiITkx4aISBUzWyOH8bQTRa%2BOSJMQtv%2Br%2BH4ajR%2BFq4TFtElN%2FbkiO%2F2qIbVBF9mqzP%2BU9tEnb8H9SPOQW9nlf6KdG9HhIGgrpy9mPJC0U2s8bA13CCrNsc%2BoJmVmKavwpfvisdhPnzBC7VpFcKwsTb%2FwQC%2BlZb3ltejn5UlEguDqTTOKM%2F%2FXJ8jYfNDvKQ%2B7dH%2FIaBi8mY3Gc3Che5BDGuc4fsg3gF9SOV0wpZROoGI3hozX%2Bm5FfaW0q5U6bM3gSv0o4QQziA%2Fs8ORvc6HSegRg4MeH%2BcccTvR2YehAcgc4qJy0FduIBRA4xHrcAVnf7aIuBOenhXS%2BjBHWHzNrObqogdDJGPLsWGsALQ0HceFrYGp8%2BGEgMZQJgNn5GMQjzAYPhdgtIoB4ukoQbjmA2S5MgOjIqFwi%2BTs40WH7r7T06%2BJANLzyHl%2BQXT0DYEHO2Ffz9M1IAD8HxiY34dM3YgYtbN6sj%2Bc5GI87SRRwCE682SW7YWUKSSAbAPwsHClkOlTiUMgFRHlkCc4RJ%2F1A0XBOfMM%2BE%2BdgGOqUBNjkV4q%2Fhw7Wgt6tWL8deMZbrO9sxqwX0wcRhGx69hgwVJb9brzO8WVDXi0AbbBGciQgRMV4y5vW31qUsjXcSbmdioX6nbxSOcYQWu%2BlpS9nU0YvH1XZ7LRUKBjiv5kNqTirQ0ZAhJAR7ff%2FHET3v7TrVZn85WSFGMpU7ufZDaE1piLPOrAt4xAwBKIAi5o9Fp0rnw7J5Kw9FqZP6gfDWp76a6wvW&X-Amz-Signature=6d067bc8e7f93e511221fab445d016810771114d15b5ef72616d4f23ce91c501&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3768c413d9ea763b&x-notion-source=api)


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
