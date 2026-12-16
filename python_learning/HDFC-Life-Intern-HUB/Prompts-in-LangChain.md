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
fetched_at: '2026-12-16T10:33:55.375Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466U6GU6UKX%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T103350Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD5goE6nf9xAdmMSMkP6ZLbWBIXahI3%2Fu%2BDFSlvzrHtPQIhAMlWmXuXL0ddkJc5Gk65QFKA2xYcD%2BbITsX%2BPf%2BG%2FkLmKogECJv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxECpR2YJxiY%2F6kIfAq3AMmuvwgE%2BdL5R%2FPCcuWWIn1xwpFPr%2BM3CTAFTYGFek5KuPfKq3tJYVqo%2FwObb%2FGdRumKa7fqTaciwHryjr8w4x44OO6Re18gleHNO8IOPFe2WFpFTc7BfCLk7TIqBIvE%2FJ6x24ckMhOLna39C3qetBQjFsj5Hxqb37T7rVnK84dMa042gM%2Bqe68V74BaRTEw6PBod4TsYYgzT5L5BSAYEYT%2FpmCF4MzN4G%2FbEhulFj57WxyW3t2Z29IrfFyWGlqOM8TuDYBgZaMsEU6%2F%2Bw7ysnNNfGnyaUMhCGf8b2pIW3fyAHh%2FLStSn%2FhOvN9PcdP2XLY4pF2C3DPWLV49%2BY%2BG4g4xgSc1lvkqAkpE5o%2BWNqoBVRHTzBQ6ZSs5f2tYGKrZn%2B1zzIb3OAaSiu2RlxfGrZ5rKcfL%2FhjeYIMrhkp7feVwlLnnppfB8inLa7LrubQricPeS%2BZG90tuQoLRSx1S%2FbezqhAS%2F%2BwzxKuhmw1mOJBhvcQ9crQ5ZsjRHSLjvREl3S0Kh7qeEKIUWwKmZW86C%2FqHKjp83hGMwzad5PHJjI9HVIsD5biejcDW7wL3Nup5pgGV0rdG4cz68B3dt2OgwkW9eyfLjNN2wK9%2FlK8sexqdLrusf4UgloiYyiQRTDQxonZBjqkARpjyl4iui01sJOD3eYTcPwJGrYttwd0aSYKqebclRM5GFIVrKRMSwxg%2Fj7jmBR%2BcvpI5VLDOvJk3R9SIey3h9KG%2BECS0P3tsQP4fNuPID1Ya2BG%2BwQfA8V3EKKQgj%2B44sY2YxF1hU5BotklTAwSacyw5zWrf4pBdeVz9st0fOZMouy6E%2BydQwXjxtJL1wldLelQBSwzZkayNY%2FtybNHpSr%2BrKty&X-Amz-Signature=dd8b04971fbcb552edeecb1938e366e6b3700e789df8bc60cbbae9786a8653c7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=719270ea5d95f600&x-notion-source=api)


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
