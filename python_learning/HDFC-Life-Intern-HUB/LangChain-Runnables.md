---
notion_id: 3c84fa76-9938-80fd-a16b-f5c2003af0e6
notion_url: https://app.notion.com/p/LangChain-Runnables-3c84fa76993880fda16bf5c2003af0e6
title: LangChain Runnables
source_file: /home/runner/work/HDFC_Life_Internship/HDFC_Life_Internship/python_learning/.notion.txt
source_line: 1
last_edited_time: '2026-08-26T18:21:00.000Z'
notion_parent:
  type: page_id
  page_id: 3b74fa76-9938-8028-a9a9-db4ca8197e34
fetched_at: '2026-12-29T05:16:03.458Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

Earlier in LangChain there were only components like models and prompts and retreivers and parsers and document loaders then the Devs thought of making chains where we can send in the components that can are kind of being called in every program but they made so many chains that it became difficult to remember them and that also increased the load so they made runnables which are like LEGO blocks for connecting components or chains and making runnables out of them and if we connect one runnable module with another that is called a runnable.


The code without llm chain:-


```python
import random

class NakliLLM:
    def __init__(self):
        print('LLM Created')

    def predict(self,prompt):

        response=[
            'AI stands for Artificial Intelligence',
            'Delhi is the capital of India'
        ]
        return {'response':random.choice(response)}

class NakliPromptTemplate:
    def __init__(self,template):
        self.template=template

    def format(self,input_dict):
        return self.template.format(**input_dict)

llm=NakliLLM()
template=NakliPromptTemplate(
    template='Write a poem on {topic}'
)
prompt=template.format({'topic':'AI'})
print(llm.predict(prompt))
```


with chain:-


```python
import random

class NakliLLM:
    def __init__(self):
        print('LLM Created')

    def predict(self,prompt):

        response=[
            'AI stands for Artificial Intelligence',
            'Delhi is the capital of India'
        ]
        return {'response':random.choice(response)}

class NakliPromptTemplate:
    def __init__(self,template):
        self.template=template

    def format(self,input_dict):
        return self.template.format(**input_dict)

class NakliLLMChain:
    def __init__(self,template,llm):
        self.template=template
        self.llm=llm

    def run(self,input_data):
        prompt=self.template.format(input_data)
        result = self.llm.predict(prompt)
        return result['response']

llm=NakliLLM()
template=NakliPromptTemplate(
    template='Write a poem on {topic}'
)
chain=NakliLLMChain(template,llm)
print(chain.run({'topic':'run'}))
```


but as you can see this is not standardized and like this we have to create different functions such as run , format , parse and much more for different classes but with the help of runnables or like how they created with one standard method invoke mainly this can be eased out


with runnables:-


```python
import random
from abc import ABC,abstractmethod

class Runnable(ABC):
    @abstractmethod
    def invoke(input_data):
        pass

class NakliLLM(Runnable):
    def __init__(self):
        print('LLM Created')
    def invoke(self,prompt):
        response=[
                    'AI stands for Artificial Intelligence',
                    'Delhi is the capital of India'
                ]
        return {'response':random.choice(response)}

    def predict(self,prompt):
        response=[
            'AI stands for Artificial Intelligence',
            'Delhi is the capital of India'
        ]
        return {'response':random.choice(response)}

class NakliPromptTemplate(Runnable):
    def __init__(self,template):
        self.template=template

    def invoke(self,input_dict):
            return self.template.format(**input_dict)

    def format(self,input_dict):
        return self.template.format(**input_dict)

class NakliParser(Runnable):
    def __init__(self):
        pass

    def invoke(self,input_data):
        return input_data['response']

class RunnableConnector(Runnable):
    def __init__(self,runnable_list):
        self.runnable_list=runnable_list

    def invoke(self,input_data):
        for runnables in self.runnable_list:
            input_data=runnables.invoke(input_data)
        return input_data
    
llm=NakliLLM()
template=NakliPromptTemplate(
    template='Write a poem on {topic}'
)
parser=NakliParser()
chain=RunnableConnector([template,llm,parser])
print(chain.invoke({'topic':'AI'}))
```


now with two chains:-


```python
llm=NakliLLM()
template1=NakliPromptTemplate(
    template='Write a poem on {topic}'
)
template2=NakliPromptTemplate(
    template='Write a summary on {response}'
)
parser=NakliParser()
chain1=RunnableConnector([template1,llm])
chain2=RunnableConnector([template2,llm,parser])
final_chain=RunnableConnector([chain1,chain2])
print(final_chain.invoke({'topic':'AI'}))

# or
# you could have done
chain=RunnableConnector([template1,llm,template2,llm,parser])
print(chain.invoke({'topic':'AI'}))
```


### There are two types of runnables:


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZYB2X2OM%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T051557Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAAaCXVzLXdlc3QtMiJHMEUCIQC3y78SG%2B8LmaCtZKU7kJ5A7PLT3sEsVJkPzZ%2BmsjdK4wIgc8qr%2B4Cd0FkkubI%2FXsR0owIqX%2FHKk1R2wqAp6HIBWf0qlwQIyf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNA5zit6sJBqOKGt9SrrA1UTIPtu2iUJK2C6mNy8C19aB9vSDAWB3jcHSF0w5fH2NmxDjnfvFcx1W2oOYKEpf%2Fa7hJ1oW3ySYeAAlcWX1IuPe7FhreBn4Nl9PDo2Zk9%2F%2FAN4TFIS3Zn0dc64WGaLJar4d7N2OaOVwI3AG9uWwielR26rTzW%2Ff2ilFF41GPqlVp0sJSs4G%2FiOFQiXtBScC1O1bW5QdbvLHqyQPcHKSQKmQD8keH%2F99xPocskT0%2FwKAyQhbXSd1SguIhjDvvykQpXFVliDo3%2BXjOgyf1ZWPRwpo%2BjgCEOg0h2sraSi7IQoHSyUEmQniAaYxt08QHJWG2KGKN0fMWjQhlIQA7MXeNFlMWCeripp2sOg4Ua0FHeTqG45XS6wj8sZLpeqCH3IgD7NZ67cQX4yCXH%2FNDTK7r%2FyJJhIi684dl07O0zqiVgTE7yI0QvEUBJB5Cg5M8Rh65LAvXD%2BAsAkftb1gVCXV6TbBPUNq%2BEne5wIYLmQyOd5us7%2BOc0Z3Di%2BGFjgNt5Im1xQ3Mqi6gXPsapp2S0k1yjbJa2eyysQcIG0EImeXq0rJeE31F5CWoJ5Wiks91oablPFN5RqAHRxj5v7J6wR1TpKZHPB93J2kRnkUnVbWC8TO6JZAqTUjquQSY14kOcMHPhbDq5h40LntArgMO73y9kGOpYB4exwu5LQcvZ%2BrgK55RAdzLIM%2Bb0et1efSn8USTZvFcWete9X20D788TrvCRnivQkD6HSa7Gn2wCxCRd7s8jRgNYNqZUs8OB3q4ZyCoT6cgk8jhKTxTAVaEXx%2Fwb7OQlVYWDU7Gs4%2FBFwFyL9hvSyEzQ3dl33OBUn2216mzSFzzpdGXufguF9W4tMbxT1RGNv%2FjXT6yV8&X-Amz-Signature=dafe7e105622d3f9142bf0743af7e5fe6752a560e0173ef9d05c4616665a42b3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=30a1e5c21fc152e7&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZYB2X2OM%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T051557Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAAaCXVzLXdlc3QtMiJHMEUCIQC3y78SG%2B8LmaCtZKU7kJ5A7PLT3sEsVJkPzZ%2BmsjdK4wIgc8qr%2B4Cd0FkkubI%2FXsR0owIqX%2FHKk1R2wqAp6HIBWf0qlwQIyf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNA5zit6sJBqOKGt9SrrA1UTIPtu2iUJK2C6mNy8C19aB9vSDAWB3jcHSF0w5fH2NmxDjnfvFcx1W2oOYKEpf%2Fa7hJ1oW3ySYeAAlcWX1IuPe7FhreBn4Nl9PDo2Zk9%2F%2FAN4TFIS3Zn0dc64WGaLJar4d7N2OaOVwI3AG9uWwielR26rTzW%2Ff2ilFF41GPqlVp0sJSs4G%2FiOFQiXtBScC1O1bW5QdbvLHqyQPcHKSQKmQD8keH%2F99xPocskT0%2FwKAyQhbXSd1SguIhjDvvykQpXFVliDo3%2BXjOgyf1ZWPRwpo%2BjgCEOg0h2sraSi7IQoHSyUEmQniAaYxt08QHJWG2KGKN0fMWjQhlIQA7MXeNFlMWCeripp2sOg4Ua0FHeTqG45XS6wj8sZLpeqCH3IgD7NZ67cQX4yCXH%2FNDTK7r%2FyJJhIi684dl07O0zqiVgTE7yI0QvEUBJB5Cg5M8Rh65LAvXD%2BAsAkftb1gVCXV6TbBPUNq%2BEne5wIYLmQyOd5us7%2BOc0Z3Di%2BGFjgNt5Im1xQ3Mqi6gXPsapp2S0k1yjbJa2eyysQcIG0EImeXq0rJeE31F5CWoJ5Wiks91oablPFN5RqAHRxj5v7J6wR1TpKZHPB93J2kRnkUnVbWC8TO6JZAqTUjquQSY14kOcMHPhbDq5h40LntArgMO73y9kGOpYB4exwu5LQcvZ%2BrgK55RAdzLIM%2Bb0et1efSn8USTZvFcWete9X20D788TrvCRnivQkD6HSa7Gn2wCxCRd7s8jRgNYNqZUs8OB3q4ZyCoT6cgk8jhKTxTAVaEXx%2Fwb7OQlVYWDU7Gs4%2FBFwFyL9hvSyEzQ3dl33OBUn2216mzSFzzpdGXufguF9W4tMbxT1RGNv%2FjXT6yV8&X-Amz-Signature=a121d59090e695d35fc3678126bb7ff92764e384d9bc5b7f9f46c2d1c5f43f5b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=675d9330f986a15e&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZYB2X2OM%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T051557Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAAaCXVzLXdlc3QtMiJHMEUCIQC3y78SG%2B8LmaCtZKU7kJ5A7PLT3sEsVJkPzZ%2BmsjdK4wIgc8qr%2B4Cd0FkkubI%2FXsR0owIqX%2FHKk1R2wqAp6HIBWf0qlwQIyf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNA5zit6sJBqOKGt9SrrA1UTIPtu2iUJK2C6mNy8C19aB9vSDAWB3jcHSF0w5fH2NmxDjnfvFcx1W2oOYKEpf%2Fa7hJ1oW3ySYeAAlcWX1IuPe7FhreBn4Nl9PDo2Zk9%2F%2FAN4TFIS3Zn0dc64WGaLJar4d7N2OaOVwI3AG9uWwielR26rTzW%2Ff2ilFF41GPqlVp0sJSs4G%2FiOFQiXtBScC1O1bW5QdbvLHqyQPcHKSQKmQD8keH%2F99xPocskT0%2FwKAyQhbXSd1SguIhjDvvykQpXFVliDo3%2BXjOgyf1ZWPRwpo%2BjgCEOg0h2sraSi7IQoHSyUEmQniAaYxt08QHJWG2KGKN0fMWjQhlIQA7MXeNFlMWCeripp2sOg4Ua0FHeTqG45XS6wj8sZLpeqCH3IgD7NZ67cQX4yCXH%2FNDTK7r%2FyJJhIi684dl07O0zqiVgTE7yI0QvEUBJB5Cg5M8Rh65LAvXD%2BAsAkftb1gVCXV6TbBPUNq%2BEne5wIYLmQyOd5us7%2BOc0Z3Di%2BGFjgNt5Im1xQ3Mqi6gXPsapp2S0k1yjbJa2eyysQcIG0EImeXq0rJeE31F5CWoJ5Wiks91oablPFN5RqAHRxj5v7J6wR1TpKZHPB93J2kRnkUnVbWC8TO6JZAqTUjquQSY14kOcMHPhbDq5h40LntArgMO73y9kGOpYB4exwu5LQcvZ%2BrgK55RAdzLIM%2Bb0et1efSn8USTZvFcWete9X20D788TrvCRnivQkD6HSa7Gn2wCxCRd7s8jRgNYNqZUs8OB3q4ZyCoT6cgk8jhKTxTAVaEXx%2Fwb7OQlVYWDU7Gs4%2FBFwFyL9hvSyEzQ3dl33OBUn2216mzSFzzpdGXufguF9W4tMbxT1RGNv%2FjXT6yV8&X-Amz-Signature=358e9eef3bbb67def5c60da320784ef235df7899d4f9ea4923451a1b852594f9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f30404f20b626541&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZYB2X2OM%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T051557Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAAaCXVzLXdlc3QtMiJHMEUCIQC3y78SG%2B8LmaCtZKU7kJ5A7PLT3sEsVJkPzZ%2BmsjdK4wIgc8qr%2B4Cd0FkkubI%2FXsR0owIqX%2FHKk1R2wqAp6HIBWf0qlwQIyf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNA5zit6sJBqOKGt9SrrA1UTIPtu2iUJK2C6mNy8C19aB9vSDAWB3jcHSF0w5fH2NmxDjnfvFcx1W2oOYKEpf%2Fa7hJ1oW3ySYeAAlcWX1IuPe7FhreBn4Nl9PDo2Zk9%2F%2FAN4TFIS3Zn0dc64WGaLJar4d7N2OaOVwI3AG9uWwielR26rTzW%2Ff2ilFF41GPqlVp0sJSs4G%2FiOFQiXtBScC1O1bW5QdbvLHqyQPcHKSQKmQD8keH%2F99xPocskT0%2FwKAyQhbXSd1SguIhjDvvykQpXFVliDo3%2BXjOgyf1ZWPRwpo%2BjgCEOg0h2sraSi7IQoHSyUEmQniAaYxt08QHJWG2KGKN0fMWjQhlIQA7MXeNFlMWCeripp2sOg4Ua0FHeTqG45XS6wj8sZLpeqCH3IgD7NZ67cQX4yCXH%2FNDTK7r%2FyJJhIi684dl07O0zqiVgTE7yI0QvEUBJB5Cg5M8Rh65LAvXD%2BAsAkftb1gVCXV6TbBPUNq%2BEne5wIYLmQyOd5us7%2BOc0Z3Di%2BGFjgNt5Im1xQ3Mqi6gXPsapp2S0k1yjbJa2eyysQcIG0EImeXq0rJeE31F5CWoJ5Wiks91oablPFN5RqAHRxj5v7J6wR1TpKZHPB93J2kRnkUnVbWC8TO6JZAqTUjquQSY14kOcMHPhbDq5h40LntArgMO73y9kGOpYB4exwu5LQcvZ%2BrgK55RAdzLIM%2Bb0et1efSn8USTZvFcWete9X20D788TrvCRnivQkD6HSa7Gn2wCxCRd7s8jRgNYNqZUs8OB3q4ZyCoT6cgk8jhKTxTAVaEXx%2Fwb7OQlVYWDU7Gs4%2FBFwFyL9hvSyEzQ3dl33OBUn2216mzSFzzpdGXufguF9W4tMbxT1RGNv%2FjXT6yV8&X-Amz-Signature=fbdaf9c9cf116ab4a307614940ade1a5f7a93c12eda6d787b4f6d66e1bf429fe&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5986bbd5e7557dad&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZYB2X2OM%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T051557Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAAaCXVzLXdlc3QtMiJHMEUCIQC3y78SG%2B8LmaCtZKU7kJ5A7PLT3sEsVJkPzZ%2BmsjdK4wIgc8qr%2B4Cd0FkkubI%2FXsR0owIqX%2FHKk1R2wqAp6HIBWf0qlwQIyf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNA5zit6sJBqOKGt9SrrA1UTIPtu2iUJK2C6mNy8C19aB9vSDAWB3jcHSF0w5fH2NmxDjnfvFcx1W2oOYKEpf%2Fa7hJ1oW3ySYeAAlcWX1IuPe7FhreBn4Nl9PDo2Zk9%2F%2FAN4TFIS3Zn0dc64WGaLJar4d7N2OaOVwI3AG9uWwielR26rTzW%2Ff2ilFF41GPqlVp0sJSs4G%2FiOFQiXtBScC1O1bW5QdbvLHqyQPcHKSQKmQD8keH%2F99xPocskT0%2FwKAyQhbXSd1SguIhjDvvykQpXFVliDo3%2BXjOgyf1ZWPRwpo%2BjgCEOg0h2sraSi7IQoHSyUEmQniAaYxt08QHJWG2KGKN0fMWjQhlIQA7MXeNFlMWCeripp2sOg4Ua0FHeTqG45XS6wj8sZLpeqCH3IgD7NZ67cQX4yCXH%2FNDTK7r%2FyJJhIi684dl07O0zqiVgTE7yI0QvEUBJB5Cg5M8Rh65LAvXD%2BAsAkftb1gVCXV6TbBPUNq%2BEne5wIYLmQyOd5us7%2BOc0Z3Di%2BGFjgNt5Im1xQ3Mqi6gXPsapp2S0k1yjbJa2eyysQcIG0EImeXq0rJeE31F5CWoJ5Wiks91oablPFN5RqAHRxj5v7J6wR1TpKZHPB93J2kRnkUnVbWC8TO6JZAqTUjquQSY14kOcMHPhbDq5h40LntArgMO73y9kGOpYB4exwu5LQcvZ%2BrgK55RAdzLIM%2Bb0et1efSn8USTZvFcWete9X20D788TrvCRnivQkD6HSa7Gn2wCxCRd7s8jRgNYNqZUs8OB3q4ZyCoT6cgk8jhKTxTAVaEXx%2Fwb7OQlVYWDU7Gs4%2FBFwFyL9hvSyEzQ3dl33OBUn2216mzSFzzpdGXufguF9W4tMbxT1RGNv%2FjXT6yV8&X-Amz-Signature=dbcbe9021b267f8b04bf91c4b0642630b6c3adf81f8285e760ccecc7c60aa312&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c1b2f4ba1b368719&x-notion-source=api)


why do we need it RunnablePassThrough suppose in the examplew where we have to generate a joke on a topic and then explanation of the joke in that if we use RunnableSequence we dont get to see the joke itself so we can make the Runnable like this:-


```python
from langchain_google_genai import ChatGoogleGenerativeAI
from dotenv import load_dotenv
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnableParallel,RunnableSequence,RunnablePassthrough

load_dotenv()

model=ChatGoogleGenerativeAI(model='gemini-3.6-flash')
parser=StrOutputParser()

prompt1 = PromptTemplate(
    template='Generate a joke on the topic \n {topic}',
    input_variables=['topic']
)

prompt2= PromptTemplate(
    template='Give the explanation on the joke \n {joke}',
    input_variables=['joke']
)

joke_gen_chain= RunnableSequence(prompt1,model,parser)
Parallel_chain=RunnableParallel({
    'Joke':RunnablePassthrough(),
    'Explanation':RunnableSequence(prompt2,model,parser)
})
merge_chain=RunnableSequence(joke_gen_chain,Parallel_chain)
print(merge_chain.invoke({'topic':'Black Hole'}))
```


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZYB2X2OM%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T051557Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAAaCXVzLXdlc3QtMiJHMEUCIQC3y78SG%2B8LmaCtZKU7kJ5A7PLT3sEsVJkPzZ%2BmsjdK4wIgc8qr%2B4Cd0FkkubI%2FXsR0owIqX%2FHKk1R2wqAp6HIBWf0qlwQIyf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNA5zit6sJBqOKGt9SrrA1UTIPtu2iUJK2C6mNy8C19aB9vSDAWB3jcHSF0w5fH2NmxDjnfvFcx1W2oOYKEpf%2Fa7hJ1oW3ySYeAAlcWX1IuPe7FhreBn4Nl9PDo2Zk9%2F%2FAN4TFIS3Zn0dc64WGaLJar4d7N2OaOVwI3AG9uWwielR26rTzW%2Ff2ilFF41GPqlVp0sJSs4G%2FiOFQiXtBScC1O1bW5QdbvLHqyQPcHKSQKmQD8keH%2F99xPocskT0%2FwKAyQhbXSd1SguIhjDvvykQpXFVliDo3%2BXjOgyf1ZWPRwpo%2BjgCEOg0h2sraSi7IQoHSyUEmQniAaYxt08QHJWG2KGKN0fMWjQhlIQA7MXeNFlMWCeripp2sOg4Ua0FHeTqG45XS6wj8sZLpeqCH3IgD7NZ67cQX4yCXH%2FNDTK7r%2FyJJhIi684dl07O0zqiVgTE7yI0QvEUBJB5Cg5M8Rh65LAvXD%2BAsAkftb1gVCXV6TbBPUNq%2BEne5wIYLmQyOd5us7%2BOc0Z3Di%2BGFjgNt5Im1xQ3Mqi6gXPsapp2S0k1yjbJa2eyysQcIG0EImeXq0rJeE31F5CWoJ5Wiks91oablPFN5RqAHRxj5v7J6wR1TpKZHPB93J2kRnkUnVbWC8TO6JZAqTUjquQSY14kOcMHPhbDq5h40LntArgMO73y9kGOpYB4exwu5LQcvZ%2BrgK55RAdzLIM%2Bb0et1efSn8USTZvFcWete9X20D788TrvCRnivQkD6HSa7Gn2wCxCRd7s8jRgNYNqZUs8OB3q4ZyCoT6cgk8jhKTxTAVaEXx%2Fwb7OQlVYWDU7Gs4%2FBFwFyL9hvSyEzQ3dl33OBUn2216mzSFzzpdGXufguF9W4tMbxT1RGNv%2FjXT6yV8&X-Amz-Signature=a5e85cad6e8776c453d7be239b391ee08227f088c206d45dad14b0c39d022bdb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ddc78200fd3f62ce&x-notion-source=api)


```python
#example 1
from langchain_core.runnables import RunnableLambda
def word_counter(text):
	return len(text.split())
runnable_word_counter=RunnableLambda(word_counter)
print(runnable_word_couner.invoke('how many words are there?'))

#example 2
from langchain_google_genai import ChatGoogleGenerativeAI
from dotenv import load_dotenv
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnableParallel,RunnableSequence,RunnablePassthrough,RunnableLambda

load_dotenv()
def word_count(text):
    return len(text.split())

model=ChatGoogleGenerativeAI(model='gemini-3.6-flash')
parser=StrOutputParser()

prompt1 = PromptTemplate(
    template='Generate a joke on the topic \n {topic}',
    input_variables=['topic']
)

joke_gen_chain= RunnableSequence(prompt1,model,parser)
Parallel_chain=RunnableParallel({
    'Joke':RunnablePassthrough(),
    'Word_count':RunnableLambda(word_count) # or RunnableLambda(lambda x: len(x.split()))
})

final_chain= RunnableSequence(joke_gen_chain,Parallel_chain)
print(final_chain.invoke({'topic':'cricket'}))
```


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZYB2X2OM%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T051557Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAAaCXVzLXdlc3QtMiJHMEUCIQC3y78SG%2B8LmaCtZKU7kJ5A7PLT3sEsVJkPzZ%2BmsjdK4wIgc8qr%2B4Cd0FkkubI%2FXsR0owIqX%2FHKk1R2wqAp6HIBWf0qlwQIyf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNA5zit6sJBqOKGt9SrrA1UTIPtu2iUJK2C6mNy8C19aB9vSDAWB3jcHSF0w5fH2NmxDjnfvFcx1W2oOYKEpf%2Fa7hJ1oW3ySYeAAlcWX1IuPe7FhreBn4Nl9PDo2Zk9%2F%2FAN4TFIS3Zn0dc64WGaLJar4d7N2OaOVwI3AG9uWwielR26rTzW%2Ff2ilFF41GPqlVp0sJSs4G%2FiOFQiXtBScC1O1bW5QdbvLHqyQPcHKSQKmQD8keH%2F99xPocskT0%2FwKAyQhbXSd1SguIhjDvvykQpXFVliDo3%2BXjOgyf1ZWPRwpo%2BjgCEOg0h2sraSi7IQoHSyUEmQniAaYxt08QHJWG2KGKN0fMWjQhlIQA7MXeNFlMWCeripp2sOg4Ua0FHeTqG45XS6wj8sZLpeqCH3IgD7NZ67cQX4yCXH%2FNDTK7r%2FyJJhIi684dl07O0zqiVgTE7yI0QvEUBJB5Cg5M8Rh65LAvXD%2BAsAkftb1gVCXV6TbBPUNq%2BEne5wIYLmQyOd5us7%2BOc0Z3Di%2BGFjgNt5Im1xQ3Mqi6gXPsapp2S0k1yjbJa2eyysQcIG0EImeXq0rJeE31F5CWoJ5Wiks91oablPFN5RqAHRxj5v7J6wR1TpKZHPB93J2kRnkUnVbWC8TO6JZAqTUjquQSY14kOcMHPhbDq5h40LntArgMO73y9kGOpYB4exwu5LQcvZ%2BrgK55RAdzLIM%2Bb0et1efSn8USTZvFcWete9X20D788TrvCRnivQkD6HSa7Gn2wCxCRd7s8jRgNYNqZUs8OB3q4ZyCoT6cgk8jhKTxTAVaEXx%2Fwb7OQlVYWDU7Gs4%2FBFwFyL9hvSyEzQ3dl33OBUn2216mzSFzzpdGXufguF9W4tMbxT1RGNv%2FjXT6yV8&X-Amz-Signature=f53f433b20fabd39f001a828e4290508f6637084daa92d52fe9b8d9ae894d725&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=62902c7c99b68aa9&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZYB2X2OM%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T051557Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAAaCXVzLXdlc3QtMiJHMEUCIQC3y78SG%2B8LmaCtZKU7kJ5A7PLT3sEsVJkPzZ%2BmsjdK4wIgc8qr%2B4Cd0FkkubI%2FXsR0owIqX%2FHKk1R2wqAp6HIBWf0qlwQIyf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNA5zit6sJBqOKGt9SrrA1UTIPtu2iUJK2C6mNy8C19aB9vSDAWB3jcHSF0w5fH2NmxDjnfvFcx1W2oOYKEpf%2Fa7hJ1oW3ySYeAAlcWX1IuPe7FhreBn4Nl9PDo2Zk9%2F%2FAN4TFIS3Zn0dc64WGaLJar4d7N2OaOVwI3AG9uWwielR26rTzW%2Ff2ilFF41GPqlVp0sJSs4G%2FiOFQiXtBScC1O1bW5QdbvLHqyQPcHKSQKmQD8keH%2F99xPocskT0%2FwKAyQhbXSd1SguIhjDvvykQpXFVliDo3%2BXjOgyf1ZWPRwpo%2BjgCEOg0h2sraSi7IQoHSyUEmQniAaYxt08QHJWG2KGKN0fMWjQhlIQA7MXeNFlMWCeripp2sOg4Ua0FHeTqG45XS6wj8sZLpeqCH3IgD7NZ67cQX4yCXH%2FNDTK7r%2FyJJhIi684dl07O0zqiVgTE7yI0QvEUBJB5Cg5M8Rh65LAvXD%2BAsAkftb1gVCXV6TbBPUNq%2BEne5wIYLmQyOd5us7%2BOc0Z3Di%2BGFjgNt5Im1xQ3Mqi6gXPsapp2S0k1yjbJa2eyysQcIG0EImeXq0rJeE31F5CWoJ5Wiks91oablPFN5RqAHRxj5v7J6wR1TpKZHPB93J2kRnkUnVbWC8TO6JZAqTUjquQSY14kOcMHPhbDq5h40LntArgMO73y9kGOpYB4exwu5LQcvZ%2BrgK55RAdzLIM%2Bb0et1efSn8USTZvFcWete9X20D788TrvCRnivQkD6HSa7Gn2wCxCRd7s8jRgNYNqZUs8OB3q4ZyCoT6cgk8jhKTxTAVaEXx%2Fwb7OQlVYWDU7Gs4%2FBFwFyL9hvSyEzQ3dl33OBUn2216mzSFzzpdGXufguF9W4tMbxT1RGNv%2FjXT6yV8&X-Amz-Signature=217be372616ae34e3f02bf26dc832438f98d356443cf12618cfa0227a930fea4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=470be883ab6d091d&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZYB2X2OM%2F20261229%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261229T051557Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEAAaCXVzLXdlc3QtMiJHMEUCIQC3y78SG%2B8LmaCtZKU7kJ5A7PLT3sEsVJkPzZ%2BmsjdK4wIgc8qr%2B4Cd0FkkubI%2FXsR0owIqX%2FHKk1R2wqAp6HIBWf0qlwQIyf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNA5zit6sJBqOKGt9SrrA1UTIPtu2iUJK2C6mNy8C19aB9vSDAWB3jcHSF0w5fH2NmxDjnfvFcx1W2oOYKEpf%2Fa7hJ1oW3ySYeAAlcWX1IuPe7FhreBn4Nl9PDo2Zk9%2F%2FAN4TFIS3Zn0dc64WGaLJar4d7N2OaOVwI3AG9uWwielR26rTzW%2Ff2ilFF41GPqlVp0sJSs4G%2FiOFQiXtBScC1O1bW5QdbvLHqyQPcHKSQKmQD8keH%2F99xPocskT0%2FwKAyQhbXSd1SguIhjDvvykQpXFVliDo3%2BXjOgyf1ZWPRwpo%2BjgCEOg0h2sraSi7IQoHSyUEmQniAaYxt08QHJWG2KGKN0fMWjQhlIQA7MXeNFlMWCeripp2sOg4Ua0FHeTqG45XS6wj8sZLpeqCH3IgD7NZ67cQX4yCXH%2FNDTK7r%2FyJJhIi684dl07O0zqiVgTE7yI0QvEUBJB5Cg5M8Rh65LAvXD%2BAsAkftb1gVCXV6TbBPUNq%2BEne5wIYLmQyOd5us7%2BOc0Z3Di%2BGFjgNt5Im1xQ3Mqi6gXPsapp2S0k1yjbJa2eyysQcIG0EImeXq0rJeE31F5CWoJ5Wiks91oablPFN5RqAHRxj5v7J6wR1TpKZHPB93J2kRnkUnVbWC8TO6JZAqTUjquQSY14kOcMHPhbDq5h40LntArgMO73y9kGOpYB4exwu5LQcvZ%2BrgK55RAdzLIM%2Bb0et1efSn8USTZvFcWete9X20D788TrvCRnivQkD6HSa7Gn2wCxCRd7s8jRgNYNqZUs8OB3q4ZyCoT6cgk8jhKTxTAVaEXx%2Fwb7OQlVYWDU7Gs4%2FBFwFyL9hvSyEzQ3dl33OBUn2216mzSFzzpdGXufguF9W4tMbxT1RGNv%2FjXT6yV8&X-Amz-Signature=6b6d224c1c925d8ce04b4273780cebbb3107d3900780bcc7f07e7a2b0e01fdac&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=260da9ff6c025653&x-notion-source=api)
