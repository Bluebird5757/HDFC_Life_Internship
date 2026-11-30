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
fetched_at: '2026-11-30T05:03:57.475Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666ITL2OOK%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T050350Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIHz4GTazJauUxd4c6zegFhvK0K%2BFzl2H1HVsTe8TdSpHAiEAmXpTTryjR4qwUlnu%2FSBLI4VEIhvn7EHjMdVvJ2DqWccq%2FwMIFRAAGgw2Mzc0MjMxODM4MDUiDALbPGAauf8bkM1w6yrcA6PcZUXXj4hT%2FW%2BLmUbNo9k%2FMVNm5yYHjgwjKPwHhKnEK1sZyGHkj9E0z9wE5FvWAhaSiOrOCjHKyTmQgLkkfqMQ%2BknHy%2BythjnVvBuwdIaww1y1gWBxC%2FREDWb%2ByqoeLMSml8RrsnbqkjA0Kd7PsMnbbuJtlQVIXFc%2BXGsPmOq0OsvRXp58ijnDuizwyATbFEebccgj%2FOXKJ0PZ8oa7PI9gVqZYWc8ABPBKgN6FTT5DKHi80vpPAH%2Be8HqBIxC53DNmXMJekJdpPzI7%2B4AuPkYgGK2%2FAq2gccf4JoK9SsK2NJea06JGbmd21lfKt%2B6RQbKBQ7U%2B7ZT8dWh4N4rvnlfNzI5D7mu2qIQOBQe%2FQdZZVPqkxk2BAwjUC%2FAdc3cyJfKMvuNhXGcA%2BL0Ut4teqjk%2Fq%2Blt%2Bi%2BPgFCU4z1r%2FnBZI07Yb2hlU2OJE4uOOY58GddXIBtU7dzLSK5Ii6e8b4cEwioeWE8Gy14ynhJOQdDT4GcW%2Bgrfu4zAYeFgvZRwsQczmlCvgMAkW11CEyJNolS5%2FD0f4uA0Afuf%2B59dbpnBNeufceWoeM9%2F9bkjRmgahrVeoKZCuQyn%2FKTxiBvd5yeGMpadxTYEfnPRKLJkPWOOATfbSSiBDliuHLCAMObts9gGOqUBgLtGYvLmLqTEoK3e3JN%2B0ovFm7VHViY%2BQV3GNtgXq4xf8higAz71t0boPzTNFpQv6bbMTJ%2B4oD48qN9PpUUKoXmn9unvvazpLvqAbHw2K69gpVTxTp3yv2kcud4UOC79w3g2QMNAxHaJdCXZedK%2BxYaULuyqkXnS%2BYsCAimUJ5uUZmTIp79ZbjAcuieTSUeOy%2FyT9%2Bfd%2Fas5M%2BDjouH%2Fb9x5%2FeZw&X-Amz-Signature=2953e9bf729ed7b2bed6a3fc762d60c371ec3a9625d60e3e43ed86d920db64fe&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
