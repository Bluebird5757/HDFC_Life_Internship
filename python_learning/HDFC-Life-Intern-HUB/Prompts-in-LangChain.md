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
fetched_at: '2026-11-29T04:35:01.103Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TVJR75QF%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T043455Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJHMEUCIQC0%2BWQA8yvHUp45xcpjv%2FSohN4xNYAZ0pd3GugCrnSutAIgCFt6Vpnjw2%2FNjPiO3Nif7Ow%2FrKY8DKolQECXDyLzUMAqiAQI%2Bf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIIqiArm1GtGrTtE%2BCrcAz4sxuB2MmpnMAoHDr7YJd93HOpG2q08TsXuhyGfhXdtdDyTHjIvvE%2BkjrLT8deiAwbqVf%2Bvz2y0qzTGoeErcwEEJMyfMfnpV%2FTbGyg9T5s7%2FT6vfMfs6shejdzQtTjKdSqRoKX2m6%2BAVL56XtsBe7443OIMnzhwWyaC7atp5nSZrJwlyvB9WPQAF%2FFKTVRfrG4tDbTMxqJGD4ICw9FmTSMEKLmHK3u4fGeOzBiYpUJBwsh%2BieYyNj1zeyH%2BsT6nrd7ol7N9jWRuowa7W35bKixuA9oY2TPy4w8pXqNGI6eb%2BYrQlJkNUlrH4zxiwb3Kgn8XZC2mRISLeufBC8%2BYlcposVe2DooYR9XJK5n3ZpETm1JdWCmioS%2FbltQZargsJmuFc6ne2vSoCUkUTjyPtHrkBv56wzY9QtmdmlZnf7r%2FmlYVvrcy2rNxXDOd7Ar4r4hvlPaAv7A5VH2qsjLjJ3KoZSf5sCx8oGJa0clJPw36ugtLri8hSvEWPwZzPlmR%2FIaFt0GyAXIIwgwOmoi2jDNnBVC9HCcsKN0PDNdOgPHx1wZ4WinbEq4oG6PfzxARrvVdJCM0GYONezw3%2FO6rZ1a2ItiuTf9y5Xaj3MFnfXO4tRChcoAvE6Ybsa60MPLSrdgGOqUBwoD4bOZ%2F0DBphk7hQ5Dop2FiR0mD8XvMCQJ6Fl5kukRS%2Bzi49S33aet4ma0lhY67E9U8Tnvb5alG4hCiTYxRVDOYDp9c55Pp0RepEzHCtlb2MLlQgyeK71cVDWVc1kz8FsMuGvchF0GJGLZbIGkhb%2FbCjweMa%2FCmAdqeDjWa41fkjjoaFZ%2BFLKTF3iE%2FjoApkR94CKwATyUCdtYYXMt0wWxqAMm2&X-Amz-Signature=70e645d4a30c4c7c1f74ff6c64f3795fd9c4478ad53e17f42c2d57210d6cfe6a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
