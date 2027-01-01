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
fetched_at: '2027-01-01T04:37:30.148Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666EWIRVRN%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043724Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIEdsjQKBOJKAVlTtuM%2B2aL2E4si8Pe%2FD8o1HnJvOqhCJAiEA%2FJQ99WC9yAuiN3jhlKvHd85RB%2BFlPmPjJhFUYx27pqoqjgQIFBAAGgw2Mzc0MjMxODM4MDUiDHp6BkiH7mp8s7FwoyrrAwlHD10QZRbXzV1IY8ck122MtL4y62rN6pWJ33pMcNTQ7GkBr5In3Kn7JjIndTR63PbFPeioie6jpPAI44fwjTYbmWAy8bVJXcuHm%2FQFXWsd28etTyEKalzP3eI%2B3yNIpcApMGyAhrxVz9NM2ns19d237o5sqsk0GMxyZ458V2gc98XUU4lSqtRaIfacmV0DHlq%2BVmE2yW6pzedbnlUF7JTIO5esOKlZH4LhI%2FlquiMMZCLeIy7M72KEtqRkK5KR4uMF9bnDNjcOCIZVD1eCBZGF%2BiaG7Z8MAUWogLNN1pR6pKqhSZqX%2FWT%2BKtoxpl10kFfxF8CWBclk4VTs9wMpPGe53hbr4XtnpZPPPgOetYpx77v%2BqjYc1ondwF7eksdfv7csqSCOfG4sbXeeYtGgdBQZ7drC93x9J1mL4WJwIXzfMQL3djOIzLq%2F2d8T3MIKS5hZZEgNF%2FlT%2BGfx0eFKp2wu1IAR9CVlL2IO4JD81b0vyjQjr%2F8Srim93NmPZhpPnTk83wvIpMmD9w%2FflRdF%2BI27yvwWuHJnIW9MzExOYXZ7PHuVeVWBEFrOYkaA2%2Fr6qABEMSxcQ1urHz0xr9KbBJSXlGuCbMWijPhbSh7b3GRGCk5zoaY3pf%2BYLnMIEyfld1phWApd9hwVQup8MPy93NkGOpYBH1Y77As1hFT%2BFQ1BjALR7GZIWzyCDJXajN03F8CcfGSoST2EvuvIBjFm5fZBS5pL4fqBaY1SVyv1%2BMNK39%2FBfq%2BmWaXc4LKWgG7xL1q1Bi5bU2jCvyRZjNDpSvQp3H2iIOe6pP2ATI0CQxDRi0Z5D2ypTn%2FU3n%2BbTT0zc2tzsG0UVWf9g0LZE%2FZFrcTwyahutkdgu7C2&X-Amz-Signature=56b6a14ce4307985376e31383d4b87fb40c4d287da232922b9682ac3fa752a76&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3c2578d31e07d7b2&x-notion-source=api)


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
