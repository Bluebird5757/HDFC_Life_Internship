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
fetched_at: '2027-01-01T04:37:30.453Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SXPHPACU%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043724Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIEWGe3acdiNaDbvkKdgYISyUNnV63li2iyxYUuEoEP2VAiEA71l%2Fg%2FMQwcIfWsSjCeYY%2FgW2IPm%2F54OWll4IXT7gws0qjgQIFRAAGgw2Mzc0MjMxODM4MDUiDPIKxRRYXS8C1uB9dirrA8XMUI6nKqzw76ZkPbT1GR8otjyGX%2BvwNICRhYdMsmYHwXC7EjMeOCpF0MfMR4xjmvmxPoytmsAPKXDQelAz9IXgy2A01e61Zv7uiUf3JFAVE1VHFq0jJ5vFalyQsJMk7pNrVEzE%2BomxQb9U9h9jKwSElQADZ%2FWQrGEUPJ9g2CXe1X7ykU5%2BEI4GNBMiAQIDAFtE1kDZnH1TbIRgVn2Cty3snJ1sYsD3jFbb0%2F99X8Hjw6ga%2Bv99Ba8%2F17FB5bWyODXnJTbEc6ytrwaq%2BGPt3ASLbRvdzldnCH5cdKmhsCyIGKZIInv2k%2FAa0PMYa0WldBdGbS%2F2GkINBxHEi3f5l%2F5Y3ZZcKi%2BFxh%2F2h5rYOTpfvMbEd1mCAjNgYuvBjqjG4OoDy4d%2FfFDOtE1lTDflpqdWDSgLWJoTbo5IDroPGfB9del2rz6hOFJhn6%2ByjjE8L6xbV6Lry%2B2e1C3kcaUt1souqy6Gua5lt1UjXPGuVUxxAKKIoP2o%2Bd8OnnfNe02Pt%2BohRLJNGW0b1kxAYG8zl6EM8wjejJDD6wFoOz5xc5xNX13yB%2Bed2417sU%2FyDoqul73oUSb3360oRZRXmIRPbMeI9xKuWR1f4soShm6WE19UF%2BHofdm4U%2BgtX%2BLMC695UypgjchU%2Bbcegf7mMJDO3NkGOpYBAKSuTy4Un7Csvz5MAnsXHeUYvlIHg812O7NnsTfUwna61Jz1q%2BII4B0OP61PmloaOXivafDNhRvKCoTxYVvr5hwQ4%2FCo3zXWYXPlySz1Afj8rkcijTXuw8GfDhP7Ns08PYurE74VWuZKDKFR1oPPD5q0Voz%2FjlmvNBR5ICTVOL6JY3SaTRXRn4lFHzSeTcaEk3mcN9qP&X-Amz-Signature=f4ffd62aae9d2de1f225923ac71d947eb2b0b0347e2f914bb8e2b5aefdbeef27&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=50015df6f9e56bd2&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SXPHPACU%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043724Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIEWGe3acdiNaDbvkKdgYISyUNnV63li2iyxYUuEoEP2VAiEA71l%2Fg%2FMQwcIfWsSjCeYY%2FgW2IPm%2F54OWll4IXT7gws0qjgQIFRAAGgw2Mzc0MjMxODM4MDUiDPIKxRRYXS8C1uB9dirrA8XMUI6nKqzw76ZkPbT1GR8otjyGX%2BvwNICRhYdMsmYHwXC7EjMeOCpF0MfMR4xjmvmxPoytmsAPKXDQelAz9IXgy2A01e61Zv7uiUf3JFAVE1VHFq0jJ5vFalyQsJMk7pNrVEzE%2BomxQb9U9h9jKwSElQADZ%2FWQrGEUPJ9g2CXe1X7ykU5%2BEI4GNBMiAQIDAFtE1kDZnH1TbIRgVn2Cty3snJ1sYsD3jFbb0%2F99X8Hjw6ga%2Bv99Ba8%2F17FB5bWyODXnJTbEc6ytrwaq%2BGPt3ASLbRvdzldnCH5cdKmhsCyIGKZIInv2k%2FAa0PMYa0WldBdGbS%2F2GkINBxHEi3f5l%2F5Y3ZZcKi%2BFxh%2F2h5rYOTpfvMbEd1mCAjNgYuvBjqjG4OoDy4d%2FfFDOtE1lTDflpqdWDSgLWJoTbo5IDroPGfB9del2rz6hOFJhn6%2ByjjE8L6xbV6Lry%2B2e1C3kcaUt1souqy6Gua5lt1UjXPGuVUxxAKKIoP2o%2Bd8OnnfNe02Pt%2BohRLJNGW0b1kxAYG8zl6EM8wjejJDD6wFoOz5xc5xNX13yB%2Bed2417sU%2FyDoqul73oUSb3360oRZRXmIRPbMeI9xKuWR1f4soShm6WE19UF%2BHofdm4U%2BgtX%2BLMC695UypgjchU%2Bbcegf7mMJDO3NkGOpYBAKSuTy4Un7Csvz5MAnsXHeUYvlIHg812O7NnsTfUwna61Jz1q%2BII4B0OP61PmloaOXivafDNhRvKCoTxYVvr5hwQ4%2FCo3zXWYXPlySz1Afj8rkcijTXuw8GfDhP7Ns08PYurE74VWuZKDKFR1oPPD5q0Voz%2FjlmvNBR5ICTVOL6JY3SaTRXRn4lFHzSeTcaEk3mcN9qP&X-Amz-Signature=543df7162af96a2f566bc1c82c1f2dee7deaf87d726fbbd8474aee0413b9d4d0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b996508fd919a472&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SXPHPACU%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043724Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIEWGe3acdiNaDbvkKdgYISyUNnV63li2iyxYUuEoEP2VAiEA71l%2Fg%2FMQwcIfWsSjCeYY%2FgW2IPm%2F54OWll4IXT7gws0qjgQIFRAAGgw2Mzc0MjMxODM4MDUiDPIKxRRYXS8C1uB9dirrA8XMUI6nKqzw76ZkPbT1GR8otjyGX%2BvwNICRhYdMsmYHwXC7EjMeOCpF0MfMR4xjmvmxPoytmsAPKXDQelAz9IXgy2A01e61Zv7uiUf3JFAVE1VHFq0jJ5vFalyQsJMk7pNrVEzE%2BomxQb9U9h9jKwSElQADZ%2FWQrGEUPJ9g2CXe1X7ykU5%2BEI4GNBMiAQIDAFtE1kDZnH1TbIRgVn2Cty3snJ1sYsD3jFbb0%2F99X8Hjw6ga%2Bv99Ba8%2F17FB5bWyODXnJTbEc6ytrwaq%2BGPt3ASLbRvdzldnCH5cdKmhsCyIGKZIInv2k%2FAa0PMYa0WldBdGbS%2F2GkINBxHEi3f5l%2F5Y3ZZcKi%2BFxh%2F2h5rYOTpfvMbEd1mCAjNgYuvBjqjG4OoDy4d%2FfFDOtE1lTDflpqdWDSgLWJoTbo5IDroPGfB9del2rz6hOFJhn6%2ByjjE8L6xbV6Lry%2B2e1C3kcaUt1souqy6Gua5lt1UjXPGuVUxxAKKIoP2o%2Bd8OnnfNe02Pt%2BohRLJNGW0b1kxAYG8zl6EM8wjejJDD6wFoOz5xc5xNX13yB%2Bed2417sU%2FyDoqul73oUSb3360oRZRXmIRPbMeI9xKuWR1f4soShm6WE19UF%2BHofdm4U%2BgtX%2BLMC695UypgjchU%2Bbcegf7mMJDO3NkGOpYBAKSuTy4Un7Csvz5MAnsXHeUYvlIHg812O7NnsTfUwna61Jz1q%2BII4B0OP61PmloaOXivafDNhRvKCoTxYVvr5hwQ4%2FCo3zXWYXPlySz1Afj8rkcijTXuw8GfDhP7Ns08PYurE74VWuZKDKFR1oPPD5q0Voz%2FjlmvNBR5ICTVOL6JY3SaTRXRn4lFHzSeTcaEk3mcN9qP&X-Amz-Signature=dfe62e516e4a28e9611c53b2e392942562e57bc732dc44cf5237803e47ad6411&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1ef25be96daac6ae&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SXPHPACU%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043724Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIEWGe3acdiNaDbvkKdgYISyUNnV63li2iyxYUuEoEP2VAiEA71l%2Fg%2FMQwcIfWsSjCeYY%2FgW2IPm%2F54OWll4IXT7gws0qjgQIFRAAGgw2Mzc0MjMxODM4MDUiDPIKxRRYXS8C1uB9dirrA8XMUI6nKqzw76ZkPbT1GR8otjyGX%2BvwNICRhYdMsmYHwXC7EjMeOCpF0MfMR4xjmvmxPoytmsAPKXDQelAz9IXgy2A01e61Zv7uiUf3JFAVE1VHFq0jJ5vFalyQsJMk7pNrVEzE%2BomxQb9U9h9jKwSElQADZ%2FWQrGEUPJ9g2CXe1X7ykU5%2BEI4GNBMiAQIDAFtE1kDZnH1TbIRgVn2Cty3snJ1sYsD3jFbb0%2F99X8Hjw6ga%2Bv99Ba8%2F17FB5bWyODXnJTbEc6ytrwaq%2BGPt3ASLbRvdzldnCH5cdKmhsCyIGKZIInv2k%2FAa0PMYa0WldBdGbS%2F2GkINBxHEi3f5l%2F5Y3ZZcKi%2BFxh%2F2h5rYOTpfvMbEd1mCAjNgYuvBjqjG4OoDy4d%2FfFDOtE1lTDflpqdWDSgLWJoTbo5IDroPGfB9del2rz6hOFJhn6%2ByjjE8L6xbV6Lry%2B2e1C3kcaUt1souqy6Gua5lt1UjXPGuVUxxAKKIoP2o%2Bd8OnnfNe02Pt%2BohRLJNGW0b1kxAYG8zl6EM8wjejJDD6wFoOz5xc5xNX13yB%2Bed2417sU%2FyDoqul73oUSb3360oRZRXmIRPbMeI9xKuWR1f4soShm6WE19UF%2BHofdm4U%2BgtX%2BLMC695UypgjchU%2Bbcegf7mMJDO3NkGOpYBAKSuTy4Un7Csvz5MAnsXHeUYvlIHg812O7NnsTfUwna61Jz1q%2BII4B0OP61PmloaOXivafDNhRvKCoTxYVvr5hwQ4%2FCo3zXWYXPlySz1Afj8rkcijTXuw8GfDhP7Ns08PYurE74VWuZKDKFR1oPPD5q0Voz%2FjlmvNBR5ICTVOL6JY3SaTRXRn4lFHzSeTcaEk3mcN9qP&X-Amz-Signature=ee78459de57b0d1bda40a4f4465e8c996a7213f9d2cf78bf5045d3e53d119592&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=86416ffbe773aed0&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SXPHPACU%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043724Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIEWGe3acdiNaDbvkKdgYISyUNnV63li2iyxYUuEoEP2VAiEA71l%2Fg%2FMQwcIfWsSjCeYY%2FgW2IPm%2F54OWll4IXT7gws0qjgQIFRAAGgw2Mzc0MjMxODM4MDUiDPIKxRRYXS8C1uB9dirrA8XMUI6nKqzw76ZkPbT1GR8otjyGX%2BvwNICRhYdMsmYHwXC7EjMeOCpF0MfMR4xjmvmxPoytmsAPKXDQelAz9IXgy2A01e61Zv7uiUf3JFAVE1VHFq0jJ5vFalyQsJMk7pNrVEzE%2BomxQb9U9h9jKwSElQADZ%2FWQrGEUPJ9g2CXe1X7ykU5%2BEI4GNBMiAQIDAFtE1kDZnH1TbIRgVn2Cty3snJ1sYsD3jFbb0%2F99X8Hjw6ga%2Bv99Ba8%2F17FB5bWyODXnJTbEc6ytrwaq%2BGPt3ASLbRvdzldnCH5cdKmhsCyIGKZIInv2k%2FAa0PMYa0WldBdGbS%2F2GkINBxHEi3f5l%2F5Y3ZZcKi%2BFxh%2F2h5rYOTpfvMbEd1mCAjNgYuvBjqjG4OoDy4d%2FfFDOtE1lTDflpqdWDSgLWJoTbo5IDroPGfB9del2rz6hOFJhn6%2ByjjE8L6xbV6Lry%2B2e1C3kcaUt1souqy6Gua5lt1UjXPGuVUxxAKKIoP2o%2Bd8OnnfNe02Pt%2BohRLJNGW0b1kxAYG8zl6EM8wjejJDD6wFoOz5xc5xNX13yB%2Bed2417sU%2FyDoqul73oUSb3360oRZRXmIRPbMeI9xKuWR1f4soShm6WE19UF%2BHofdm4U%2BgtX%2BLMC695UypgjchU%2Bbcegf7mMJDO3NkGOpYBAKSuTy4Un7Csvz5MAnsXHeUYvlIHg812O7NnsTfUwna61Jz1q%2BII4B0OP61PmloaOXivafDNhRvKCoTxYVvr5hwQ4%2FCo3zXWYXPlySz1Afj8rkcijTXuw8GfDhP7Ns08PYurE74VWuZKDKFR1oPPD5q0Voz%2FjlmvNBR5ICTVOL6JY3SaTRXRn4lFHzSeTcaEk3mcN9qP&X-Amz-Signature=09328e58ddb1fbd57f4d9c1f8d56434500fbca3d20629e6f63c356884b696f57&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ccc4363f45edbd27&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SXPHPACU%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043724Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIEWGe3acdiNaDbvkKdgYISyUNnV63li2iyxYUuEoEP2VAiEA71l%2Fg%2FMQwcIfWsSjCeYY%2FgW2IPm%2F54OWll4IXT7gws0qjgQIFRAAGgw2Mzc0MjMxODM4MDUiDPIKxRRYXS8C1uB9dirrA8XMUI6nKqzw76ZkPbT1GR8otjyGX%2BvwNICRhYdMsmYHwXC7EjMeOCpF0MfMR4xjmvmxPoytmsAPKXDQelAz9IXgy2A01e61Zv7uiUf3JFAVE1VHFq0jJ5vFalyQsJMk7pNrVEzE%2BomxQb9U9h9jKwSElQADZ%2FWQrGEUPJ9g2CXe1X7ykU5%2BEI4GNBMiAQIDAFtE1kDZnH1TbIRgVn2Cty3snJ1sYsD3jFbb0%2F99X8Hjw6ga%2Bv99Ba8%2F17FB5bWyODXnJTbEc6ytrwaq%2BGPt3ASLbRvdzldnCH5cdKmhsCyIGKZIInv2k%2FAa0PMYa0WldBdGbS%2F2GkINBxHEi3f5l%2F5Y3ZZcKi%2BFxh%2F2h5rYOTpfvMbEd1mCAjNgYuvBjqjG4OoDy4d%2FfFDOtE1lTDflpqdWDSgLWJoTbo5IDroPGfB9del2rz6hOFJhn6%2ByjjE8L6xbV6Lry%2B2e1C3kcaUt1souqy6Gua5lt1UjXPGuVUxxAKKIoP2o%2Bd8OnnfNe02Pt%2BohRLJNGW0b1kxAYG8zl6EM8wjejJDD6wFoOz5xc5xNX13yB%2Bed2417sU%2FyDoqul73oUSb3360oRZRXmIRPbMeI9xKuWR1f4soShm6WE19UF%2BHofdm4U%2BgtX%2BLMC695UypgjchU%2Bbcegf7mMJDO3NkGOpYBAKSuTy4Un7Csvz5MAnsXHeUYvlIHg812O7NnsTfUwna61Jz1q%2BII4B0OP61PmloaOXivafDNhRvKCoTxYVvr5hwQ4%2FCo3zXWYXPlySz1Afj8rkcijTXuw8GfDhP7Ns08PYurE74VWuZKDKFR1oPPD5q0Voz%2FjlmvNBR5ICTVOL6JY3SaTRXRn4lFHzSeTcaEk3mcN9qP&X-Amz-Signature=07d75392df92ce3ac5d732986c1fc6b2b1f717d6f2a3fdadd63c2e9fc904156a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=de99f8c67560e480&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SXPHPACU%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043724Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIEWGe3acdiNaDbvkKdgYISyUNnV63li2iyxYUuEoEP2VAiEA71l%2Fg%2FMQwcIfWsSjCeYY%2FgW2IPm%2F54OWll4IXT7gws0qjgQIFRAAGgw2Mzc0MjMxODM4MDUiDPIKxRRYXS8C1uB9dirrA8XMUI6nKqzw76ZkPbT1GR8otjyGX%2BvwNICRhYdMsmYHwXC7EjMeOCpF0MfMR4xjmvmxPoytmsAPKXDQelAz9IXgy2A01e61Zv7uiUf3JFAVE1VHFq0jJ5vFalyQsJMk7pNrVEzE%2BomxQb9U9h9jKwSElQADZ%2FWQrGEUPJ9g2CXe1X7ykU5%2BEI4GNBMiAQIDAFtE1kDZnH1TbIRgVn2Cty3snJ1sYsD3jFbb0%2F99X8Hjw6ga%2Bv99Ba8%2F17FB5bWyODXnJTbEc6ytrwaq%2BGPt3ASLbRvdzldnCH5cdKmhsCyIGKZIInv2k%2FAa0PMYa0WldBdGbS%2F2GkINBxHEi3f5l%2F5Y3ZZcKi%2BFxh%2F2h5rYOTpfvMbEd1mCAjNgYuvBjqjG4OoDy4d%2FfFDOtE1lTDflpqdWDSgLWJoTbo5IDroPGfB9del2rz6hOFJhn6%2ByjjE8L6xbV6Lry%2B2e1C3kcaUt1souqy6Gua5lt1UjXPGuVUxxAKKIoP2o%2Bd8OnnfNe02Pt%2BohRLJNGW0b1kxAYG8zl6EM8wjejJDD6wFoOz5xc5xNX13yB%2Bed2417sU%2FyDoqul73oUSb3360oRZRXmIRPbMeI9xKuWR1f4soShm6WE19UF%2BHofdm4U%2BgtX%2BLMC695UypgjchU%2Bbcegf7mMJDO3NkGOpYBAKSuTy4Un7Csvz5MAnsXHeUYvlIHg812O7NnsTfUwna61Jz1q%2BII4B0OP61PmloaOXivafDNhRvKCoTxYVvr5hwQ4%2FCo3zXWYXPlySz1Afj8rkcijTXuw8GfDhP7Ns08PYurE74VWuZKDKFR1oPPD5q0Voz%2FjlmvNBR5ICTVOL6JY3SaTRXRn4lFHzSeTcaEk3mcN9qP&X-Amz-Signature=e913827ebd086a18c0ab6b6f0d26738f879e49a87ae6e90bc4ad0104820466e6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=94af2c8f34c67af5&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SXPHPACU%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043724Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIEWGe3acdiNaDbvkKdgYISyUNnV63li2iyxYUuEoEP2VAiEA71l%2Fg%2FMQwcIfWsSjCeYY%2FgW2IPm%2F54OWll4IXT7gws0qjgQIFRAAGgw2Mzc0MjMxODM4MDUiDPIKxRRYXS8C1uB9dirrA8XMUI6nKqzw76ZkPbT1GR8otjyGX%2BvwNICRhYdMsmYHwXC7EjMeOCpF0MfMR4xjmvmxPoytmsAPKXDQelAz9IXgy2A01e61Zv7uiUf3JFAVE1VHFq0jJ5vFalyQsJMk7pNrVEzE%2BomxQb9U9h9jKwSElQADZ%2FWQrGEUPJ9g2CXe1X7ykU5%2BEI4GNBMiAQIDAFtE1kDZnH1TbIRgVn2Cty3snJ1sYsD3jFbb0%2F99X8Hjw6ga%2Bv99Ba8%2F17FB5bWyODXnJTbEc6ytrwaq%2BGPt3ASLbRvdzldnCH5cdKmhsCyIGKZIInv2k%2FAa0PMYa0WldBdGbS%2F2GkINBxHEi3f5l%2F5Y3ZZcKi%2BFxh%2F2h5rYOTpfvMbEd1mCAjNgYuvBjqjG4OoDy4d%2FfFDOtE1lTDflpqdWDSgLWJoTbo5IDroPGfB9del2rz6hOFJhn6%2ByjjE8L6xbV6Lry%2B2e1C3kcaUt1souqy6Gua5lt1UjXPGuVUxxAKKIoP2o%2Bd8OnnfNe02Pt%2BohRLJNGW0b1kxAYG8zl6EM8wjejJDD6wFoOz5xc5xNX13yB%2Bed2417sU%2FyDoqul73oUSb3360oRZRXmIRPbMeI9xKuWR1f4soShm6WE19UF%2BHofdm4U%2BgtX%2BLMC695UypgjchU%2Bbcegf7mMJDO3NkGOpYBAKSuTy4Un7Csvz5MAnsXHeUYvlIHg812O7NnsTfUwna61Jz1q%2BII4B0OP61PmloaOXivafDNhRvKCoTxYVvr5hwQ4%2FCo3zXWYXPlySz1Afj8rkcijTXuw8GfDhP7Ns08PYurE74VWuZKDKFR1oPPD5q0Voz%2FjlmvNBR5ICTVOL6JY3SaTRXRn4lFHzSeTcaEk3mcN9qP&X-Amz-Signature=aca226ba0263c11d6a293eee7c768936f6a6cc5a55147c32ae0d853f0b883499&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6f59502c1f5f1d3a&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SXPHPACU%2F20270101%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270101T043724Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEwaCXVzLXdlc3QtMiJHMEUCIEWGe3acdiNaDbvkKdgYISyUNnV63li2iyxYUuEoEP2VAiEA71l%2Fg%2FMQwcIfWsSjCeYY%2FgW2IPm%2F54OWll4IXT7gws0qjgQIFRAAGgw2Mzc0MjMxODM4MDUiDPIKxRRYXS8C1uB9dirrA8XMUI6nKqzw76ZkPbT1GR8otjyGX%2BvwNICRhYdMsmYHwXC7EjMeOCpF0MfMR4xjmvmxPoytmsAPKXDQelAz9IXgy2A01e61Zv7uiUf3JFAVE1VHFq0jJ5vFalyQsJMk7pNrVEzE%2BomxQb9U9h9jKwSElQADZ%2FWQrGEUPJ9g2CXe1X7ykU5%2BEI4GNBMiAQIDAFtE1kDZnH1TbIRgVn2Cty3snJ1sYsD3jFbb0%2F99X8Hjw6ga%2Bv99Ba8%2F17FB5bWyODXnJTbEc6ytrwaq%2BGPt3ASLbRvdzldnCH5cdKmhsCyIGKZIInv2k%2FAa0PMYa0WldBdGbS%2F2GkINBxHEi3f5l%2F5Y3ZZcKi%2BFxh%2F2h5rYOTpfvMbEd1mCAjNgYuvBjqjG4OoDy4d%2FfFDOtE1lTDflpqdWDSgLWJoTbo5IDroPGfB9del2rz6hOFJhn6%2ByjjE8L6xbV6Lry%2B2e1C3kcaUt1souqy6Gua5lt1UjXPGuVUxxAKKIoP2o%2Bd8OnnfNe02Pt%2BohRLJNGW0b1kxAYG8zl6EM8wjejJDD6wFoOz5xc5xNX13yB%2Bed2417sU%2FyDoqul73oUSb3360oRZRXmIRPbMeI9xKuWR1f4soShm6WE19UF%2BHofdm4U%2BgtX%2BLMC695UypgjchU%2Bbcegf7mMJDO3NkGOpYBAKSuTy4Un7Csvz5MAnsXHeUYvlIHg812O7NnsTfUwna61Jz1q%2BII4B0OP61PmloaOXivafDNhRvKCoTxYVvr5hwQ4%2FCo3zXWYXPlySz1Afj8rkcijTXuw8GfDhP7Ns08PYurE74VWuZKDKFR1oPPD5q0Voz%2FjlmvNBR5ICTVOL6JY3SaTRXRn4lFHzSeTcaEk3mcN9qP&X-Amz-Signature=a04529d01ff50879ae5c2ee6a02bc44253a1e306c81a7025c5d74c266eced993&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=661a85cae89047d3&x-notion-source=api)
