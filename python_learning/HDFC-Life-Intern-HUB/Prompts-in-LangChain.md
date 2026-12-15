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
fetched_at: '2026-12-15T17:36:09.910Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VCJHSIFP%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173603Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDCNpu6nSYy5WiR6sX08Un%2Brd1dvsD9ukdiAqDnB3WVCAiAKwH6IfMWAyg1eDimyqwcoSdSyZJ4UfFyHAN3ChUuAQiqIBAiK%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMC%2Bp5T46yhh3gI9C0KtwDK1w7bacneVNXuFa2TpSjbPbhCUnzgGU0a5ikgvgXjPxQd9F2BagVBszQVJD8Emu8v73fpq1pzEX%2F91zqtTjz7oIlrSm%2Fw29JkE0nT4W2XMl5CIKFPTqyr6D8pclQCEG0w7lAEUoIphYZhpzH%2BEtoqeWunFPU6c0jgiHBlkVSI4qlEGMDlnHkR2%2Fb4o5c9kVt%2BjOpSpf3u60hfdxADYw2yO4oQwv5%2FQfeqlvPRSluS9WnphGhxo1XXWB8eRCp8V%2FkzIiicvtQ8KNOryJ0DBDBkZoA9Jd5v3FL0SICu6Y7TzkuN9nhd199XjW4yhkDhK2faHx2UeAebZxP%2Fh%2FOiS36ICIh1JyoHIStg0xIqwCyoIYfhSoy7f44BFk1X4T5shWEvNq12kGBznzdlxdZSgk3n28DrgWfhlIPjgi%2FU0TvFa2EhxVptsEmgj9%2B0%2B262KLIdwTK0khW0K8yNuYADK5ZMddvwe0ZePFfFlN2JQK4lW%2FI3tOo%2F1yefGXI%2BGcMEh4V0YL40zCap78LcB6enOiJIeccKE%2FrDgzpzGQMqJBf2eVsuHn1SWpujANiqM6DOGSPydxu2PZg5o1%2BsWjsyvNrzG4KVconY14XPdXERXfoHyDTy2aD4QiL6u6XxzAw7OaF2QY6pgGMVBpM4Zm3FDt2BwXypnFhyYL2t8Iil8hxxR779%2BPxwKFjm6g1EbGne5HLFPiTs1QOO%2FA5aAZfjiWf3rS97W%2Fx9CaoJS5ckSSWJWoQM2Vi23FPhEiAIBO8YvvGK74AnligpiYgLBL6z4%2BRqW2Xm3%2B4SsCo4iZ8%2BJeAD3UQbTqGbIVFqUqSxwI9%2BGvjV9FWV2F%2FOLOGUZ1U1e8WatO6UjR1iXOHiXQJ&X-Amz-Signature=b0e88cad704a16b3be06a11edcde29cea60e69fdb3b792241a8b19762299055e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8f7c8d275f6d709f&x-notion-source=api)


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
