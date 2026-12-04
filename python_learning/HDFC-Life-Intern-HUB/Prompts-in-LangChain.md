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
fetched_at: '2026-12-04T12:00:55.147Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4666GUKYTA5%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120050Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCID%2B5M6PzXsLodShDDJgwNes4qXHqN310mOeqeJbH0UkhAiAYx6VKfb%2BgYWI78bb8K5D9pBMFm9Fq80uewn5Lt9r0Ayr%2FAwh7EAAaDDYzNzQyMzE4MzgwNSIM%2BpR%2B5IDsIqKFg%2FQTKtwDC3xSJpQedbCjO7iLkh9TF9XprAjDA4RnjV%2FR2gfQoehrPJY%2B%2FADCntYcY0kg5vwopZcy27b5rj3t2SLD9mNbCS1irLuwhxnhCNnVRyGdb9QuHsm%2B2l5K%2BaCD3UogQXDvcdd77WF0YgVxfNtaoUgJBI5kXKHQ6H%2BvHWQssq1AC7Axi%2B5Nx4GtL%2Ferven9651ClL9xEIzgjitfzmjQAWlxW1JILT1KMTAVJ650MKpgGTBtbY1j5%2F72z1pnV2I8ogvMotBGIVLjExCmJw6YdWxVRLh5uWlPDbDNAfsgJ13CpShPAwHXmA2axRD7cYmDjXqGq%2F20dfghs2mpDtQ0%2F1MRCvg%2B29UAWxQFJcCHYOZTwO7p5A92eBeqrz6qNQEfMRlAopVBZYweeQdfZ%2BWvjihDCcH%2B%2B%2B4awPufhAApTj5eL9cGkbs0D6kLFvFT7cAXbgoG%2FFCeYRKjnXyskL%2BJ%2FTiQxzOAb5fF9VU9zJxPc2YlEW5cg92nOEvlQOpuLxLyQKoQWOmlWU7r8dAjuXV2MObnxBA%2BGwtJJhBEeBcv3KVf%2FcaXZ%2F4DXW6aO1co%2BMc2%2FqrDao8ZBYHkU924aSOmSq%2FhFY1IACNM1nLoxbfl%2Fw%2FiL3Syf3pMxVypF9QR%2FGkwuK%2FK2AY6pgF9t0uY%2FS7%2B6nmcSkJZrTFx1qLD6gBX9%2FVn5Fl8yYRQbOuEDrrCM266a%2FHtosRIZRXr57fRiFLVa6uzA%2BGiJdz3BdK6wHvxi%2FMotHMLrIG3j5L8gtloXtNd8uNN14HPrfwZzKqZTq%2FwTPvir8Yp%2Bmee3hk76H8VxudMkskdB1dLIA%2BG9sRRhqVwwoo8sg0AER7DJ%2F%2BuwecS%2FDoTGT63A81V4imsIH4H&X-Amz-Signature=026e5211a12ccb36aad95447fc9fb00fd047e7e1c1322d4d575ada86c173a610&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
