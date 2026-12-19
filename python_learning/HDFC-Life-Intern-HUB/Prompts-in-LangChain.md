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
fetched_at: '2026-12-19T03:03:25.958Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667UJJQNIG%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T030319Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBIaCXVzLXdlc3QtMiJIMEYCIQCdMqDGdhH8ESwOmijvcwUp5yVowOi1gswsh%2F7AjweE3wIhAKdCNQoLyRGhEyZz1%2B9tWKUw50flBLCH%2FJqUxozYkM%2BaKpcECNr%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igyx7N4OMzIlIvym7%2B0q6wPMym1Ipc8wKYxuERyzhgaNBZLO8bZknAXvPHP8GEPYuWzNOx7N5R3Hwl0ZeZN2Mry3Fpohk7rz1ahZnEHUzDH4iW1YHx%2BC7JEU3edsB4ZTljCvizV%2FhWOlEdd3zs5xlXKb4hXtTM4hXjKTGBZb9mjtp5EYP1QOM1tEu8b5txx0xFOgbd4AezWwvlaw06rrHurL6KlpWQATIqaieKWOxSPxCnF8mnVLeDmd2NqnKtiYF730AWg8PVvLPXL0JpPqsqqiT6VFuvjLisT96L0Pcij8fv8sMRXS%2FOPck%2F0FZIrLzFN6RpU0aALNZ%2F3Vtx2GishXeFHvvZ0PQycPi8814k9r3J7u5pdK19Ie7nLUvMQDpvwD7Zux7NvIefskd2K28YjffAZWAoyNJlnseTyzAfz%2FTZ0DAA%2Bx%2BNWLeiANNVKgymzO3OgqRkc%2FoPy6CEJ0YsBYOygENVBsRMShTAcoLBesTZRQw7bHvnspjreulwHczsoGvwh4HJcwYZHKTovo9qisPWcrf7atvKdq29hhtMYX%2F5%2BS4JP27DzS2LveUm2Yu2Q3QLhqa8tRaWCFDBBQ6phY%2BXtQYi59%2FgF%2BWxDvKas1qH1%2FypwP%2FulrhwQuqYiy08wSeCnndtnJRHngvdg0YY42Du4IRlvlwbUUojCpvpfZBjqVAZ3G%2BUZU9LTjW4Q4qEXg6DZ%2FSlB8f3UtPL2trYB%2B3eI7GNoWAK1aLNyY3xKOndQ4Zjshww0Rk7%2FpYBywHrML1fN6vMN82y4G5lKslYkiTp%2BinRhJka4aKz1muzAHMFEpMKnjv9FRRKH48jxVY3Jr9gTAqkOm%2BFizMTC9NcBMDFAtiPb6YJ4eDWmyMX4ZoGmhtkqZDuqt&X-Amz-Signature=56ab9f622d7f73e5ec43460d448988b25317b4a669c67146bfb95bf58caba6a8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b3f84490c2c2e230&x-notion-source=api)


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
