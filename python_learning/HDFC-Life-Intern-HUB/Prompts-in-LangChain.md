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
fetched_at: '2026-12-24T04:04:41.282Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46634HDNII2%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040435Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQDoymW63TFwRWyWxCYzZwpxhXN3WYHf2DA1ZoOLWQwaHAIhANZnaSwqwPK3B%2B2myImXhaWdTsEBZcb%2FRxIOP%2BBbtoZ7Ko4ECFQQABoMNjM3NDIzMTgzODA1Igxq5jVQy88wovDC5r8q6wP1wyot1KVhGGj25BYtTkzZVWJC6d%2BHlJrsjcX3u3aasZ8u0WYDVlVFepxFXNfHj59GpGoW3QAgJvZMU3DWnHoO7BT%2B5xZZNS%2F77nYYOidG6FQ16B0Lx4RROqXz9rU8hWQFO4%2BsxInJNzvoyoCPmLs%2FlIR3IavlcVONOOzZoOVvieSd44tNgK14AHvMXmLLM%2B8uqTy59WUdgVSBu7O1mPTAcKptMhIpT7rpjyPnCjthagaBEI5B5TZPeeMm6DebxJYK5I4hFpHBu%2BiYOKE2neL8HUGR9bA5G8IHPclKAfFn36pZ0wMBdVyiPcINpXJFZBhAVbFZnC6coPYiGXqUv8BfQKZihp5hQ2PnKVgfGN6v0mumj6Jfk2EEu6HwBZazgwKT2sIEHkSR%2BnXqLXVE%2BbJfcuNkWE1VDKWvdW54zOd6oLpJm%2FA6E4fIa9gYtfZMwpjzR2NlQNj0M1q4EEAtlgDMdVEMZ8R3QuffFxRtaHkLL4%2FYf5kbpw9Nlxol%2B1zz03%2Fly7M9PjgRRsEPtd0UFhP6xt65b9PFOXnjkBS3mS85UP49iAD%2FuP%2BUCyqRwU6oTB8iGq0GQMfFQ2ohMUn5hSSTUAqjqNyyFzwaPyMpqIv9ToTuaQRdTrBL9FaDE9iBuBMyRtKMRcjyFxNnyTDGlrLZBjqVAV1Fd1Ul8KPzBxUZKzOVwH584pjmnDViSrDDRL3buc9LYE3CMU8Nf39eWlnQXPYuMYL703C0FwNwdYF14wI2TgzHwFhvrGQegRlg8Q62%2F6y5Vm9cYGLmhco4D2R7O2rGHZ9dvFL3XumKSxFhHpZWQ5rq8B6bKLFcSTGRIN1f8sXOoFs6GvbpYvCpTDkl87QCa6wEACuM&X-Amz-Signature=bc9c7f3e23bb08eb632f4e065b19b173ec52f535ee74efa3f596cf3a6ccec96d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=98219bf103db3958&x-notion-source=api)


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
