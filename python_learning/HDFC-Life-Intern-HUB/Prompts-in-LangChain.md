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
fetched_at: '2026-12-17T03:53:27.881Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YGXZQUHD%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035322Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGqdrYeBJ2vkMyJ6iFT3Mx%2F8zaxLOgBt5gnkavqFE5nQAiEAxdNGwyi8UTgeZGjqmN3UHGg6jGrbxtr0Pf05Ps%2FABNQqiAQIq%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDOC9Si4gtyvP%2FZ%2BeEircA60Z7A2ZJIuW%2FoLFGgyYr%2Fc3mgtTWqo1CHKFizUGFA%2FFYfUv9Rm9RTfhetF0n1TQOD6K7uUAspMC%2BQ8VvPnoTjL8DHb3z5dqluX2TpqfKe448UgTNIWL%2BfbLFagy8kAJzBqK1g11dGc38TFpt%2F5vcgna9NSLudlWXdPo7lLtu9YCNtoOhW9FCxRgx8GDGs9NYm%2BpFQfU0OAp3EaV7fzeCbWk1GaRO8IHwaPyNXYHobuwIWKdZSukf9U1l%2F8n3gseQf%2FbuRsliBKPH7UtA%2BSVkKF37nMle29nZrWIuTpP8HwWADFaLffeTIJLKzXpX6xNSadWfrk4OXQVfvEUxG8BjkbX7Dix9eRzqVvhbba4IdaJBxt9tso81ons0NZyH18AJoOxaYsRPTI6sOt9vIrDR8dwArMWdVIPzo6GuEoIeQYxDJyV7YkwSC1fj6LkliFehgc7folqAJpWG7H2n9gHzv1ePKgmrz3TQyYK8UK17AxAWNrVbRZwgjMgEfyXdonuc1jz8NHFrJ%2BC05Cqpj3l%2FmDBta%2B8PK7CHyZBh2%2For9Xb9jsksRB2cvrIkniRYjlJIrRfx1TWRqayeFbyhXDmpB9Lx4s6RjsPyAHOhai4oApqHWsKPoaOcdthbHhNMKeejdkGOqUBNYUdw4LqrQHzdDymo1PRESbi51NDfTwLwpz7HJBDej777aE2oO3beGXn3HBNxo%2BF2yO4TQmLs9Uhz40pMyc4rWxP%2BJ%2BoKxJ1%2BcErn3HcvA6d5o4QcPwri8Se1Hq%2F2CF3gWGByzGyvZzEes1e3qbSNs1mn3suTX1CxLENvRWH6JcX1SDghmnTtxzJDl64Yj8u%2BX%2FcfZ%2FhXCQUzIwvsrg%2FjeWzkdbi&X-Amz-Signature=e0e37ec6d9f0d8010af98552ed80a329ba36a5828ad244ef29ac032322aa32e6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0038d4be2584c819&x-notion-source=api)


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
