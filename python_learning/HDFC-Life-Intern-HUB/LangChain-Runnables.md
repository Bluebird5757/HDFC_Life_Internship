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
fetched_at: '2026-12-01T12:59:49.063Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQT4AKY6%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T125943Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJHMEUCIQCXjDU6ZTKo3nFkEWUs%2BlIV31t9x6mprkrODyHrS2hoGAIgPefw%2FgmFfwiNEFeM4SG9VbOlR4PGDgN%2BEbC1mnb1nLwq%2FwMINhAAGgw2Mzc0MjMxODM4MDUiDGSV%2FGQ5fFzp5hS5PSrcA%2BAVLiM%2FQClj%2F5rjbajidVLtl2RDh03YKpZA%2FpvbeVYtNFtqkNvf6BrWtRO%2FM2vCaEuWVsRu6H8D59rP4GFG4YwUW55vCuVJKUurDySGxFOJAscV2i%2BIpsMxM9cP3oppN%2Fx5ugVvbPxQHHUaD6MnxFcIygW6kbUerZRAA8QrlGBGl8x5KAo1fT%2BjQOhhdpCdn7EcE7G%2FqtRWMkPTEEk688pvurz09LNwJV67VUPq752yUrf69d4v9E3HbMf19F%2F9312iRnNlvWxCetqyXUKXZ7%2Fee7yT%2BeN2pmjbFup3vOESi3TjztdCZbnqLTpRGKiiPCcn%2FVg8WlVg1wUJVlZdz8%2FMbArJLySO369yYDeaDr1EnF3ZQX%2FllJMuO%2FGigGBiRAMPlLfEnsM6LJ0N7Oz2ChoSSTqIctD1AFZqp9U3qN6q2YfRPZPdimotmRSNsHMF7jI%2F3rwQ%2BuPZZwMfetBcPgb%2FrbT0tYsUCVOY7dlRnLvftn7lrNrRL9HpWU%2BNpwnAXGUsT4BFdfoaiIBTgMoyc44yCsRflkEy7FrGMSOsTC16BVP%2FwKAqIfPt1BaVvBIOmDP%2Fct9Y8hwkVakjrnyVlkMiDRt0Hi42WL4VBaKfVI3YdYvMnDfBBLNNFhNZMI37utgGOqUB2%2FgP4yuHbwHW%2BsZK1Bvk0fzvPxZ1uqd%2F0pEriA2GpPDZF7LZVoxitE%2FGnEnTXr%2Bs4Z8lEnBqdNj3s9uTjGYMYZUl2rkelYmIcxIRcBIvivATjPwjTNurKmXtuTvvKckbWz9d3gGj62Z8BQ03uhPXLRS1nafhVLDw4sytdHehsxdmSBfS2KQwKcBrlicqf8e2BsqyfBf4PLw%2BwfcH%2BgkflG0wm%2B1e&X-Amz-Signature=6ce1c35ac8297ee6ff72fd7bcb64ff72750e0111d7f4d1a1c888b48d1d74d256&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQT4AKY6%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T125943Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJHMEUCIQCXjDU6ZTKo3nFkEWUs%2BlIV31t9x6mprkrODyHrS2hoGAIgPefw%2FgmFfwiNEFeM4SG9VbOlR4PGDgN%2BEbC1mnb1nLwq%2FwMINhAAGgw2Mzc0MjMxODM4MDUiDGSV%2FGQ5fFzp5hS5PSrcA%2BAVLiM%2FQClj%2F5rjbajidVLtl2RDh03YKpZA%2FpvbeVYtNFtqkNvf6BrWtRO%2FM2vCaEuWVsRu6H8D59rP4GFG4YwUW55vCuVJKUurDySGxFOJAscV2i%2BIpsMxM9cP3oppN%2Fx5ugVvbPxQHHUaD6MnxFcIygW6kbUerZRAA8QrlGBGl8x5KAo1fT%2BjQOhhdpCdn7EcE7G%2FqtRWMkPTEEk688pvurz09LNwJV67VUPq752yUrf69d4v9E3HbMf19F%2F9312iRnNlvWxCetqyXUKXZ7%2Fee7yT%2BeN2pmjbFup3vOESi3TjztdCZbnqLTpRGKiiPCcn%2FVg8WlVg1wUJVlZdz8%2FMbArJLySO369yYDeaDr1EnF3ZQX%2FllJMuO%2FGigGBiRAMPlLfEnsM6LJ0N7Oz2ChoSSTqIctD1AFZqp9U3qN6q2YfRPZPdimotmRSNsHMF7jI%2F3rwQ%2BuPZZwMfetBcPgb%2FrbT0tYsUCVOY7dlRnLvftn7lrNrRL9HpWU%2BNpwnAXGUsT4BFdfoaiIBTgMoyc44yCsRflkEy7FrGMSOsTC16BVP%2FwKAqIfPt1BaVvBIOmDP%2Fct9Y8hwkVakjrnyVlkMiDRt0Hi42WL4VBaKfVI3YdYvMnDfBBLNNFhNZMI37utgGOqUB2%2FgP4yuHbwHW%2BsZK1Bvk0fzvPxZ1uqd%2F0pEriA2GpPDZF7LZVoxitE%2FGnEnTXr%2Bs4Z8lEnBqdNj3s9uTjGYMYZUl2rkelYmIcxIRcBIvivATjPwjTNurKmXtuTvvKckbWz9d3gGj62Z8BQ03uhPXLRS1nafhVLDw4sytdHehsxdmSBfS2KQwKcBrlicqf8e2BsqyfBf4PLw%2BwfcH%2BgkflG0wm%2B1e&X-Amz-Signature=421c8e433b6284c1aee502ed64d6e5d5537782a7473b4ff84106f5a2274dc0df&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQT4AKY6%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T125943Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJHMEUCIQCXjDU6ZTKo3nFkEWUs%2BlIV31t9x6mprkrODyHrS2hoGAIgPefw%2FgmFfwiNEFeM4SG9VbOlR4PGDgN%2BEbC1mnb1nLwq%2FwMINhAAGgw2Mzc0MjMxODM4MDUiDGSV%2FGQ5fFzp5hS5PSrcA%2BAVLiM%2FQClj%2F5rjbajidVLtl2RDh03YKpZA%2FpvbeVYtNFtqkNvf6BrWtRO%2FM2vCaEuWVsRu6H8D59rP4GFG4YwUW55vCuVJKUurDySGxFOJAscV2i%2BIpsMxM9cP3oppN%2Fx5ugVvbPxQHHUaD6MnxFcIygW6kbUerZRAA8QrlGBGl8x5KAo1fT%2BjQOhhdpCdn7EcE7G%2FqtRWMkPTEEk688pvurz09LNwJV67VUPq752yUrf69d4v9E3HbMf19F%2F9312iRnNlvWxCetqyXUKXZ7%2Fee7yT%2BeN2pmjbFup3vOESi3TjztdCZbnqLTpRGKiiPCcn%2FVg8WlVg1wUJVlZdz8%2FMbArJLySO369yYDeaDr1EnF3ZQX%2FllJMuO%2FGigGBiRAMPlLfEnsM6LJ0N7Oz2ChoSSTqIctD1AFZqp9U3qN6q2YfRPZPdimotmRSNsHMF7jI%2F3rwQ%2BuPZZwMfetBcPgb%2FrbT0tYsUCVOY7dlRnLvftn7lrNrRL9HpWU%2BNpwnAXGUsT4BFdfoaiIBTgMoyc44yCsRflkEy7FrGMSOsTC16BVP%2FwKAqIfPt1BaVvBIOmDP%2Fct9Y8hwkVakjrnyVlkMiDRt0Hi42WL4VBaKfVI3YdYvMnDfBBLNNFhNZMI37utgGOqUB2%2FgP4yuHbwHW%2BsZK1Bvk0fzvPxZ1uqd%2F0pEriA2GpPDZF7LZVoxitE%2FGnEnTXr%2Bs4Z8lEnBqdNj3s9uTjGYMYZUl2rkelYmIcxIRcBIvivATjPwjTNurKmXtuTvvKckbWz9d3gGj62Z8BQ03uhPXLRS1nafhVLDw4sytdHehsxdmSBfS2KQwKcBrlicqf8e2BsqyfBf4PLw%2BwfcH%2BgkflG0wm%2B1e&X-Amz-Signature=4eb2889ef7b5c2eb6a659e4231cc77bceb127ced5d552f94288b8cf5bdfbdef6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQT4AKY6%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T125943Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJHMEUCIQCXjDU6ZTKo3nFkEWUs%2BlIV31t9x6mprkrODyHrS2hoGAIgPefw%2FgmFfwiNEFeM4SG9VbOlR4PGDgN%2BEbC1mnb1nLwq%2FwMINhAAGgw2Mzc0MjMxODM4MDUiDGSV%2FGQ5fFzp5hS5PSrcA%2BAVLiM%2FQClj%2F5rjbajidVLtl2RDh03YKpZA%2FpvbeVYtNFtqkNvf6BrWtRO%2FM2vCaEuWVsRu6H8D59rP4GFG4YwUW55vCuVJKUurDySGxFOJAscV2i%2BIpsMxM9cP3oppN%2Fx5ugVvbPxQHHUaD6MnxFcIygW6kbUerZRAA8QrlGBGl8x5KAo1fT%2BjQOhhdpCdn7EcE7G%2FqtRWMkPTEEk688pvurz09LNwJV67VUPq752yUrf69d4v9E3HbMf19F%2F9312iRnNlvWxCetqyXUKXZ7%2Fee7yT%2BeN2pmjbFup3vOESi3TjztdCZbnqLTpRGKiiPCcn%2FVg8WlVg1wUJVlZdz8%2FMbArJLySO369yYDeaDr1EnF3ZQX%2FllJMuO%2FGigGBiRAMPlLfEnsM6LJ0N7Oz2ChoSSTqIctD1AFZqp9U3qN6q2YfRPZPdimotmRSNsHMF7jI%2F3rwQ%2BuPZZwMfetBcPgb%2FrbT0tYsUCVOY7dlRnLvftn7lrNrRL9HpWU%2BNpwnAXGUsT4BFdfoaiIBTgMoyc44yCsRflkEy7FrGMSOsTC16BVP%2FwKAqIfPt1BaVvBIOmDP%2Fct9Y8hwkVakjrnyVlkMiDRt0Hi42WL4VBaKfVI3YdYvMnDfBBLNNFhNZMI37utgGOqUB2%2FgP4yuHbwHW%2BsZK1Bvk0fzvPxZ1uqd%2F0pEriA2GpPDZF7LZVoxitE%2FGnEnTXr%2Bs4Z8lEnBqdNj3s9uTjGYMYZUl2rkelYmIcxIRcBIvivATjPwjTNurKmXtuTvvKckbWz9d3gGj62Z8BQ03uhPXLRS1nafhVLDw4sytdHehsxdmSBfS2KQwKcBrlicqf8e2BsqyfBf4PLw%2BwfcH%2BgkflG0wm%2B1e&X-Amz-Signature=ec993cde9dd6b213d3da178fb8060432138cbb01f71092c00430bf6ca27f8d21&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQT4AKY6%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T125943Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJHMEUCIQCXjDU6ZTKo3nFkEWUs%2BlIV31t9x6mprkrODyHrS2hoGAIgPefw%2FgmFfwiNEFeM4SG9VbOlR4PGDgN%2BEbC1mnb1nLwq%2FwMINhAAGgw2Mzc0MjMxODM4MDUiDGSV%2FGQ5fFzp5hS5PSrcA%2BAVLiM%2FQClj%2F5rjbajidVLtl2RDh03YKpZA%2FpvbeVYtNFtqkNvf6BrWtRO%2FM2vCaEuWVsRu6H8D59rP4GFG4YwUW55vCuVJKUurDySGxFOJAscV2i%2BIpsMxM9cP3oppN%2Fx5ugVvbPxQHHUaD6MnxFcIygW6kbUerZRAA8QrlGBGl8x5KAo1fT%2BjQOhhdpCdn7EcE7G%2FqtRWMkPTEEk688pvurz09LNwJV67VUPq752yUrf69d4v9E3HbMf19F%2F9312iRnNlvWxCetqyXUKXZ7%2Fee7yT%2BeN2pmjbFup3vOESi3TjztdCZbnqLTpRGKiiPCcn%2FVg8WlVg1wUJVlZdz8%2FMbArJLySO369yYDeaDr1EnF3ZQX%2FllJMuO%2FGigGBiRAMPlLfEnsM6LJ0N7Oz2ChoSSTqIctD1AFZqp9U3qN6q2YfRPZPdimotmRSNsHMF7jI%2F3rwQ%2BuPZZwMfetBcPgb%2FrbT0tYsUCVOY7dlRnLvftn7lrNrRL9HpWU%2BNpwnAXGUsT4BFdfoaiIBTgMoyc44yCsRflkEy7FrGMSOsTC16BVP%2FwKAqIfPt1BaVvBIOmDP%2Fct9Y8hwkVakjrnyVlkMiDRt0Hi42WL4VBaKfVI3YdYvMnDfBBLNNFhNZMI37utgGOqUB2%2FgP4yuHbwHW%2BsZK1Bvk0fzvPxZ1uqd%2F0pEriA2GpPDZF7LZVoxitE%2FGnEnTXr%2Bs4Z8lEnBqdNj3s9uTjGYMYZUl2rkelYmIcxIRcBIvivATjPwjTNurKmXtuTvvKckbWz9d3gGj62Z8BQ03uhPXLRS1nafhVLDw4sytdHehsxdmSBfS2KQwKcBrlicqf8e2BsqyfBf4PLw%2BwfcH%2BgkflG0wm%2B1e&X-Amz-Signature=97632799244c888796bbfe983a6144c912238bd79c31418d47d0a6d4b1b11b4d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQT4AKY6%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T125943Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJHMEUCIQCXjDU6ZTKo3nFkEWUs%2BlIV31t9x6mprkrODyHrS2hoGAIgPefw%2FgmFfwiNEFeM4SG9VbOlR4PGDgN%2BEbC1mnb1nLwq%2FwMINhAAGgw2Mzc0MjMxODM4MDUiDGSV%2FGQ5fFzp5hS5PSrcA%2BAVLiM%2FQClj%2F5rjbajidVLtl2RDh03YKpZA%2FpvbeVYtNFtqkNvf6BrWtRO%2FM2vCaEuWVsRu6H8D59rP4GFG4YwUW55vCuVJKUurDySGxFOJAscV2i%2BIpsMxM9cP3oppN%2Fx5ugVvbPxQHHUaD6MnxFcIygW6kbUerZRAA8QrlGBGl8x5KAo1fT%2BjQOhhdpCdn7EcE7G%2FqtRWMkPTEEk688pvurz09LNwJV67VUPq752yUrf69d4v9E3HbMf19F%2F9312iRnNlvWxCetqyXUKXZ7%2Fee7yT%2BeN2pmjbFup3vOESi3TjztdCZbnqLTpRGKiiPCcn%2FVg8WlVg1wUJVlZdz8%2FMbArJLySO369yYDeaDr1EnF3ZQX%2FllJMuO%2FGigGBiRAMPlLfEnsM6LJ0N7Oz2ChoSSTqIctD1AFZqp9U3qN6q2YfRPZPdimotmRSNsHMF7jI%2F3rwQ%2BuPZZwMfetBcPgb%2FrbT0tYsUCVOY7dlRnLvftn7lrNrRL9HpWU%2BNpwnAXGUsT4BFdfoaiIBTgMoyc44yCsRflkEy7FrGMSOsTC16BVP%2FwKAqIfPt1BaVvBIOmDP%2Fct9Y8hwkVakjrnyVlkMiDRt0Hi42WL4VBaKfVI3YdYvMnDfBBLNNFhNZMI37utgGOqUB2%2FgP4yuHbwHW%2BsZK1Bvk0fzvPxZ1uqd%2F0pEriA2GpPDZF7LZVoxitE%2FGnEnTXr%2Bs4Z8lEnBqdNj3s9uTjGYMYZUl2rkelYmIcxIRcBIvivATjPwjTNurKmXtuTvvKckbWz9d3gGj62Z8BQ03uhPXLRS1nafhVLDw4sytdHehsxdmSBfS2KQwKcBrlicqf8e2BsqyfBf4PLw%2BwfcH%2BgkflG0wm%2B1e&X-Amz-Signature=b10fc9c5b998885d16847ac2ba96ca1758f04cdb1743728f33bc4f5f0f503f27&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQT4AKY6%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T125943Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJHMEUCIQCXjDU6ZTKo3nFkEWUs%2BlIV31t9x6mprkrODyHrS2hoGAIgPefw%2FgmFfwiNEFeM4SG9VbOlR4PGDgN%2BEbC1mnb1nLwq%2FwMINhAAGgw2Mzc0MjMxODM4MDUiDGSV%2FGQ5fFzp5hS5PSrcA%2BAVLiM%2FQClj%2F5rjbajidVLtl2RDh03YKpZA%2FpvbeVYtNFtqkNvf6BrWtRO%2FM2vCaEuWVsRu6H8D59rP4GFG4YwUW55vCuVJKUurDySGxFOJAscV2i%2BIpsMxM9cP3oppN%2Fx5ugVvbPxQHHUaD6MnxFcIygW6kbUerZRAA8QrlGBGl8x5KAo1fT%2BjQOhhdpCdn7EcE7G%2FqtRWMkPTEEk688pvurz09LNwJV67VUPq752yUrf69d4v9E3HbMf19F%2F9312iRnNlvWxCetqyXUKXZ7%2Fee7yT%2BeN2pmjbFup3vOESi3TjztdCZbnqLTpRGKiiPCcn%2FVg8WlVg1wUJVlZdz8%2FMbArJLySO369yYDeaDr1EnF3ZQX%2FllJMuO%2FGigGBiRAMPlLfEnsM6LJ0N7Oz2ChoSSTqIctD1AFZqp9U3qN6q2YfRPZPdimotmRSNsHMF7jI%2F3rwQ%2BuPZZwMfetBcPgb%2FrbT0tYsUCVOY7dlRnLvftn7lrNrRL9HpWU%2BNpwnAXGUsT4BFdfoaiIBTgMoyc44yCsRflkEy7FrGMSOsTC16BVP%2FwKAqIfPt1BaVvBIOmDP%2Fct9Y8hwkVakjrnyVlkMiDRt0Hi42WL4VBaKfVI3YdYvMnDfBBLNNFhNZMI37utgGOqUB2%2FgP4yuHbwHW%2BsZK1Bvk0fzvPxZ1uqd%2F0pEriA2GpPDZF7LZVoxitE%2FGnEnTXr%2Bs4Z8lEnBqdNj3s9uTjGYMYZUl2rkelYmIcxIRcBIvivATjPwjTNurKmXtuTvvKckbWz9d3gGj62Z8BQ03uhPXLRS1nafhVLDw4sytdHehsxdmSBfS2KQwKcBrlicqf8e2BsqyfBf4PLw%2BwfcH%2BgkflG0wm%2B1e&X-Amz-Signature=513c24650673a35a9ff385614530d1509b6421e1f12a52165cbf916adab66b15&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQT4AKY6%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T125943Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJHMEUCIQCXjDU6ZTKo3nFkEWUs%2BlIV31t9x6mprkrODyHrS2hoGAIgPefw%2FgmFfwiNEFeM4SG9VbOlR4PGDgN%2BEbC1mnb1nLwq%2FwMINhAAGgw2Mzc0MjMxODM4MDUiDGSV%2FGQ5fFzp5hS5PSrcA%2BAVLiM%2FQClj%2F5rjbajidVLtl2RDh03YKpZA%2FpvbeVYtNFtqkNvf6BrWtRO%2FM2vCaEuWVsRu6H8D59rP4GFG4YwUW55vCuVJKUurDySGxFOJAscV2i%2BIpsMxM9cP3oppN%2Fx5ugVvbPxQHHUaD6MnxFcIygW6kbUerZRAA8QrlGBGl8x5KAo1fT%2BjQOhhdpCdn7EcE7G%2FqtRWMkPTEEk688pvurz09LNwJV67VUPq752yUrf69d4v9E3HbMf19F%2F9312iRnNlvWxCetqyXUKXZ7%2Fee7yT%2BeN2pmjbFup3vOESi3TjztdCZbnqLTpRGKiiPCcn%2FVg8WlVg1wUJVlZdz8%2FMbArJLySO369yYDeaDr1EnF3ZQX%2FllJMuO%2FGigGBiRAMPlLfEnsM6LJ0N7Oz2ChoSSTqIctD1AFZqp9U3qN6q2YfRPZPdimotmRSNsHMF7jI%2F3rwQ%2BuPZZwMfetBcPgb%2FrbT0tYsUCVOY7dlRnLvftn7lrNrRL9HpWU%2BNpwnAXGUsT4BFdfoaiIBTgMoyc44yCsRflkEy7FrGMSOsTC16BVP%2FwKAqIfPt1BaVvBIOmDP%2Fct9Y8hwkVakjrnyVlkMiDRt0Hi42WL4VBaKfVI3YdYvMnDfBBLNNFhNZMI37utgGOqUB2%2FgP4yuHbwHW%2BsZK1Bvk0fzvPxZ1uqd%2F0pEriA2GpPDZF7LZVoxitE%2FGnEnTXr%2Bs4Z8lEnBqdNj3s9uTjGYMYZUl2rkelYmIcxIRcBIvivATjPwjTNurKmXtuTvvKckbWz9d3gGj62Z8BQ03uhPXLRS1nafhVLDw4sytdHehsxdmSBfS2KQwKcBrlicqf8e2BsqyfBf4PLw%2BwfcH%2BgkflG0wm%2B1e&X-Amz-Signature=35cde5daa2cd913a9ce4f0793b064a3870fbf2ecc63a55440663d94dec8d3824&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SQT4AKY6%2F20261201%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261201T125943Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEG0aCXVzLXdlc3QtMiJHMEUCIQCXjDU6ZTKo3nFkEWUs%2BlIV31t9x6mprkrODyHrS2hoGAIgPefw%2FgmFfwiNEFeM4SG9VbOlR4PGDgN%2BEbC1mnb1nLwq%2FwMINhAAGgw2Mzc0MjMxODM4MDUiDGSV%2FGQ5fFzp5hS5PSrcA%2BAVLiM%2FQClj%2F5rjbajidVLtl2RDh03YKpZA%2FpvbeVYtNFtqkNvf6BrWtRO%2FM2vCaEuWVsRu6H8D59rP4GFG4YwUW55vCuVJKUurDySGxFOJAscV2i%2BIpsMxM9cP3oppN%2Fx5ugVvbPxQHHUaD6MnxFcIygW6kbUerZRAA8QrlGBGl8x5KAo1fT%2BjQOhhdpCdn7EcE7G%2FqtRWMkPTEEk688pvurz09LNwJV67VUPq752yUrf69d4v9E3HbMf19F%2F9312iRnNlvWxCetqyXUKXZ7%2Fee7yT%2BeN2pmjbFup3vOESi3TjztdCZbnqLTpRGKiiPCcn%2FVg8WlVg1wUJVlZdz8%2FMbArJLySO369yYDeaDr1EnF3ZQX%2FllJMuO%2FGigGBiRAMPlLfEnsM6LJ0N7Oz2ChoSSTqIctD1AFZqp9U3qN6q2YfRPZPdimotmRSNsHMF7jI%2F3rwQ%2BuPZZwMfetBcPgb%2FrbT0tYsUCVOY7dlRnLvftn7lrNrRL9HpWU%2BNpwnAXGUsT4BFdfoaiIBTgMoyc44yCsRflkEy7FrGMSOsTC16BVP%2FwKAqIfPt1BaVvBIOmDP%2Fct9Y8hwkVakjrnyVlkMiDRt0Hi42WL4VBaKfVI3YdYvMnDfBBLNNFhNZMI37utgGOqUB2%2FgP4yuHbwHW%2BsZK1Bvk0fzvPxZ1uqd%2F0pEriA2GpPDZF7LZVoxitE%2FGnEnTXr%2Bs4Z8lEnBqdNj3s9uTjGYMYZUl2rkelYmIcxIRcBIvivATjPwjTNurKmXtuTvvKckbWz9d3gGj62Z8BQ03uhPXLRS1nafhVLDw4sytdHehsxdmSBfS2KQwKcBrlicqf8e2BsqyfBf4PLw%2BwfcH%2BgkflG0wm%2B1e&X-Amz-Signature=d507c6dee021e40fd34ab3afab9253e21ccdd4b4e9e82147c059e197c05ca571&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
