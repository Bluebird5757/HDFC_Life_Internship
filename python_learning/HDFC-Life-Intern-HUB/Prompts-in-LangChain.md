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
fetched_at: '2026-12-12T12:57:34.387Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/889b216e-28db-436b-9576-bbecb5dd4467/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RS4SXJLJ%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T125729Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHUaCXVzLXdlc3QtMiJHMEUCIQCGB96ZeTGOyW437TzTuRHR5GTdi8xWq1bucjQhjdOitgIgFghCiz4TiZoGjCz6AVlLWgIZ4HhsUAaJPX4Wq3tHa5Aq%2FwMIPRAAGgw2Mzc0MjMxODM4MDUiDF0KTWZxfW6eHB6V6ircA3CmFH9%2FlTz7uGSQFrLweIGM%2BW5FFELOpLGLnTaOS%2BvxTIYjbC6BaSJJ%2B1Shj17Rvck2qB8RXHCRagzJv59gXddHaJmJd%2BlTJo0PjyyOi3zdlX3bWlIEs2WWZrtX%2FQIsfpvsLKKrwIwdRUnSpZijYLvWJeRopdmwfaqU%2FLTAaNUFKWg6W%2FxF5ga9JFMc64MXT6JYwlUQNzfLX%2F9ofQmYWpx3ItrRzVuX%2BdYUtgiO1HDnncjp5mbrKBFIVBCv4iz7X1u3QNA%2F9HSRJMo063qy5VE3RFhjTqiZLH%2Fy%2BV9c%2BPS1ZaRqiL4glWb3u3i2lL0MAQMleMTtOu7EAwYxnokvb6HDFGbwfG%2FWiUlJZhNvFh8edq%2FqXmwL3LWYriViuZLmKepOK5nBl8NF0UiulNUH325NnVRgo7Bqvy9M3oqlJrUN7q6%2B%2BDqXlwgBmfaC1scKfyVZUVQc4owvih5Bh%2BTrUoHlINI83M6koeCdsooWRTFYtKYeO4B3QhJqNW91xcCJobOdIzuPe3sW%2Bjdq53SweywbEDAAWDclPzEx4jagj3lCH5zWFO%2FDh%2FW0a5R0fHSr3SMwAuWDzb%2FO2GcrtHontd7E1LYx3BC9jz7WOskRnGTJKf9xT4AdaI%2F9jhjUML6B9dgGOqUBcySZdr%2B4OtY2x3u1r69873PHl5JLuYsPODRnLd0Uhd56DtU705FLCtDuUa3qM%2F7KD74O18Jv%2BY4BWl45GCB4j00AL6W5VPxJhmNjWvX7dT0UNktLkFmqKoUgJXLgq2YrOsgF%2BTCmLs%2BY2yFpO6fVUQUbww7LpeFS0Lf1VrqpKqG1nX6EGxfA9Leh5PNQIj8vgwieQORHcT6qerY3onhs5lYNVdgO&X-Amz-Signature=ada58a67c5cbad2754637125d73487584bde2106a46482c8d126b4ecc6b5b065&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0927cf7bbabeb99c&x-notion-source=api)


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
