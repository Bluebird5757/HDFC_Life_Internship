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
fetched_at: '2026-12-26T03:48:27.553Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Z2EE6GQ5%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034821Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIC28gyhoFRalz1AGfLUMUiUEYhSYLfram2cJhrMqCUeWAiEAuxbVGp6eCLcLoXDl9UFFhVLrvxwljX266xdSE4IXfbIqjgQIfxAAGgw2Mzc0MjMxODM4MDUiDHr32n%2BcYGm7dcVldSrrA8zJnpmZ2hXXE0PZhi8nCRzu8GT40CiGUPT5CzCRhlORv6kU3BMnv%2FviWXPZIJbHXaAXiazQdfBGrtq7AhQT9Vr%2BNvVr6fzLrTWXgJTxY4%2B1oySOZ5%2FJ6ibXFygNteUnhLr26YBB7R4%2F87MK9iobdlxybvFxLCKQjzFIViPsGmeERwAvZLuClULM9SkkS%2BzBDIsreuSXUZxquo%2FatPyRF%2BhgcA7g3aSQCjnEo7gFSxQzwQl8S8xO3x4NNujoDc1JO1I40lSdic2qRCsR7N%2FvObue3Cy8grvFA7Y3jG5gyhtKDPd7qx%2FeKeQkabefU1%2B8PhOZ3ADYuwQN8Z7mwWFvKIlhj7MR1QAp0CDkLhSWrhGSQ1nx5leSlJzC%2FOxpRgWj%2F8Xv106Av%2BUODKIFeqssmp60qRiACeMOx9iVdaDBg%2Fdxt47bjZPYd2OpFTTjgCf7Jaz5%2Fa%2F4CaGz1CFRSYCp1EgErUiE0dvQdWmJtG1apwsKhaC9wGzcfCQcweJGlnlExUVtCziZqXl6zN5SLsZzhu9cp2bNS8Ylwf328PSeNzFbygEselp%2BmQf0tgxh56ClT6z6cYV6jiFkFbWrV01hjTjkkNqICNn7K7wvRpGyv1tViI7W1PJRcmUlbeg7A6naBswQEoIq1lyKuLucMP%2FYu9kGOpYBhW8kY6XMDrqmjLJLzsROXt1Y%2B%2BqdUYYbRsvcMsYZSG3mAvi5rgWM1ygt2wTugEEVy%2F5tMJWkveKADbTjfRSKJuL4wdOk5TFjNJuMpm%2Fl2eys%2BPCs2vuJ54iNvnucCp1mkZlQo%2FCQLsIuTf%2F8LzrhGyP6ypgu%2Bvgh7TstpjJ1WmBBGUKZwSRJ8EF7p4GpBqfL7zHf8bXu&X-Amz-Signature=b2208d9241a5a3ee01b45630d9262f4df91e57f2ddca8e8e1e9de466b9b20607&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a838b91cf844dbf6&x-notion-source=api)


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
