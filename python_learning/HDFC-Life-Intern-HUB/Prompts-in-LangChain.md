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
fetched_at: '2026-12-11T12:47:05.806Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RDW4IZW3%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T124658Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJHMEUCIFZpepE%2BY5tAdQQRbDuoXZmtyYIeY4vc%2BZcki6v2SNv5AiEAiaf7wVXhtFNnbb7cUuq8bIflT4dIi7E7HKAJyQ4qNZYq%2FwMIIxAAGgw2Mzc0MjMxODM4MDUiDJzIfP5L4gUsRGrDPCrcA8DiAKKlEz9cUm3JvhyTIAxwU4zwWVCioJYd7betZrC9tME1I3AJjQ2fZ9j9%2FXs59wfRO0%2BV%2BN3tnVMwP4%2BJFn3BT5wQz1AJBMtvaNzZwzRNtLiLj0x9GeYItRBT3ie77nnA%2BOTVhx3aj268JQjRHUZSWMxoFoZTUH9AqsdlzzVBD5UXRzkTO5URShfLG9q%2Fbu15SHidVdoiafyZUGU1myTwIu1OMJlv1ZYzXLr4M%2BWi%2B6x%2FTDRwFefgPISVbHcymAFQbV2A%2BnMZReagxgLBSbaSMN%2Bxz2YClBR0g18L8w1RNV7QhwFjHaCEhisyrF17FAIdiSm1ftyJt7sVxboPjGSet9yswlPFozjF3Ap1%2Faypj2x6uPemXbJcjhS9NxLPNN6h13yTZxXWK0NqHOjYnP%2BLVzjTqaeRsTEqE3tpTxORv4l9RYroSKlcktRxXc2lDKmvBwAt8XZmYdGcCpDNEXftjUa1NkGuQ85azlJpGtEnj4cV%2FUDoFgkF2ZF%2FYnPfj8Rwpfrg8pAeA%2Bd4Q1j%2FIp4VSCCwupa3BKM4Gp%2FrCOy9e98dU4iB%2BjIZUFUJIYgKI7eZLl57Xo80xfPYRCav2cUAniPi1GI4wwGvZtauVtHUW3KoLm2YuKuNpiamMPqr79gGOqUBbh0RpxR7KE6ZlQXqLdvoXLPcyZezelbomVmFcS6yxmef3Ybd7juRQV5vNIpNBMHaGIBTGdH9%2BG4GROl2pVY11jrRUiMSHHJK94Y%2FiNSi8sbAwXT%2FEXIxm651gFziNhVtxeqIGZ%2BFt0MgwCEEkJ9erjhNhvfV1b1cmGVRruXz0x6mlz7pgQFBCoLPogQEXjd620x8Y0UGJ5UNulposmyc%2F3qdYh0a&X-Amz-Signature=0edcd0e607461214c70f87040a0765e868036ae73a63e1de88f0bf0618a9d24f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3fc1d70ced15ec5e&x-notion-source=api)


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
