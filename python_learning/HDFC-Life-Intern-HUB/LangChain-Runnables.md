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
fetched_at: '2026-12-08T08:59:30.078Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQJA64TZ%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T085925Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLXdlc3QtMiJHMEUCIDAf0fnpupKKSbLhX21NO0hGGvMp7QFG6QYducG%2BdGmAAiEAo0027KqGz61YbmHQCPvEpfKbY0XrLGoqXRgeDFbPMOAqiAQI2f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDL3M%2Fz1H6gimCPbzHyrcA%2B%2B8naRO05sQ8N%2F4ijSAszFeNyvGa%2BAx1iT97IlOXyc2HQnwR1b%2FJ40UAwzcqDjiXHwAUsRBhbq5sxQLeLrp0grTZzR2ktTv9lSLHQhD6kBeRsnSRT652UqYZn6bJIUNN6BwlCfUMfYaQPQ4dKTjRhJYvnk0lPlfHYXrGOM3jSZcslS%2BRIX1GmEUGYhyOXE3Ez6oPO75SD5BGM3x7rpqNv%2Bv%2BteAeZG46Hzmr6hYmA8s15X5aBQMxHFFT1a3tI%2BOkLrziqs8n5%2BZySirE%2FbXtjQxAadmnH9F82ToDnhphRI%2FMZ8Knw9H%2Fr393zbQEeYyQekXtzUrG6Rxxw3lNoiMnO9V38ljKbGBQXAUVFTSDpev7mWRWcIh%2BobD9bBfR1L1MkpdaEjZLIg%2F0u%2BiAwlm8TSPADUDevwxwUZZ6K2vTzijas9LXaAjLlvgZglKgbMyTu6Ll1FxMmUp%2FPMIQRHT4%2FnJgbpMbPW2CqC67gsw%2Bts%2B%2FdshuIbJrA0VRb1cQkCZqIf56xFqIiWx%2Bpl4G%2Fku4EQinAI3%2BIfixdy9effFBxMyaGRJvf%2BN%2BvAL%2BlhmNHN2ALNMAsylmSlycap7VpD%2BXz3xT5K6IR9a2U6jZ%2BIkJnYcQw2qz1UgTd2QcGeGMKjs3tgGOqUBewrcwJRl6rpc%2FWm8713iVjrj0hv8ckMJsyaJtTmWuqsYEOQsfeHUHKcy5tYbjSHsEjmKU84I22i10wDVZ1P93tb2ejuITscqsyxs%2Bs%2F81PAqjdewbz9YMhga4G9OS5EoemY03Xe%2BtbFbnRSrutx%2B0HAqixszyzFzJJftYG9h01TzqcSm32u7FsFj2HTz5mS39ucfBT6NsXzxk7Tl89RUtbQFyhBz&X-Amz-Signature=d80560d96fd490fb6f9910aa5823992efe18fc16115ee8def4f99172184c1959&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQJA64TZ%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T085925Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLXdlc3QtMiJHMEUCIDAf0fnpupKKSbLhX21NO0hGGvMp7QFG6QYducG%2BdGmAAiEAo0027KqGz61YbmHQCPvEpfKbY0XrLGoqXRgeDFbPMOAqiAQI2f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDL3M%2Fz1H6gimCPbzHyrcA%2B%2B8naRO05sQ8N%2F4ijSAszFeNyvGa%2BAx1iT97IlOXyc2HQnwR1b%2FJ40UAwzcqDjiXHwAUsRBhbq5sxQLeLrp0grTZzR2ktTv9lSLHQhD6kBeRsnSRT652UqYZn6bJIUNN6BwlCfUMfYaQPQ4dKTjRhJYvnk0lPlfHYXrGOM3jSZcslS%2BRIX1GmEUGYhyOXE3Ez6oPO75SD5BGM3x7rpqNv%2Bv%2BteAeZG46Hzmr6hYmA8s15X5aBQMxHFFT1a3tI%2BOkLrziqs8n5%2BZySirE%2FbXtjQxAadmnH9F82ToDnhphRI%2FMZ8Knw9H%2Fr393zbQEeYyQekXtzUrG6Rxxw3lNoiMnO9V38ljKbGBQXAUVFTSDpev7mWRWcIh%2BobD9bBfR1L1MkpdaEjZLIg%2F0u%2BiAwlm8TSPADUDevwxwUZZ6K2vTzijas9LXaAjLlvgZglKgbMyTu6Ll1FxMmUp%2FPMIQRHT4%2FnJgbpMbPW2CqC67gsw%2Bts%2B%2FdshuIbJrA0VRb1cQkCZqIf56xFqIiWx%2Bpl4G%2Fku4EQinAI3%2BIfixdy9effFBxMyaGRJvf%2BN%2BvAL%2BlhmNHN2ALNMAsylmSlycap7VpD%2BXz3xT5K6IR9a2U6jZ%2BIkJnYcQw2qz1UgTd2QcGeGMKjs3tgGOqUBewrcwJRl6rpc%2FWm8713iVjrj0hv8ckMJsyaJtTmWuqsYEOQsfeHUHKcy5tYbjSHsEjmKU84I22i10wDVZ1P93tb2ejuITscqsyxs%2Bs%2F81PAqjdewbz9YMhga4G9OS5EoemY03Xe%2BtbFbnRSrutx%2B0HAqixszyzFzJJftYG9h01TzqcSm32u7FsFj2HTz5mS39ucfBT6NsXzxk7Tl89RUtbQFyhBz&X-Amz-Signature=22bba4c77713dbfdee2c1c09e87edb4f41d382f24d6c155769bcd719dcb645c2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQJA64TZ%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T085925Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLXdlc3QtMiJHMEUCIDAf0fnpupKKSbLhX21NO0hGGvMp7QFG6QYducG%2BdGmAAiEAo0027KqGz61YbmHQCPvEpfKbY0XrLGoqXRgeDFbPMOAqiAQI2f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDL3M%2Fz1H6gimCPbzHyrcA%2B%2B8naRO05sQ8N%2F4ijSAszFeNyvGa%2BAx1iT97IlOXyc2HQnwR1b%2FJ40UAwzcqDjiXHwAUsRBhbq5sxQLeLrp0grTZzR2ktTv9lSLHQhD6kBeRsnSRT652UqYZn6bJIUNN6BwlCfUMfYaQPQ4dKTjRhJYvnk0lPlfHYXrGOM3jSZcslS%2BRIX1GmEUGYhyOXE3Ez6oPO75SD5BGM3x7rpqNv%2Bv%2BteAeZG46Hzmr6hYmA8s15X5aBQMxHFFT1a3tI%2BOkLrziqs8n5%2BZySirE%2FbXtjQxAadmnH9F82ToDnhphRI%2FMZ8Knw9H%2Fr393zbQEeYyQekXtzUrG6Rxxw3lNoiMnO9V38ljKbGBQXAUVFTSDpev7mWRWcIh%2BobD9bBfR1L1MkpdaEjZLIg%2F0u%2BiAwlm8TSPADUDevwxwUZZ6K2vTzijas9LXaAjLlvgZglKgbMyTu6Ll1FxMmUp%2FPMIQRHT4%2FnJgbpMbPW2CqC67gsw%2Bts%2B%2FdshuIbJrA0VRb1cQkCZqIf56xFqIiWx%2Bpl4G%2Fku4EQinAI3%2BIfixdy9effFBxMyaGRJvf%2BN%2BvAL%2BlhmNHN2ALNMAsylmSlycap7VpD%2BXz3xT5K6IR9a2U6jZ%2BIkJnYcQw2qz1UgTd2QcGeGMKjs3tgGOqUBewrcwJRl6rpc%2FWm8713iVjrj0hv8ckMJsyaJtTmWuqsYEOQsfeHUHKcy5tYbjSHsEjmKU84I22i10wDVZ1P93tb2ejuITscqsyxs%2Bs%2F81PAqjdewbz9YMhga4G9OS5EoemY03Xe%2BtbFbnRSrutx%2B0HAqixszyzFzJJftYG9h01TzqcSm32u7FsFj2HTz5mS39ucfBT6NsXzxk7Tl89RUtbQFyhBz&X-Amz-Signature=7fa4f13145821662a59711a7992e83dced13c0494ce48713783a6205299378e7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQJA64TZ%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T085925Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLXdlc3QtMiJHMEUCIDAf0fnpupKKSbLhX21NO0hGGvMp7QFG6QYducG%2BdGmAAiEAo0027KqGz61YbmHQCPvEpfKbY0XrLGoqXRgeDFbPMOAqiAQI2f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDL3M%2Fz1H6gimCPbzHyrcA%2B%2B8naRO05sQ8N%2F4ijSAszFeNyvGa%2BAx1iT97IlOXyc2HQnwR1b%2FJ40UAwzcqDjiXHwAUsRBhbq5sxQLeLrp0grTZzR2ktTv9lSLHQhD6kBeRsnSRT652UqYZn6bJIUNN6BwlCfUMfYaQPQ4dKTjRhJYvnk0lPlfHYXrGOM3jSZcslS%2BRIX1GmEUGYhyOXE3Ez6oPO75SD5BGM3x7rpqNv%2Bv%2BteAeZG46Hzmr6hYmA8s15X5aBQMxHFFT1a3tI%2BOkLrziqs8n5%2BZySirE%2FbXtjQxAadmnH9F82ToDnhphRI%2FMZ8Knw9H%2Fr393zbQEeYyQekXtzUrG6Rxxw3lNoiMnO9V38ljKbGBQXAUVFTSDpev7mWRWcIh%2BobD9bBfR1L1MkpdaEjZLIg%2F0u%2BiAwlm8TSPADUDevwxwUZZ6K2vTzijas9LXaAjLlvgZglKgbMyTu6Ll1FxMmUp%2FPMIQRHT4%2FnJgbpMbPW2CqC67gsw%2Bts%2B%2FdshuIbJrA0VRb1cQkCZqIf56xFqIiWx%2Bpl4G%2Fku4EQinAI3%2BIfixdy9effFBxMyaGRJvf%2BN%2BvAL%2BlhmNHN2ALNMAsylmSlycap7VpD%2BXz3xT5K6IR9a2U6jZ%2BIkJnYcQw2qz1UgTd2QcGeGMKjs3tgGOqUBewrcwJRl6rpc%2FWm8713iVjrj0hv8ckMJsyaJtTmWuqsYEOQsfeHUHKcy5tYbjSHsEjmKU84I22i10wDVZ1P93tb2ejuITscqsyxs%2Bs%2F81PAqjdewbz9YMhga4G9OS5EoemY03Xe%2BtbFbnRSrutx%2B0HAqixszyzFzJJftYG9h01TzqcSm32u7FsFj2HTz5mS39ucfBT6NsXzxk7Tl89RUtbQFyhBz&X-Amz-Signature=1fbbed20c8fc740c0ff05bab62d7387d2d030caaeccf7a61bd7d4631130271b3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQJA64TZ%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T085925Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLXdlc3QtMiJHMEUCIDAf0fnpupKKSbLhX21NO0hGGvMp7QFG6QYducG%2BdGmAAiEAo0027KqGz61YbmHQCPvEpfKbY0XrLGoqXRgeDFbPMOAqiAQI2f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDL3M%2Fz1H6gimCPbzHyrcA%2B%2B8naRO05sQ8N%2F4ijSAszFeNyvGa%2BAx1iT97IlOXyc2HQnwR1b%2FJ40UAwzcqDjiXHwAUsRBhbq5sxQLeLrp0grTZzR2ktTv9lSLHQhD6kBeRsnSRT652UqYZn6bJIUNN6BwlCfUMfYaQPQ4dKTjRhJYvnk0lPlfHYXrGOM3jSZcslS%2BRIX1GmEUGYhyOXE3Ez6oPO75SD5BGM3x7rpqNv%2Bv%2BteAeZG46Hzmr6hYmA8s15X5aBQMxHFFT1a3tI%2BOkLrziqs8n5%2BZySirE%2FbXtjQxAadmnH9F82ToDnhphRI%2FMZ8Knw9H%2Fr393zbQEeYyQekXtzUrG6Rxxw3lNoiMnO9V38ljKbGBQXAUVFTSDpev7mWRWcIh%2BobD9bBfR1L1MkpdaEjZLIg%2F0u%2BiAwlm8TSPADUDevwxwUZZ6K2vTzijas9LXaAjLlvgZglKgbMyTu6Ll1FxMmUp%2FPMIQRHT4%2FnJgbpMbPW2CqC67gsw%2Bts%2B%2FdshuIbJrA0VRb1cQkCZqIf56xFqIiWx%2Bpl4G%2Fku4EQinAI3%2BIfixdy9effFBxMyaGRJvf%2BN%2BvAL%2BlhmNHN2ALNMAsylmSlycap7VpD%2BXz3xT5K6IR9a2U6jZ%2BIkJnYcQw2qz1UgTd2QcGeGMKjs3tgGOqUBewrcwJRl6rpc%2FWm8713iVjrj0hv8ckMJsyaJtTmWuqsYEOQsfeHUHKcy5tYbjSHsEjmKU84I22i10wDVZ1P93tb2ejuITscqsyxs%2Bs%2F81PAqjdewbz9YMhga4G9OS5EoemY03Xe%2BtbFbnRSrutx%2B0HAqixszyzFzJJftYG9h01TzqcSm32u7FsFj2HTz5mS39ucfBT6NsXzxk7Tl89RUtbQFyhBz&X-Amz-Signature=7bf1326a6ea57bfd793f6577823eb5938802a6a1535b062c80e5a27e2a4b734f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQJA64TZ%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T085925Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLXdlc3QtMiJHMEUCIDAf0fnpupKKSbLhX21NO0hGGvMp7QFG6QYducG%2BdGmAAiEAo0027KqGz61YbmHQCPvEpfKbY0XrLGoqXRgeDFbPMOAqiAQI2f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDL3M%2Fz1H6gimCPbzHyrcA%2B%2B8naRO05sQ8N%2F4ijSAszFeNyvGa%2BAx1iT97IlOXyc2HQnwR1b%2FJ40UAwzcqDjiXHwAUsRBhbq5sxQLeLrp0grTZzR2ktTv9lSLHQhD6kBeRsnSRT652UqYZn6bJIUNN6BwlCfUMfYaQPQ4dKTjRhJYvnk0lPlfHYXrGOM3jSZcslS%2BRIX1GmEUGYhyOXE3Ez6oPO75SD5BGM3x7rpqNv%2Bv%2BteAeZG46Hzmr6hYmA8s15X5aBQMxHFFT1a3tI%2BOkLrziqs8n5%2BZySirE%2FbXtjQxAadmnH9F82ToDnhphRI%2FMZ8Knw9H%2Fr393zbQEeYyQekXtzUrG6Rxxw3lNoiMnO9V38ljKbGBQXAUVFTSDpev7mWRWcIh%2BobD9bBfR1L1MkpdaEjZLIg%2F0u%2BiAwlm8TSPADUDevwxwUZZ6K2vTzijas9LXaAjLlvgZglKgbMyTu6Ll1FxMmUp%2FPMIQRHT4%2FnJgbpMbPW2CqC67gsw%2Bts%2B%2FdshuIbJrA0VRb1cQkCZqIf56xFqIiWx%2Bpl4G%2Fku4EQinAI3%2BIfixdy9effFBxMyaGRJvf%2BN%2BvAL%2BlhmNHN2ALNMAsylmSlycap7VpD%2BXz3xT5K6IR9a2U6jZ%2BIkJnYcQw2qz1UgTd2QcGeGMKjs3tgGOqUBewrcwJRl6rpc%2FWm8713iVjrj0hv8ckMJsyaJtTmWuqsYEOQsfeHUHKcy5tYbjSHsEjmKU84I22i10wDVZ1P93tb2ejuITscqsyxs%2Bs%2F81PAqjdewbz9YMhga4G9OS5EoemY03Xe%2BtbFbnRSrutx%2B0HAqixszyzFzJJftYG9h01TzqcSm32u7FsFj2HTz5mS39ucfBT6NsXzxk7Tl89RUtbQFyhBz&X-Amz-Signature=63f3985bbba8392f411bf7deab86433724a723fdf794b2e6f8b120c79fc2a02a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQJA64TZ%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T085925Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLXdlc3QtMiJHMEUCIDAf0fnpupKKSbLhX21NO0hGGvMp7QFG6QYducG%2BdGmAAiEAo0027KqGz61YbmHQCPvEpfKbY0XrLGoqXRgeDFbPMOAqiAQI2f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDL3M%2Fz1H6gimCPbzHyrcA%2B%2B8naRO05sQ8N%2F4ijSAszFeNyvGa%2BAx1iT97IlOXyc2HQnwR1b%2FJ40UAwzcqDjiXHwAUsRBhbq5sxQLeLrp0grTZzR2ktTv9lSLHQhD6kBeRsnSRT652UqYZn6bJIUNN6BwlCfUMfYaQPQ4dKTjRhJYvnk0lPlfHYXrGOM3jSZcslS%2BRIX1GmEUGYhyOXE3Ez6oPO75SD5BGM3x7rpqNv%2Bv%2BteAeZG46Hzmr6hYmA8s15X5aBQMxHFFT1a3tI%2BOkLrziqs8n5%2BZySirE%2FbXtjQxAadmnH9F82ToDnhphRI%2FMZ8Knw9H%2Fr393zbQEeYyQekXtzUrG6Rxxw3lNoiMnO9V38ljKbGBQXAUVFTSDpev7mWRWcIh%2BobD9bBfR1L1MkpdaEjZLIg%2F0u%2BiAwlm8TSPADUDevwxwUZZ6K2vTzijas9LXaAjLlvgZglKgbMyTu6Ll1FxMmUp%2FPMIQRHT4%2FnJgbpMbPW2CqC67gsw%2Bts%2B%2FdshuIbJrA0VRb1cQkCZqIf56xFqIiWx%2Bpl4G%2Fku4EQinAI3%2BIfixdy9effFBxMyaGRJvf%2BN%2BvAL%2BlhmNHN2ALNMAsylmSlycap7VpD%2BXz3xT5K6IR9a2U6jZ%2BIkJnYcQw2qz1UgTd2QcGeGMKjs3tgGOqUBewrcwJRl6rpc%2FWm8713iVjrj0hv8ckMJsyaJtTmWuqsYEOQsfeHUHKcy5tYbjSHsEjmKU84I22i10wDVZ1P93tb2ejuITscqsyxs%2Bs%2F81PAqjdewbz9YMhga4G9OS5EoemY03Xe%2BtbFbnRSrutx%2B0HAqixszyzFzJJftYG9h01TzqcSm32u7FsFj2HTz5mS39ucfBT6NsXzxk7Tl89RUtbQFyhBz&X-Amz-Signature=d23f54c7f2bb92020d73045a0a0310f41237b56dabafee31df5d9d50dc562c6c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQJA64TZ%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T085925Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLXdlc3QtMiJHMEUCIDAf0fnpupKKSbLhX21NO0hGGvMp7QFG6QYducG%2BdGmAAiEAo0027KqGz61YbmHQCPvEpfKbY0XrLGoqXRgeDFbPMOAqiAQI2f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDL3M%2Fz1H6gimCPbzHyrcA%2B%2B8naRO05sQ8N%2F4ijSAszFeNyvGa%2BAx1iT97IlOXyc2HQnwR1b%2FJ40UAwzcqDjiXHwAUsRBhbq5sxQLeLrp0grTZzR2ktTv9lSLHQhD6kBeRsnSRT652UqYZn6bJIUNN6BwlCfUMfYaQPQ4dKTjRhJYvnk0lPlfHYXrGOM3jSZcslS%2BRIX1GmEUGYhyOXE3Ez6oPO75SD5BGM3x7rpqNv%2Bv%2BteAeZG46Hzmr6hYmA8s15X5aBQMxHFFT1a3tI%2BOkLrziqs8n5%2BZySirE%2FbXtjQxAadmnH9F82ToDnhphRI%2FMZ8Knw9H%2Fr393zbQEeYyQekXtzUrG6Rxxw3lNoiMnO9V38ljKbGBQXAUVFTSDpev7mWRWcIh%2BobD9bBfR1L1MkpdaEjZLIg%2F0u%2BiAwlm8TSPADUDevwxwUZZ6K2vTzijas9LXaAjLlvgZglKgbMyTu6Ll1FxMmUp%2FPMIQRHT4%2FnJgbpMbPW2CqC67gsw%2Bts%2B%2FdshuIbJrA0VRb1cQkCZqIf56xFqIiWx%2Bpl4G%2Fku4EQinAI3%2BIfixdy9effFBxMyaGRJvf%2BN%2BvAL%2BlhmNHN2ALNMAsylmSlycap7VpD%2BXz3xT5K6IR9a2U6jZ%2BIkJnYcQw2qz1UgTd2QcGeGMKjs3tgGOqUBewrcwJRl6rpc%2FWm8713iVjrj0hv8ckMJsyaJtTmWuqsYEOQsfeHUHKcy5tYbjSHsEjmKU84I22i10wDVZ1P93tb2ejuITscqsyxs%2Bs%2F81PAqjdewbz9YMhga4G9OS5EoemY03Xe%2BtbFbnRSrutx%2B0HAqixszyzFzJJftYG9h01TzqcSm32u7FsFj2HTz5mS39ucfBT6NsXzxk7Tl89RUtbQFyhBz&X-Amz-Signature=8814518de93b666ded6b9c4018aa45be159ff470778f132429294543719bff0b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQJA64TZ%2F20261208%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261208T085925Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBAaCXVzLXdlc3QtMiJHMEUCIDAf0fnpupKKSbLhX21NO0hGGvMp7QFG6QYducG%2BdGmAAiEAo0027KqGz61YbmHQCPvEpfKbY0XrLGoqXRgeDFbPMOAqiAQI2f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDL3M%2Fz1H6gimCPbzHyrcA%2B%2B8naRO05sQ8N%2F4ijSAszFeNyvGa%2BAx1iT97IlOXyc2HQnwR1b%2FJ40UAwzcqDjiXHwAUsRBhbq5sxQLeLrp0grTZzR2ktTv9lSLHQhD6kBeRsnSRT652UqYZn6bJIUNN6BwlCfUMfYaQPQ4dKTjRhJYvnk0lPlfHYXrGOM3jSZcslS%2BRIX1GmEUGYhyOXE3Ez6oPO75SD5BGM3x7rpqNv%2Bv%2BteAeZG46Hzmr6hYmA8s15X5aBQMxHFFT1a3tI%2BOkLrziqs8n5%2BZySirE%2FbXtjQxAadmnH9F82ToDnhphRI%2FMZ8Knw9H%2Fr393zbQEeYyQekXtzUrG6Rxxw3lNoiMnO9V38ljKbGBQXAUVFTSDpev7mWRWcIh%2BobD9bBfR1L1MkpdaEjZLIg%2F0u%2BiAwlm8TSPADUDevwxwUZZ6K2vTzijas9LXaAjLlvgZglKgbMyTu6Ll1FxMmUp%2FPMIQRHT4%2FnJgbpMbPW2CqC67gsw%2Bts%2B%2FdshuIbJrA0VRb1cQkCZqIf56xFqIiWx%2Bpl4G%2Fku4EQinAI3%2BIfixdy9effFBxMyaGRJvf%2BN%2BvAL%2BlhmNHN2ALNMAsylmSlycap7VpD%2BXz3xT5K6IR9a2U6jZ%2BIkJnYcQw2qz1UgTd2QcGeGMKjs3tgGOqUBewrcwJRl6rpc%2FWm8713iVjrj0hv8ckMJsyaJtTmWuqsYEOQsfeHUHKcy5tYbjSHsEjmKU84I22i10wDVZ1P93tb2ejuITscqsyxs%2Bs%2F81PAqjdewbz9YMhga4G9OS5EoemY03Xe%2BtbFbnRSrutx%2B0HAqixszyzFzJJftYG9h01TzqcSm32u7FsFj2HTz5mS39ucfBT6NsXzxk7Tl89RUtbQFyhBz&X-Amz-Signature=c6a2b873480fbb759905072c0378790d30692a23ff2084ae94ac2a38f25fbe3b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
