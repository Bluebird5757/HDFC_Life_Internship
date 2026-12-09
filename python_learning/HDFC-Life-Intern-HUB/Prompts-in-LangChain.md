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
fetched_at: '2026-12-09T08:32:02.009Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RAL5L47P%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T083156Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECgaCXVzLXdlc3QtMiJHMEUCIQCeK9eJYf7Q2oJmslEkstKKt%2FHSolUnojUBuBxVmUZyhQIgFqdaT33mSOVKywfWkK6Se%2FBJW6VtN3ApPJ73LGALDV8qiAQI8P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDOonNP6noLuJF8LfUircA1X3n4eIqaEqH2TkkVOUzIUIL0wM%2BVfh2akCpJV6tb7EmrpdIcJMfT3eZwyQHjLdLgjxIaaizXKrDqyjKd6eIrKmUHxCmvaPgThwd4pvIpPEJGBueazzHDTyAhD9JD%2FXvhDXpgp2riRXSEiC3m6xPZ3yqnl96mptxFO2mjmhigRu1CcC3fxhleiSabLKOv3QrS4Dy5yL15ESQN7CTBIrIi4ymEL0DHMlNeilXe5yogjxTTgSORq5g4qPKzJ4Tyb347WeMDxIVGOnMOpy5q7%2Fr8aEiQYUDwHAifQ32MuI1YoJqwN%2B0vtQaHI%2BLw0au2GPnDDCYSPwLmoNtBONSCH9%2BqMOACv0oxJbFY4%2BO9Fl%2BGq38qXZd3TgcFniZc%2BEubv%2FpGZn7%2F3FxNgfIoMvkkF9BGbIci%2Fb0G7e63O4OEUr6w9OeqxI2MiN28yy531%2B3rGk3LV4JyRizNwwYt8LmWJtBl5AsF2HlieJBm08nNynYpkRsswLnOMj3%2F6GEzpIiIDI%2BnoTMch0xDCQKmajc2A6CT8QbD39DSwzTCwvedcho%2FAAUBHXygrXd2X0egJdelyCfclpNo%2BZkwsz6vdNNqNFS%2BiQhcyF1ovFEtdgyjS14BgJjKHlKbp7CZKiuFojMOSE5NgGOqUBjYj6HkVG1Cl%2BS%2BtAl%2BND1rRjpC4IZvlJrF7twV6rr8Y3d571FAfPeNff73S3vRl3w7a%2FUyRTmlN7E%2F0L4h3RDql1WInWoFfGMvuU1c7Tue06VepdJuE3vjdS4qPEmNXagZAJYBO2TAtp6DwSKaaotdLALhkW%2FIh2qokFPiHUqHz9H7IeuQB0lECPKdQ%2FFVLRDYvlwrJTIC6Eqqied83AhNxUBDaz&X-Amz-Signature=d050bfdf5bfd7d39c257fd99b5454f8347c6bd220e57f88f3bc150cb3f42fe2f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
