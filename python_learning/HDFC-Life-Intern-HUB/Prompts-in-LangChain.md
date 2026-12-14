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
fetched_at: '2026-12-14T11:31:48.747Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466S7PP2KA4%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T113141Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIEPahNd0EiI4h%2FRQBgaj5j5ihQSdeLqbkkrmier5CsawAiEAhfQ8k0dq4WE%2FkRdKcaVvV%2Br1eD8C7Ph2B8ejFvUYZLAq%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDPE%2FsrUspNyqqjUAVircA%2FzIpR%2BGxTHqYRsUzYliK6TIex2YP6AX8JyTlbWKzVziNwNEpmo72tXCLyHxYTJA6ck68lw5TRhfLY66ghWnPkIoLwR3kjgsBAsOqH7G2RFiAaz6%2FOKxoNB02a1Xla%2B8a40YeS9NDn0dEpImDhM38DeXt69blo5PawshlHvN7eDn2cFYeRKs6EnR4SBALN1b65sLCDcDXmJDQXQ8ceL3MFpLtB3MPwdorJokXB9h4n5B%2Bm5yx3iNwFROrG1z2xd9ncNhBOgSco5mtlrHIUKwjo0Lc9Eil%2FCMwN8bdD2VjcyHKujklOzLj%2FzX%2BZY%2FQBadNmKJji89GGmfCSHng2czxm%2ByDmlr0kTEeKLzh9oIaoo2aWlusz37rERWhwqi6Kwc4Hrx50xH1QUTDc6x2dG%2B35clFKjlao8BSn4RzSIt4XanLQP%2BOBOxgDNj%2BzmdUDyP35LBh6AnV%2FpHD6CVVSySHi5ZJLwZYHgzgDbuJA%2FblRlo2TOu06mx2E5hgVPD3Z9DUkYLFV4875DWLV2vU1kb89DFOCqlYmqPg0TB2aEqkGiQ2SAReW0H96OsWvizS%2Fw07AmQWDdoblCqPpaEjt1MWHAaqSBycwuNdq3PB7neXgJvuFCSVb4NH9xsPBSdMJH%2F%2FtgGOqUBct9gQUQRk0xkAOZpEgnKmwOSHvqZrRaeyGix%2FFXTc99NhdP6K4AVEWNyFxdqX7HdRBd3lmbkK0A%2BQzXu78VgY6G0E%2FU09H%2BDQkPjclKkLJRkgYtCY8nHIzVNMZu1ECuZ6NyH%2FsxmJ4YksX%2BAzL1MaIE7bT%2BK5U2AWG6CWRMEUl2p0yzU4qjYXYW2EnharWXT8tmwJ8sRl7uM1HdunEqeg%2FoYylAg&X-Amz-Signature=c429caf68ade7cf1fb0b670f4f572548534755e6fcc26cec9ad4e018da8134f9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1ae6ac1d5a9aa6b8&x-notion-source=api)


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
