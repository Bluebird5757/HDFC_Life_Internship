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
fetched_at: '2026-12-29T05:16:03.135Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466U7NKPOR4%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T051557Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAAaCXVzLXdlc3QtMiJIMEYCIQDnKraJLJ4mB9%2Fafm%2BoU5JjGDmMKKufBUi%2Bf%2BknT14V2QIhAJ%2Bxy3fQbIj90vLr8t3bA2lAdGr9EtcqX0Iz97XOXUQlKpcECMj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igxzw97h7W5f9Iwinc0q6wNYPZp52F0AC534fKv9Q%2Bxdll%2BEj71%2Fw7Vht33d0e3VdhW2xcfEDmBXggCzqtDIYhYGIWwh1uk7p2nUJsUtHboG0NJ%2F04CBTW66WEHA7ARn%2B7V2Wqk%2FsL3pu9b0eKUzOMkx2%2BhHEz8MQU34LEQigX1TFM5WNHrJ1eHLmZs7Ez06X%2BSPmEi6GjLlm3vQU75O7CHoXkoxup%2BFXHERKrNa%2FXODrNGbhvBCB9OAYZnxiekHF2KqJmtcUr3rs5ZDy8cJRP%2FKacC1BUuXCC97SfFB8%2BRPMlgEUA2LExIZymETST5rl4eUm5KAQ0ex4AKHvOgfHhhpW6vDCJk0pYYIp9PrTV9W1ampE0kfxRDYneFhT7aXQZvVgPh6Yiejr2zw%2Bgo%2F16bXSQGtD2hR2Si%2FZTTB%2F07FKRXRj63U0DpzX4Pg2G3UbzDbDe7hcS2HsBp2tar9tCOcRiuB9Ua4zcn0a7OlA686ugHYpOuS7TH7Zi0tsD5wobGYxUaCySwCvnP%2BZPNxf9XiyvNtkFbwv39%2BqohXH148t%2FxmNBjCx6APSp%2FPhnbmC5%2FgLHXff06uauuajErGIYHmN%2B6Kx%2F7rM1%2BUAPg34doHHz255olkbSAaPVWXhrqU%2F%2BnbD76YeHNWu9GlJbXw%2Bt8j4WI7efq%2BeORdEDCI6cvZBjqVAYAxrerlG7cuKdzBJO2rhYQE9brOOD2o76u44loQHP91j0oTo75RmlZmUYogkDT%2Fj1l1ipCiH9vg6yqpjqUHxdlJ3n3y4%2F8cYC6X0QdKbwHbYW94BhXXxE8H1npIwF%2BpGIZJvVbWCG8i6dB6eNysfp5ePnTe0qcln69fozER1ry%2FzPEXSlWUeEDGix6LvfcI6%2B80YZiA&X-Amz-Signature=73f46d525b94700dccda373e76773d8ee61d55cc6a4179703e58ea7bdc7b1f73&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=03703e3ccb747ba2&x-notion-source=api)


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
