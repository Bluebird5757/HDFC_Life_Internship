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
fetched_at: '2026-12-28T03:52:38.765Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SZOOBVZA%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035231Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCi7txCIrRqrn3ercOhG4mB6pypxCUj9FLheenxbtztrQIhANG%2BWhm%2Fl7p4kRZulNquh89lFCPXjXW%2BnuSPOADIU9HOKpcECLH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgySuVnGN9mnr54aslcq6wNfnSYvCKc9pK8fQ3WaskyKvTnwCdlIjJ5ayU5VduAkE8VmvalesDBCUqSSAhdj%2BP66ZoJ6KCrM%2BRaDfhLsQVGrorMS0H8kttduXZVWx%2FDYgP8r9CdXu%2B4Z7xvaVz1SP0t5G5oZGrToYv5wvbqc%2Ff5hUK9QEJM%2Bfeoq2guP8ThBut427P8jHXdZlCrpqKSEgR3M5gWiBTgXUBpRrn1GsSW9o0pIgit1XE4sOqK%2B9xk68Vu8AdWSakpCHpyHE8j4g87iBYaBQAHjCRg3tzWNiDVTHCGVJ5vGedbI8qoV7IMU3j6hpX6cldLC6TnA8qvYQ7PlNFtvyr3NABOKf%2BFavJgpNtSn1YcRY2v3jKmXQ60fjO%2F%2B1F%2FGH%2FSCu0d6zAHHTFJ2IS0v2lJND2JNNZKTzbJkamWFvG%2FJpN%2BDjFu47z%2F1%2FbOmI6PVAz8xVEKxIKXxso%2FprWXCqAtfQBAnt4E1y8%2Fd9F3QugjlGmysHXkOteFwT64hJ3lWEmK%2FcjiAFukQCgmtT2RjNMBzqlI1D2MUDTG6RpWufGAmMCmpNkngpvysFKmpVmdJAfSRZwDFDgeTSQmj0%2BmR%2FHvR7WxEwfVbI10WzKm67jt%2Flo4AeaBc79YkFAtjgJcrzUNfdY77La3Bu9tN2GljxGWYqgBLkzCh4cbZBjqVAVXXHd6mnILY56mX3FJZGGHmu2mGV7cybFkI0uT2rP60yy50CcZwWeXxJ9Dx1hyTMb5PaLp4P%2BMS%2FJXCJh8QGtYi7lneeqh1Ep%2ByjHhSlU%2BYjHYG9hsGE0ZRZgHVDJteqDAn%2Bl%2BCTkuSiykjrunmjTszyHFH3kJjdrgblMsqEsmOHE7zeE6aHjnJpZifyZZ8V1yJdeCX&X-Amz-Signature=baa9773068ab331449cede32fbeeaabaa100924823adae600fcf4ec8484be535&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a9337eca8aa7a628&x-notion-source=api)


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
