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
fetched_at: '2026-12-08T08:59:29.737Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RRHXOWOE%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T085924Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLXdlc3QtMiJHMEUCIQCiOiGy0%2FDJSW%2FrzdQvUi3mUMgHjtaw5f6F66A%2BNI%2B%2F0wIgSHvePpsrk39mlCHCQiCOD%2FxOz7UCzZEOSVBjHC95YaoqiAQI2P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKIjQmKG3a5G7UUsCSrcA2177wOsWEvmJpOyAOgkvH%2FHZnuCwzFMiNVuKRwekHI2huQDbgOjG3cp1vUjtPhOIacG6lsAw3eh95KdcZIukKb%2FwugjI2T%2FwwfekVaBK%2FF3NsjBoyGzqDGUWr%2F0ITbDKnLNlFtfLLcsPgSz4hJTANKmmtYIKEQfudtPnT8QgVSVTL%2BVZU8rgVOPJTPZVNkzFVwkri7dZR5bVwBwgMolb%2Fqfs%2Bocsj1SBVhRfo0cU%2B01yk9KLoO5wM%2FYv58VZ4vFrSZcaR0tskdDg2eu2YvJxFgOBAigCl79RSeGNj1ytTx1fw6HlymqIsHlEJHKB%2BmwDldilwczrQwpjAijzUI0sBIl1ToFoNzUn8tTrYhMMwuH4hNcO55tfLNGMraXWiyVXxeZfua5qvA7NXwgoiYTA7soUuoYr0wCKfVmbjNtfix6rq8Hc%2BdFO3tyUNNv2fanYfHfXif4Pay4gJ1uW0nVc8cfjtEX0PbZpAa4mumRiuMfjsoNJEBH08fS8HXsoHyVTqOA7YhkCoyG%2FCs3NcIGrzMIUZufo5brniJDb0wJbQ7rHGgvzch8ul9iLkGducs9%2FkOUwwzNvbVhQLMisksTGMRgxWAhrYeR8DwLlIrCnd4pXSZmCFhBIzleLGONMJ3u3tgGOqUBq18s9y%2BnzaG9uEYdP%2B6EBUAZMt3caJs5nAuB87grYPsm4dBU703WWxkWKKrHFrkhP%2Fk1FfP0gbzswsYeNtD54YnkMJItAv2BHKcrtU9O8C4G7QjwRP7rDUGmcNxcgnvJm4vz7fvzuuCWGMgZBYK8K6oadQFqOCWWyHCgUTJmczHHshtLnmmDAr5qOZ3ZV0hwiPhrKmJc8hYNtuy7ujOgsTMM%2BAq6&X-Amz-Signature=9bd33ddf8498a1b4f821558ee38e76bac6b196826cbd7f680ba4597722d2a376&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
