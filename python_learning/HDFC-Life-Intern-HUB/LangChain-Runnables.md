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
fetched_at: '2026-12-10T12:00:28.122Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YZRJLUEN%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T120020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEMaCXVzLXdlc3QtMiJHMEUCIQDALccnniT8w01cwVCj5pYdPnB%2FUywlhnIhJBeaA3MDjwIgTR0Txu%2Bhcp5S%2FKEaeBT54zVk4sWTbL3%2BQeuyK6ssVOgq%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDLPkFNF8xOnvvEAbZircA57VTjT%2FbAhwgItXBe2AY1jcie9d8vbs4nFYP%2BLmZ8KsAZ457ak3S6MUbZdloQJu4a93iStvu0ZaGszA%2BfqEsCQsj39KQvq4%2FkxUh4YdlruAwETy661RvUsaQF0uj2L2DhL6e3kmYhZDJXhv6pX5HN1XK%2BvZlZYsLirk%2Ft8kSWcZclSni5x8oOB5E1xVNeS4MqJA9v2eYNuQEa7yAkHkGXk20I18QpOMEH8lD95gdAyrnUji80I3oAuilOp%2FT3tt2luU7yOrr9qc8NCCgre30vCtNEwmJkRrHPm%2F%2BhYS49pgesq7QfDb5h9vPlFGbEHNb8b4E%2BJh18bfTzndQINMu%2BaweTO3Av6dwPDMS7rNQdzNu9HJaEO8LsJcsXgHKo%2FRxYQlI9FgHqagnQJAhkImj55WSDYcVFvkWOS%2BJYMXn%2FHOeFWk%2Fwg7%2BbhAKrer%2F80hSGqrfeZkxeADfE5W1Pvv8NXlnkTPmdL10D5M0U5CpWs0Ps%2F8IBXMrKskq41OalLRedsKgKEd7mjnS6ASD0BSuTJI%2FFxUpBIYhuN46tGtZEHuA71q5rXa9wTCV0YuBoVbVGLuRUVWSWogFhQRFAlHNOG4lzY%2Bztv6Loy%2FrxpQtJDkJS83h1rXAe7q8eGzMOCT6tgGOqUBKY%2F0Yu%2B3O2zLvh7PAwIJ7dfpjyJeAfVcjOAWXrtSLSO0CeafYb7atvbID4AN3WouppOg5BcvolI1x%2FJVjBiIVHoXIbNtaXRsjKTleJ0CV7CSYYebd3mcjXCi3ddCuVo%2BvI7lW0vAS47cvZxDwEaJQVvvhJQ%2F7vlSZGazC7IX%2F4sc3uQLcD4F%2BQfp1Vtq0bGRgMwPh8cOhMPnA1SY9Zak0U2b%2Bxol&X-Amz-Signature=2d594db9af5b2c1de2628c0114e779c8e8a500ac4e19832fa0f82aad985f5d04&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YZRJLUEN%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T120020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEMaCXVzLXdlc3QtMiJHMEUCIQDALccnniT8w01cwVCj5pYdPnB%2FUywlhnIhJBeaA3MDjwIgTR0Txu%2Bhcp5S%2FKEaeBT54zVk4sWTbL3%2BQeuyK6ssVOgq%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDLPkFNF8xOnvvEAbZircA57VTjT%2FbAhwgItXBe2AY1jcie9d8vbs4nFYP%2BLmZ8KsAZ457ak3S6MUbZdloQJu4a93iStvu0ZaGszA%2BfqEsCQsj39KQvq4%2FkxUh4YdlruAwETy661RvUsaQF0uj2L2DhL6e3kmYhZDJXhv6pX5HN1XK%2BvZlZYsLirk%2Ft8kSWcZclSni5x8oOB5E1xVNeS4MqJA9v2eYNuQEa7yAkHkGXk20I18QpOMEH8lD95gdAyrnUji80I3oAuilOp%2FT3tt2luU7yOrr9qc8NCCgre30vCtNEwmJkRrHPm%2F%2BhYS49pgesq7QfDb5h9vPlFGbEHNb8b4E%2BJh18bfTzndQINMu%2BaweTO3Av6dwPDMS7rNQdzNu9HJaEO8LsJcsXgHKo%2FRxYQlI9FgHqagnQJAhkImj55WSDYcVFvkWOS%2BJYMXn%2FHOeFWk%2Fwg7%2BbhAKrer%2F80hSGqrfeZkxeADfE5W1Pvv8NXlnkTPmdL10D5M0U5CpWs0Ps%2F8IBXMrKskq41OalLRedsKgKEd7mjnS6ASD0BSuTJI%2FFxUpBIYhuN46tGtZEHuA71q5rXa9wTCV0YuBoVbVGLuRUVWSWogFhQRFAlHNOG4lzY%2Bztv6Loy%2FrxpQtJDkJS83h1rXAe7q8eGzMOCT6tgGOqUBKY%2F0Yu%2B3O2zLvh7PAwIJ7dfpjyJeAfVcjOAWXrtSLSO0CeafYb7atvbID4AN3WouppOg5BcvolI1x%2FJVjBiIVHoXIbNtaXRsjKTleJ0CV7CSYYebd3mcjXCi3ddCuVo%2BvI7lW0vAS47cvZxDwEaJQVvvhJQ%2F7vlSZGazC7IX%2F4sc3uQLcD4F%2BQfp1Vtq0bGRgMwPh8cOhMPnA1SY9Zak0U2b%2Bxol&X-Amz-Signature=a4859ad865afa4c346501c22d443c4db39dd9a58d4323c872d78a866a7950d5a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YZRJLUEN%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T120020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEMaCXVzLXdlc3QtMiJHMEUCIQDALccnniT8w01cwVCj5pYdPnB%2FUywlhnIhJBeaA3MDjwIgTR0Txu%2Bhcp5S%2FKEaeBT54zVk4sWTbL3%2BQeuyK6ssVOgq%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDLPkFNF8xOnvvEAbZircA57VTjT%2FbAhwgItXBe2AY1jcie9d8vbs4nFYP%2BLmZ8KsAZ457ak3S6MUbZdloQJu4a93iStvu0ZaGszA%2BfqEsCQsj39KQvq4%2FkxUh4YdlruAwETy661RvUsaQF0uj2L2DhL6e3kmYhZDJXhv6pX5HN1XK%2BvZlZYsLirk%2Ft8kSWcZclSni5x8oOB5E1xVNeS4MqJA9v2eYNuQEa7yAkHkGXk20I18QpOMEH8lD95gdAyrnUji80I3oAuilOp%2FT3tt2luU7yOrr9qc8NCCgre30vCtNEwmJkRrHPm%2F%2BhYS49pgesq7QfDb5h9vPlFGbEHNb8b4E%2BJh18bfTzndQINMu%2BaweTO3Av6dwPDMS7rNQdzNu9HJaEO8LsJcsXgHKo%2FRxYQlI9FgHqagnQJAhkImj55WSDYcVFvkWOS%2BJYMXn%2FHOeFWk%2Fwg7%2BbhAKrer%2F80hSGqrfeZkxeADfE5W1Pvv8NXlnkTPmdL10D5M0U5CpWs0Ps%2F8IBXMrKskq41OalLRedsKgKEd7mjnS6ASD0BSuTJI%2FFxUpBIYhuN46tGtZEHuA71q5rXa9wTCV0YuBoVbVGLuRUVWSWogFhQRFAlHNOG4lzY%2Bztv6Loy%2FrxpQtJDkJS83h1rXAe7q8eGzMOCT6tgGOqUBKY%2F0Yu%2B3O2zLvh7PAwIJ7dfpjyJeAfVcjOAWXrtSLSO0CeafYb7atvbID4AN3WouppOg5BcvolI1x%2FJVjBiIVHoXIbNtaXRsjKTleJ0CV7CSYYebd3mcjXCi3ddCuVo%2BvI7lW0vAS47cvZxDwEaJQVvvhJQ%2F7vlSZGazC7IX%2F4sc3uQLcD4F%2BQfp1Vtq0bGRgMwPh8cOhMPnA1SY9Zak0U2b%2Bxol&X-Amz-Signature=1190a96d9c7fcbbb348e200bf8d09062c9e82c7f0b49e784b0b262785b364a7a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YZRJLUEN%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T120020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEMaCXVzLXdlc3QtMiJHMEUCIQDALccnniT8w01cwVCj5pYdPnB%2FUywlhnIhJBeaA3MDjwIgTR0Txu%2Bhcp5S%2FKEaeBT54zVk4sWTbL3%2BQeuyK6ssVOgq%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDLPkFNF8xOnvvEAbZircA57VTjT%2FbAhwgItXBe2AY1jcie9d8vbs4nFYP%2BLmZ8KsAZ457ak3S6MUbZdloQJu4a93iStvu0ZaGszA%2BfqEsCQsj39KQvq4%2FkxUh4YdlruAwETy661RvUsaQF0uj2L2DhL6e3kmYhZDJXhv6pX5HN1XK%2BvZlZYsLirk%2Ft8kSWcZclSni5x8oOB5E1xVNeS4MqJA9v2eYNuQEa7yAkHkGXk20I18QpOMEH8lD95gdAyrnUji80I3oAuilOp%2FT3tt2luU7yOrr9qc8NCCgre30vCtNEwmJkRrHPm%2F%2BhYS49pgesq7QfDb5h9vPlFGbEHNb8b4E%2BJh18bfTzndQINMu%2BaweTO3Av6dwPDMS7rNQdzNu9HJaEO8LsJcsXgHKo%2FRxYQlI9FgHqagnQJAhkImj55WSDYcVFvkWOS%2BJYMXn%2FHOeFWk%2Fwg7%2BbhAKrer%2F80hSGqrfeZkxeADfE5W1Pvv8NXlnkTPmdL10D5M0U5CpWs0Ps%2F8IBXMrKskq41OalLRedsKgKEd7mjnS6ASD0BSuTJI%2FFxUpBIYhuN46tGtZEHuA71q5rXa9wTCV0YuBoVbVGLuRUVWSWogFhQRFAlHNOG4lzY%2Bztv6Loy%2FrxpQtJDkJS83h1rXAe7q8eGzMOCT6tgGOqUBKY%2F0Yu%2B3O2zLvh7PAwIJ7dfpjyJeAfVcjOAWXrtSLSO0CeafYb7atvbID4AN3WouppOg5BcvolI1x%2FJVjBiIVHoXIbNtaXRsjKTleJ0CV7CSYYebd3mcjXCi3ddCuVo%2BvI7lW0vAS47cvZxDwEaJQVvvhJQ%2F7vlSZGazC7IX%2F4sc3uQLcD4F%2BQfp1Vtq0bGRgMwPh8cOhMPnA1SY9Zak0U2b%2Bxol&X-Amz-Signature=60eccb7c95549e7f540a7db8a5db0ec9e50b8ac6776b78d616e8693fb6a12abc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YZRJLUEN%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T120020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEMaCXVzLXdlc3QtMiJHMEUCIQDALccnniT8w01cwVCj5pYdPnB%2FUywlhnIhJBeaA3MDjwIgTR0Txu%2Bhcp5S%2FKEaeBT54zVk4sWTbL3%2BQeuyK6ssVOgq%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDLPkFNF8xOnvvEAbZircA57VTjT%2FbAhwgItXBe2AY1jcie9d8vbs4nFYP%2BLmZ8KsAZ457ak3S6MUbZdloQJu4a93iStvu0ZaGszA%2BfqEsCQsj39KQvq4%2FkxUh4YdlruAwETy661RvUsaQF0uj2L2DhL6e3kmYhZDJXhv6pX5HN1XK%2BvZlZYsLirk%2Ft8kSWcZclSni5x8oOB5E1xVNeS4MqJA9v2eYNuQEa7yAkHkGXk20I18QpOMEH8lD95gdAyrnUji80I3oAuilOp%2FT3tt2luU7yOrr9qc8NCCgre30vCtNEwmJkRrHPm%2F%2BhYS49pgesq7QfDb5h9vPlFGbEHNb8b4E%2BJh18bfTzndQINMu%2BaweTO3Av6dwPDMS7rNQdzNu9HJaEO8LsJcsXgHKo%2FRxYQlI9FgHqagnQJAhkImj55WSDYcVFvkWOS%2BJYMXn%2FHOeFWk%2Fwg7%2BbhAKrer%2F80hSGqrfeZkxeADfE5W1Pvv8NXlnkTPmdL10D5M0U5CpWs0Ps%2F8IBXMrKskq41OalLRedsKgKEd7mjnS6ASD0BSuTJI%2FFxUpBIYhuN46tGtZEHuA71q5rXa9wTCV0YuBoVbVGLuRUVWSWogFhQRFAlHNOG4lzY%2Bztv6Loy%2FrxpQtJDkJS83h1rXAe7q8eGzMOCT6tgGOqUBKY%2F0Yu%2B3O2zLvh7PAwIJ7dfpjyJeAfVcjOAWXrtSLSO0CeafYb7atvbID4AN3WouppOg5BcvolI1x%2FJVjBiIVHoXIbNtaXRsjKTleJ0CV7CSYYebd3mcjXCi3ddCuVo%2BvI7lW0vAS47cvZxDwEaJQVvvhJQ%2F7vlSZGazC7IX%2F4sc3uQLcD4F%2BQfp1Vtq0bGRgMwPh8cOhMPnA1SY9Zak0U2b%2Bxol&X-Amz-Signature=e0f0d30e7a690beaa6de102e4e806c9beabebf2d716c277c635caf5c1679e24f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YZRJLUEN%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T120020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEMaCXVzLXdlc3QtMiJHMEUCIQDALccnniT8w01cwVCj5pYdPnB%2FUywlhnIhJBeaA3MDjwIgTR0Txu%2Bhcp5S%2FKEaeBT54zVk4sWTbL3%2BQeuyK6ssVOgq%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDLPkFNF8xOnvvEAbZircA57VTjT%2FbAhwgItXBe2AY1jcie9d8vbs4nFYP%2BLmZ8KsAZ457ak3S6MUbZdloQJu4a93iStvu0ZaGszA%2BfqEsCQsj39KQvq4%2FkxUh4YdlruAwETy661RvUsaQF0uj2L2DhL6e3kmYhZDJXhv6pX5HN1XK%2BvZlZYsLirk%2Ft8kSWcZclSni5x8oOB5E1xVNeS4MqJA9v2eYNuQEa7yAkHkGXk20I18QpOMEH8lD95gdAyrnUji80I3oAuilOp%2FT3tt2luU7yOrr9qc8NCCgre30vCtNEwmJkRrHPm%2F%2BhYS49pgesq7QfDb5h9vPlFGbEHNb8b4E%2BJh18bfTzndQINMu%2BaweTO3Av6dwPDMS7rNQdzNu9HJaEO8LsJcsXgHKo%2FRxYQlI9FgHqagnQJAhkImj55WSDYcVFvkWOS%2BJYMXn%2FHOeFWk%2Fwg7%2BbhAKrer%2F80hSGqrfeZkxeADfE5W1Pvv8NXlnkTPmdL10D5M0U5CpWs0Ps%2F8IBXMrKskq41OalLRedsKgKEd7mjnS6ASD0BSuTJI%2FFxUpBIYhuN46tGtZEHuA71q5rXa9wTCV0YuBoVbVGLuRUVWSWogFhQRFAlHNOG4lzY%2Bztv6Loy%2FrxpQtJDkJS83h1rXAe7q8eGzMOCT6tgGOqUBKY%2F0Yu%2B3O2zLvh7PAwIJ7dfpjyJeAfVcjOAWXrtSLSO0CeafYb7atvbID4AN3WouppOg5BcvolI1x%2FJVjBiIVHoXIbNtaXRsjKTleJ0CV7CSYYebd3mcjXCi3ddCuVo%2BvI7lW0vAS47cvZxDwEaJQVvvhJQ%2F7vlSZGazC7IX%2F4sc3uQLcD4F%2BQfp1Vtq0bGRgMwPh8cOhMPnA1SY9Zak0U2b%2Bxol&X-Amz-Signature=c2daaf528e1448d36395cafb8b353ee30a5542c6344a1442619411c619cec714&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YZRJLUEN%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T120020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEMaCXVzLXdlc3QtMiJHMEUCIQDALccnniT8w01cwVCj5pYdPnB%2FUywlhnIhJBeaA3MDjwIgTR0Txu%2Bhcp5S%2FKEaeBT54zVk4sWTbL3%2BQeuyK6ssVOgq%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDLPkFNF8xOnvvEAbZircA57VTjT%2FbAhwgItXBe2AY1jcie9d8vbs4nFYP%2BLmZ8KsAZ457ak3S6MUbZdloQJu4a93iStvu0ZaGszA%2BfqEsCQsj39KQvq4%2FkxUh4YdlruAwETy661RvUsaQF0uj2L2DhL6e3kmYhZDJXhv6pX5HN1XK%2BvZlZYsLirk%2Ft8kSWcZclSni5x8oOB5E1xVNeS4MqJA9v2eYNuQEa7yAkHkGXk20I18QpOMEH8lD95gdAyrnUji80I3oAuilOp%2FT3tt2luU7yOrr9qc8NCCgre30vCtNEwmJkRrHPm%2F%2BhYS49pgesq7QfDb5h9vPlFGbEHNb8b4E%2BJh18bfTzndQINMu%2BaweTO3Av6dwPDMS7rNQdzNu9HJaEO8LsJcsXgHKo%2FRxYQlI9FgHqagnQJAhkImj55WSDYcVFvkWOS%2BJYMXn%2FHOeFWk%2Fwg7%2BbhAKrer%2F80hSGqrfeZkxeADfE5W1Pvv8NXlnkTPmdL10D5M0U5CpWs0Ps%2F8IBXMrKskq41OalLRedsKgKEd7mjnS6ASD0BSuTJI%2FFxUpBIYhuN46tGtZEHuA71q5rXa9wTCV0YuBoVbVGLuRUVWSWogFhQRFAlHNOG4lzY%2Bztv6Loy%2FrxpQtJDkJS83h1rXAe7q8eGzMOCT6tgGOqUBKY%2F0Yu%2B3O2zLvh7PAwIJ7dfpjyJeAfVcjOAWXrtSLSO0CeafYb7atvbID4AN3WouppOg5BcvolI1x%2FJVjBiIVHoXIbNtaXRsjKTleJ0CV7CSYYebd3mcjXCi3ddCuVo%2BvI7lW0vAS47cvZxDwEaJQVvvhJQ%2F7vlSZGazC7IX%2F4sc3uQLcD4F%2BQfp1Vtq0bGRgMwPh8cOhMPnA1SY9Zak0U2b%2Bxol&X-Amz-Signature=86df8d5816070449af74b15bc4376af07b43f2d56003c1d6a6f7985e21c9a3ff&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YZRJLUEN%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T120020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEMaCXVzLXdlc3QtMiJHMEUCIQDALccnniT8w01cwVCj5pYdPnB%2FUywlhnIhJBeaA3MDjwIgTR0Txu%2Bhcp5S%2FKEaeBT54zVk4sWTbL3%2BQeuyK6ssVOgq%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDLPkFNF8xOnvvEAbZircA57VTjT%2FbAhwgItXBe2AY1jcie9d8vbs4nFYP%2BLmZ8KsAZ457ak3S6MUbZdloQJu4a93iStvu0ZaGszA%2BfqEsCQsj39KQvq4%2FkxUh4YdlruAwETy661RvUsaQF0uj2L2DhL6e3kmYhZDJXhv6pX5HN1XK%2BvZlZYsLirk%2Ft8kSWcZclSni5x8oOB5E1xVNeS4MqJA9v2eYNuQEa7yAkHkGXk20I18QpOMEH8lD95gdAyrnUji80I3oAuilOp%2FT3tt2luU7yOrr9qc8NCCgre30vCtNEwmJkRrHPm%2F%2BhYS49pgesq7QfDb5h9vPlFGbEHNb8b4E%2BJh18bfTzndQINMu%2BaweTO3Av6dwPDMS7rNQdzNu9HJaEO8LsJcsXgHKo%2FRxYQlI9FgHqagnQJAhkImj55WSDYcVFvkWOS%2BJYMXn%2FHOeFWk%2Fwg7%2BbhAKrer%2F80hSGqrfeZkxeADfE5W1Pvv8NXlnkTPmdL10D5M0U5CpWs0Ps%2F8IBXMrKskq41OalLRedsKgKEd7mjnS6ASD0BSuTJI%2FFxUpBIYhuN46tGtZEHuA71q5rXa9wTCV0YuBoVbVGLuRUVWSWogFhQRFAlHNOG4lzY%2Bztv6Loy%2FrxpQtJDkJS83h1rXAe7q8eGzMOCT6tgGOqUBKY%2F0Yu%2B3O2zLvh7PAwIJ7dfpjyJeAfVcjOAWXrtSLSO0CeafYb7atvbID4AN3WouppOg5BcvolI1x%2FJVjBiIVHoXIbNtaXRsjKTleJ0CV7CSYYebd3mcjXCi3ddCuVo%2BvI7lW0vAS47cvZxDwEaJQVvvhJQ%2F7vlSZGazC7IX%2F4sc3uQLcD4F%2BQfp1Vtq0bGRgMwPh8cOhMPnA1SY9Zak0U2b%2Bxol&X-Amz-Signature=cea33acc4cae7d76b5928bf2bb8decf0afca2eb0695e1601a563978277393a74&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YZRJLUEN%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T120021Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEMaCXVzLXdlc3QtMiJHMEUCIQDALccnniT8w01cwVCj5pYdPnB%2FUywlhnIhJBeaA3MDjwIgTR0Txu%2Bhcp5S%2FKEaeBT54zVk4sWTbL3%2BQeuyK6ssVOgq%2FwMIDBAAGgw2Mzc0MjMxODM4MDUiDLPkFNF8xOnvvEAbZircA57VTjT%2FbAhwgItXBe2AY1jcie9d8vbs4nFYP%2BLmZ8KsAZ457ak3S6MUbZdloQJu4a93iStvu0ZaGszA%2BfqEsCQsj39KQvq4%2FkxUh4YdlruAwETy661RvUsaQF0uj2L2DhL6e3kmYhZDJXhv6pX5HN1XK%2BvZlZYsLirk%2Ft8kSWcZclSni5x8oOB5E1xVNeS4MqJA9v2eYNuQEa7yAkHkGXk20I18QpOMEH8lD95gdAyrnUji80I3oAuilOp%2FT3tt2luU7yOrr9qc8NCCgre30vCtNEwmJkRrHPm%2F%2BhYS49pgesq7QfDb5h9vPlFGbEHNb8b4E%2BJh18bfTzndQINMu%2BaweTO3Av6dwPDMS7rNQdzNu9HJaEO8LsJcsXgHKo%2FRxYQlI9FgHqagnQJAhkImj55WSDYcVFvkWOS%2BJYMXn%2FHOeFWk%2Fwg7%2BbhAKrer%2F80hSGqrfeZkxeADfE5W1Pvv8NXlnkTPmdL10D5M0U5CpWs0Ps%2F8IBXMrKskq41OalLRedsKgKEd7mjnS6ASD0BSuTJI%2FFxUpBIYhuN46tGtZEHuA71q5rXa9wTCV0YuBoVbVGLuRUVWSWogFhQRFAlHNOG4lzY%2Bztv6Loy%2FrxpQtJDkJS83h1rXAe7q8eGzMOCT6tgGOqUBKY%2F0Yu%2B3O2zLvh7PAwIJ7dfpjyJeAfVcjOAWXrtSLSO0CeafYb7atvbID4AN3WouppOg5BcvolI1x%2FJVjBiIVHoXIbNtaXRsjKTleJ0CV7CSYYebd3mcjXCi3ddCuVo%2BvI7lW0vAS47cvZxDwEaJQVvvhJQ%2F7vlSZGazC7IX%2F4sc3uQLcD4F%2BQfp1Vtq0bGRgMwPh8cOhMPnA1SY9Zak0U2b%2Bxol&X-Amz-Signature=b4cf962905005685ca36bce26c5100e0de07e9a2094c89d45b1295c14d81bb67&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
