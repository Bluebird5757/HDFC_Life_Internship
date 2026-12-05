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
fetched_at: '2026-12-05T05:10:25.814Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SI2PVO5K%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T051019Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCqsiAmSFGFq%2BFZ93dtOu9TPz6khFBSVDamDMa0lY6QrQIhAPZwcLoO47Ys9Kh%2ByTblBO9Kcd4ZB1OpH0uT09IT%2BAo%2BKogECI3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwFiElKkvMBYQ5sGBoq3AMn6Au0A0nWyKJsfWXmjuHLN8yQs5z65vfNTbfzQrx4%2F%2BbpvsPq6VYkWyQc0yqN%2BlsM1l5N7z5DNSJ05zBoJmD37sAl9f0O8lZhBPuELEy4sVuUbobxf%2BD06R5p9Ijp6Cale1u3DBC5%2FTLfZYyctxaj0vDpQ9h1GP8mWELxG01J6nsPQLVyTtp9sAXIvwy2j%2B9S7lPdypNJtWZugXpzpzaFetsBZ5KB%2BFHbkb11o0n5aUfhvJRwVPUS%2FPeqfwor3GHaQX31K6USIbEKXpfJoz6KIxBdbdUDDqcpfhI7oBePafM%2BCxY0Joq2rTuwoTLWASnCyVMY9Y2GSlxb4UqNpVFFoBQpmHT473MKfrkesC8wPiU3i3DOopfE6eXLCjnTHEftNrsrxqXU8KJMeyYFqbFFeTTMPpoLeWRdyL1D%2BTxya0WSCFFwZwk8KDrEB8Fyuqx9cyGMhANHkF7clHG8dshP84uFX%2BJ4i%2B1NE0nOievbKPW1M95LoFTRVwUOVacQSY8itE6HNGj0PhH2TDtaNCH43cxE2RiAErw8AtloUh7E1ggb5tfLWbH3hCtNQH6KoLTzVZv60o0bJlvmLx8Xtv3v5qoQt9I1ZFtBUjHFMuxOi5aRGoqnMn07aUS2xTCUmc7YBjqkASvBpyvI3oYRBV%2FghUi8gQxXl7Ci38uetKvoW5JA9n3fLzGaEN5feS36ld577FktyTeRfW%2BRvzzBRKwZtz7rOaNf1g%2BeWzsL4LTmlMsYPb7lHTIg0xCfj8kJ7lk9LUfdFQhprcKjK7m7qhxiqp9hYb3UK28%2BHC3Yhxwj1tYWxBBhxXCrBcE%2FPAFrR0D6fd3LQoQJxbX0xzsqM2v1co2qJsO1R8Ue&X-Amz-Signature=84e358256afff6a54818f60e08558151b1677ef5071eb6ed787bf53a9a6dd199&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
