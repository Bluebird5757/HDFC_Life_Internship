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
fetched_at: '2026-12-30T04:06:52.607Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662PGWH6D5%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040645Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBYaCXVzLXdlc3QtMiJIMEYCIQCH5JpmIVwcAvMPXmrPMkWIl9o3Ij0hfXpW%2Fnqz2wqTQwIhAMB5FjdVdoQxU8y21doDU09k3a0GSCwkh2Pam7bG7KMCKpcECN7%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igy0VL86Wez6AedxHcwq6wNiWtZI8EVMYLntwsX7Rl%2Bvp%2BFvVR8uQ798tc6gOnhrPTN3Zgtxvcfw0V7ledR3B29PdhCj1nzLPfRyyXzAN0kZSe9nP1jQbz%2BCf5PUnbsBDFl6MwzRlYSOcMI8I9WfWRxO5GVf7YH%2FsCArEjU0%2FhPm8mYVXzKkFGwnEm1nvG2mNlBX3VihNk5NwHH51%2FZI8Ur7EObyTWVOGtJs3xY1tkEXp0uNvztG0HUwNWIeWIyEOEoSo5PQdMrNJTtMpxTJhQHcHTQNkeT%2BQmpGOLCvnofOAPxkXPfv%2FBWML6qzg2vXGEkDJbDaEz7MnlLzFKrx2JL5V%2FxXBFz9E2bAf6FXhD5%2Bi4L5GvQtf9YxLG0n%2BoTj33lnh9z2C%2BlbuHO9%2B%2Bif93bamGzJZ%2FWC2%2BZ5uYNhlY3t1iJL%2BDSb1CGg8%2F7ekwWgpMeFCcvEBmOIlRQSC94mibOfDD%2F0RrR2O9cYegYt%2B0EYMU8XVlnOAPsPtkkKbZOZyAwPc9rr5bGm7AF2UWheOVDMu6LdtrTmx9xTeNdzhFRN8qJ%2Fj2RHFUQJhKKnte8X2O4RmZwnbIFhBiTZiSYxU6mWPyq8hZA17YikWLQRGKUw4SRJzO8%2FDb8hcKRY13ApV0kEPYR0csPoe7APWu4VUeX91Z1zrZSLcAVvZzCw4tDZBjqVAfkALc6REeCTilXiVfc1EqcjwA4sbqfAEVpxBJ64B55wSiulyDJju1WbVlxcOvUPV8BcTIGcOr3EBfrXoRK35EEUzCclnf9W%2BfOU%2BIRHrE8Cd1j91lX6eH%2B5M9uls3QUO%2FAkJrPD1BB%2FxXOygiac11vQxTFq6kiICBo4hEFn6i7S2jx%2F4QM4%2BGRW9fiD7dQLWJNeP2xx&X-Amz-Signature=3e420efd09305e66c47998b7a284527f357c73858359b21025ad5f74b5f775b5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8bb6f67afc146cf5&x-notion-source=api)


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
