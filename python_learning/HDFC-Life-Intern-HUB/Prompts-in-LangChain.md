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
fetched_at: '2026-12-23T03:59:29.454Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RSVDOGBO%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T035923Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJIMEYCIQCdWbdmv8h%2Bx%2BFqDDa5IAYB0Js3hVcCbVATlTM4Pcz9pwIhAM6aX7nlIy6ofbwn9SWQZFN0EwY6%2Fq911pmXMnBuv1FUKo4ECDwQABoMNjM3NDIzMTgzODA1IgzIU4OdQ4Rmm%2BMOTlgq6wMV3SEWMpBUbLWjYcZRksvhogVpkPva9YkEfMuNX9pANVmWc85APwAPOiWJhOK0gdxgDhuA4qwmC0ez1aC63z8r1HaKyf11nsvcn54gQzfQeegQKvix30gdyDTnVT2tBuk4wLuR6%2BMzLLd4doc29OUlM4WUQWxodwii%2BaYAKJJm80Mw8U%2FfcFl6U%2BYKbtgcz6iV4Tstbz9vV%2FhcM3k5AZCise8YXGoYRDCzkD%2F3%2B5hlJ7sz0DBRHjay81btmzqaIDmblVG4sCjfTRszP%2BIGNKNoYtiyv6NBqFB97ErYmuTUIk2EdgoMLMMna9zArOn%2FsVHFfS956BE49tKpaSl%2FnZ0XSYQD%2B4jN6697iI%2Ficwu8C2Fw9RdSmCt0PbUhamUNnZigbze9RfK3W7L3QGO%2B2KOR0rQatiFvNLCSIMWb2%2BV9AhG%2FF6oST%2FKIFENBCmxSneWeppCWGmbIdBl6JM2tEIY0hoZyOPKfVjVy1OHVIE7QVx7X1cC9YQZgpnlBvozK9HLvxbet72Ix6iFkAoazq6wfcSDcDbHUH74Ne2lpRMU5BOo0ZP7HMHzHF7fKW9xiNIqJkI9aF16KiOC2MjOaMX24LGLrdyLaIvUoAkm1GaC%2B29GuDtms2%2FfoSqvv0xCGNz%2F0gUhmpdjwg2VvJjDKi63ZBjqVAd1q4f8MgTMsMQDCwAH%2BRxyFCGGk0kOIlm5VHdWp6MKBls2hrIUaWp0TnkwBlYTO7QCwsnuoWE0dNDHB1bwvBribBt%2FYtH2WKOvoDcVcVZoKKuGtAM4xAGMmRxXtcF7D0%2FbIw8f4GqCaDtQ98XIDXSKfBGrPJ6Ky2Tt9f4k50L9VSXPEFzdwVHg7aG5N5LyEfs10OS5X&X-Amz-Signature=1a302889c8af675c7a8d2358a23e3ba3154ad3a95f9fd610dbe5ffe8b5277ca8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c54347cac3a44f0a&x-notion-source=api)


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
