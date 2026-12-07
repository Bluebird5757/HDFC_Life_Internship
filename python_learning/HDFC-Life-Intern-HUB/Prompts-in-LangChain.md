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
fetched_at: '2026-12-07T05:09:35.737Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662JFVBQX4%2F20261207%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261207T050930Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPX%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDD01MyIrParfslUUrhSHmeu33nphPqXJp%2BuNyKVvr%2F2AIhAPu%2BY%2Fjd2QHrQhP6lGgDKJnavUnKgtsvDgyEnMNj7BUFKogECL7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxgyG6WYCPNsbLUqxAq3APJBniuHlC9hyhQGRcBeCJvkKof5Yty5sXx6BBuKaaZ6ufDJ5BC6Jm48DuukMkZGxJAKlVmYcyoo69T%2FBFubwzBaFlaqf%2BGpl6XRN2OblETX3XhL7Z68Ybz%2BKFCrgj4VVvn8KqHYmk9SkQ%2FkzdZMsV3NLv85upDs8%2FNS5vbXAOpFOBsRqzyV0GqnJxG5vmedePkxVxZq4tb6aCFIzfUclt311R%2BkKdIDiOuYHWMonq4Jn%2FKDfJnyyofCrPJSF61pFQIUMchVz2qyiSthkQYZ7sv2knLcjBlPlYSIAdiIXB7vp68%2BIqpgJICIV7JsbrdxsW9MhEBQDNggG574vSxEVuFlByQAY7HUkqFxoEp4wF3cc4sW34CnHHd6MmlPR8kUdIm9Q%2Bqu5v7hMo6gJuH0AxnDE84CTL7Pa7botQ1vMgvJQQQsZK6G3FEWkBUiwecxpMAyIkcyA4QvNnFRbmy81ceCJoED9PfBhPARWUWUmpreCmhR0TQcZDFNpie89GMhKMMn9xNZm9f0OgA3ZUNbVp3GuV1cqzfwE6pjMpDo4jA5Aoc%2BpgAsFCpo95x8ntkX1j%2Br15%2BIFHjQDTpqhom%2BLoam%2BOPEA3Wx5E%2Bj2m9s%2Fu5ChIpLqXSd8q8hXGoezDv%2FNjYBjqkAQ2b5P4To8cYzUjrGigweX8MFhfDX%2B9SYlZMUAgg5OjgDIpGTKWovqizAuZyiGn6bjAPEhK69CrH46RtMbleWmEJQTrixSCjW%2FNcTluI7xwk1D%2FyrCEs7saO8mTY%2BYziL3%2FZ7aQi3U9XYL3YwmVAs14e2TmLa9TH7LWcIOCZ3BqZvzB7bQDxG4WaJclcCOAfes11gVsONMa9EXZSTqqmdKxndwVS&X-Amz-Signature=dba695cd01fe0cc1133a999a80746da1b3b82fbc6b77cbb3cac1f56d1bfc88e2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
