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
fetched_at: '2026-12-01T12:59:48.761Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WQPXWNJT%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T125942Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJHMEUCIQDF1iJGd0O8duN%2FR2Ed%2Fgt0Y5b%2FeAiQ9NUThEVdG4tAvQIgCnJZeVJaBPP59p%2FZOgUHOgpz%2FRPlh3pv2HZUNNQbE4sq%2FwMINRAAGgw2Mzc0MjMxODM4MDUiDN%2BYF8VzlESJkxTs2SrcA2RvVeY%2BLfc1tpI7WnOqQ2nld8HB6QgKXhJ03Bo6%2BjQ%2FhGVCu010opoIAWNt%2B8dwtdKReLMzLPkevYFp%2FJMqlqYspfPd3HNM5coADSNv5fs0yuU23VRSgeD1naZ0jUn%2BZpCE8WvUWnPcb5KDh7rD1RYirRAgBNyPwFu8kSiXL1eK5rjmaoqjG8%2BFOQM5gfc73CQcIWoxLUoHKpRu%2FOAZ2xek35it1XVhApTFKE%2Ft0FWtVkM6CJZ6qM8LG79x0kvsZ4MURTPUDM5Ff5S4jaonifniGKNNgcx9%2Bz4hYM3jqEQk86AyAqqfTgzYB%2F%2F7JwO7ZBpYASAWK2lkFU%2BJFtQzjksmuBxOA2pU%2F4XWHx%2FXirzUd87rF1ovWcmoeEUQRIK6vamZmN60hZnbo%2F5%2FoQ0d5wFfI5bD4Z2UAS2FphnYZoxw5QgQc4qc48ozQKy4VHlI5zqDKguBPPA8AUy5%2B7OPF19DaWCxWEUlLCSYsvA90%2BVgdfx1MN5uCagZbGLm1LBp18LVv2FfkY9XqpMwJU4%2B43eCrfOhfVlH6xbbwjZ1BTV81s3dyU22gmiIBu7xMRmrqdOiYa%2F9N9T8OIPX3mkhh%2FXXdIe6%2BaWWOdqbF6SVnHpuzznKrepn5Z9QscXjMNL9utgGOqUBvnAMnRCavCr%2B%2FmTTb2tIlR5xpjheGbhud54n1yi3Ooh%2FZHpGRBA48RCKuG1J2JgsQePxMKzqmiiSXXNSjg%2F%2FRAXmmSVga6QC1BBvm6NP6DrIdyHiGgMPJmKq6heUDuT7x5ximR%2BgAFPVFZAMRhzDpC2Ek4DbYBFteup%2BeXBtIaDZIWJDjKKYU%2B%2F32M7zBckelXNbJesLxdAWwq2NK8KGYrv2TmDt&X-Amz-Signature=d9b2f3e63bc676c07624b66558932cfb475f26b4d2c7f2f92388a19bcc7af193&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
