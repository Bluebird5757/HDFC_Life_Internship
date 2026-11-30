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
fetched_at: '2026-11-30T05:03:57.809Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665GAKN2JA%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T050351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEoaCXVzLXdlc3QtMiJIMEYCIQD4530kdRrGxnMu21gLpYDkH7%2FtMKzQp7kJF0TFS5WfyQIhANWpXVjYkHn%2FxtT%2BycNjsKuf9WG%2BPdlFH6HQRgqsVKdHKv8DCBIQABoMNjM3NDIzMTgzODA1IgwQGWVhSTeefTUNw3Iq3AM2O9xC3gT8ZlNNFG3BWfv%2B4Uw%2BDeEc5bMVhK7Eu3iRGwo7Kgrd7865F%2BnVaqMhllx9%2BNRZo1ypco0wu10jxsKGTSdtySMSbn3IEqgnWtuY28ghSnlp3CzethVmSXSUAonA1cpRU0pNe0mxzTmgYqh5q9MO%2Bjwoqfn6fiYAlCrV16ok2pthUFoahGviJ0OLNZh9xednUfqCBglV0c14brTH7oNtn0gHCj5d0gSStE4M5GPTQNhHd3GUamZXGrFUurw1bkJe5njYgO8Uk721b5wR2%2B0rbanCjst6h2xJ6EQwf91UCWih7HgwlvSAiV7PHc0l8DJpSy5YbcGiT%2F712q5lee5jheAgutIdu04lyyK7j3yLtqZpXAdDz%2FqrdUOK6WUlAsacC4zjqno6y1mkodNrNcGawHjnukF2xaJUMV5SIVweVsaJAVNijebOxQqQTei3mxuSLZs%2F2kc543d%2BFudSBLZCkBBXhPDqDPadmbW22mP3qfAi1NOUamFZMoTK%2B1LzZxGJuNeiGzL%2FozGOtrT%2F2nsbdEpYmuTK7c6wHOxwFo2Jt%2BMP4kebl2n85bd%2BXTDs5iC9bMEyFmI5Lo0Pg9XrBNKIuX%2B5tMFnAWd7xYrIxqfLzLisHBJHCVR8BzCZn7PYBjqkAWt%2FCcBfgqbkssq8FhOuQ%2FDtFn9cSo9L9Wf%2FiV5cSndORyCaAaFF21B7klxb1ah9oKGFqGVHKMsayzzOLNm67vey%2BN9yLMtQNCARSfgay0h35igxUsFpF9YTzvAKAzwhg8OTlrA42r2yszea8HhkXs6ItUSI9pkC5xNPTJEVIDbMCgskTnaTjP6XUV0kT0PyUpo5lmDnnsasadRVKpGkXv6y9ey4&X-Amz-Signature=596e0b2895ae592ee0e2af3a9df51847134964f0f7362efba938765d82aef6a4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665GAKN2JA%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T050351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEoaCXVzLXdlc3QtMiJIMEYCIQD4530kdRrGxnMu21gLpYDkH7%2FtMKzQp7kJF0TFS5WfyQIhANWpXVjYkHn%2FxtT%2BycNjsKuf9WG%2BPdlFH6HQRgqsVKdHKv8DCBIQABoMNjM3NDIzMTgzODA1IgwQGWVhSTeefTUNw3Iq3AM2O9xC3gT8ZlNNFG3BWfv%2B4Uw%2BDeEc5bMVhK7Eu3iRGwo7Kgrd7865F%2BnVaqMhllx9%2BNRZo1ypco0wu10jxsKGTSdtySMSbn3IEqgnWtuY28ghSnlp3CzethVmSXSUAonA1cpRU0pNe0mxzTmgYqh5q9MO%2Bjwoqfn6fiYAlCrV16ok2pthUFoahGviJ0OLNZh9xednUfqCBglV0c14brTH7oNtn0gHCj5d0gSStE4M5GPTQNhHd3GUamZXGrFUurw1bkJe5njYgO8Uk721b5wR2%2B0rbanCjst6h2xJ6EQwf91UCWih7HgwlvSAiV7PHc0l8DJpSy5YbcGiT%2F712q5lee5jheAgutIdu04lyyK7j3yLtqZpXAdDz%2FqrdUOK6WUlAsacC4zjqno6y1mkodNrNcGawHjnukF2xaJUMV5SIVweVsaJAVNijebOxQqQTei3mxuSLZs%2F2kc543d%2BFudSBLZCkBBXhPDqDPadmbW22mP3qfAi1NOUamFZMoTK%2B1LzZxGJuNeiGzL%2FozGOtrT%2F2nsbdEpYmuTK7c6wHOxwFo2Jt%2BMP4kebl2n85bd%2BXTDs5iC9bMEyFmI5Lo0Pg9XrBNKIuX%2B5tMFnAWd7xYrIxqfLzLisHBJHCVR8BzCZn7PYBjqkAWt%2FCcBfgqbkssq8FhOuQ%2FDtFn9cSo9L9Wf%2FiV5cSndORyCaAaFF21B7klxb1ah9oKGFqGVHKMsayzzOLNm67vey%2BN9yLMtQNCARSfgay0h35igxUsFpF9YTzvAKAzwhg8OTlrA42r2yszea8HhkXs6ItUSI9pkC5xNPTJEVIDbMCgskTnaTjP6XUV0kT0PyUpo5lmDnnsasadRVKpGkXv6y9ey4&X-Amz-Signature=5db18810a6578971a1f1607ec7a5a29487f0b3492d7433b03112b2cdcfbfe5d9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665GAKN2JA%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T050351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEoaCXVzLXdlc3QtMiJIMEYCIQD4530kdRrGxnMu21gLpYDkH7%2FtMKzQp7kJF0TFS5WfyQIhANWpXVjYkHn%2FxtT%2BycNjsKuf9WG%2BPdlFH6HQRgqsVKdHKv8DCBIQABoMNjM3NDIzMTgzODA1IgwQGWVhSTeefTUNw3Iq3AM2O9xC3gT8ZlNNFG3BWfv%2B4Uw%2BDeEc5bMVhK7Eu3iRGwo7Kgrd7865F%2BnVaqMhllx9%2BNRZo1ypco0wu10jxsKGTSdtySMSbn3IEqgnWtuY28ghSnlp3CzethVmSXSUAonA1cpRU0pNe0mxzTmgYqh5q9MO%2Bjwoqfn6fiYAlCrV16ok2pthUFoahGviJ0OLNZh9xednUfqCBglV0c14brTH7oNtn0gHCj5d0gSStE4M5GPTQNhHd3GUamZXGrFUurw1bkJe5njYgO8Uk721b5wR2%2B0rbanCjst6h2xJ6EQwf91UCWih7HgwlvSAiV7PHc0l8DJpSy5YbcGiT%2F712q5lee5jheAgutIdu04lyyK7j3yLtqZpXAdDz%2FqrdUOK6WUlAsacC4zjqno6y1mkodNrNcGawHjnukF2xaJUMV5SIVweVsaJAVNijebOxQqQTei3mxuSLZs%2F2kc543d%2BFudSBLZCkBBXhPDqDPadmbW22mP3qfAi1NOUamFZMoTK%2B1LzZxGJuNeiGzL%2FozGOtrT%2F2nsbdEpYmuTK7c6wHOxwFo2Jt%2BMP4kebl2n85bd%2BXTDs5iC9bMEyFmI5Lo0Pg9XrBNKIuX%2B5tMFnAWd7xYrIxqfLzLisHBJHCVR8BzCZn7PYBjqkAWt%2FCcBfgqbkssq8FhOuQ%2FDtFn9cSo9L9Wf%2FiV5cSndORyCaAaFF21B7klxb1ah9oKGFqGVHKMsayzzOLNm67vey%2BN9yLMtQNCARSfgay0h35igxUsFpF9YTzvAKAzwhg8OTlrA42r2yszea8HhkXs6ItUSI9pkC5xNPTJEVIDbMCgskTnaTjP6XUV0kT0PyUpo5lmDnnsasadRVKpGkXv6y9ey4&X-Amz-Signature=001bdbbea05c5a6a0c4c310beced0985e2d1bb522cf8d45a61d23dc0e38eb811&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665GAKN2JA%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T050351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEoaCXVzLXdlc3QtMiJIMEYCIQD4530kdRrGxnMu21gLpYDkH7%2FtMKzQp7kJF0TFS5WfyQIhANWpXVjYkHn%2FxtT%2BycNjsKuf9WG%2BPdlFH6HQRgqsVKdHKv8DCBIQABoMNjM3NDIzMTgzODA1IgwQGWVhSTeefTUNw3Iq3AM2O9xC3gT8ZlNNFG3BWfv%2B4Uw%2BDeEc5bMVhK7Eu3iRGwo7Kgrd7865F%2BnVaqMhllx9%2BNRZo1ypco0wu10jxsKGTSdtySMSbn3IEqgnWtuY28ghSnlp3CzethVmSXSUAonA1cpRU0pNe0mxzTmgYqh5q9MO%2Bjwoqfn6fiYAlCrV16ok2pthUFoahGviJ0OLNZh9xednUfqCBglV0c14brTH7oNtn0gHCj5d0gSStE4M5GPTQNhHd3GUamZXGrFUurw1bkJe5njYgO8Uk721b5wR2%2B0rbanCjst6h2xJ6EQwf91UCWih7HgwlvSAiV7PHc0l8DJpSy5YbcGiT%2F712q5lee5jheAgutIdu04lyyK7j3yLtqZpXAdDz%2FqrdUOK6WUlAsacC4zjqno6y1mkodNrNcGawHjnukF2xaJUMV5SIVweVsaJAVNijebOxQqQTei3mxuSLZs%2F2kc543d%2BFudSBLZCkBBXhPDqDPadmbW22mP3qfAi1NOUamFZMoTK%2B1LzZxGJuNeiGzL%2FozGOtrT%2F2nsbdEpYmuTK7c6wHOxwFo2Jt%2BMP4kebl2n85bd%2BXTDs5iC9bMEyFmI5Lo0Pg9XrBNKIuX%2B5tMFnAWd7xYrIxqfLzLisHBJHCVR8BzCZn7PYBjqkAWt%2FCcBfgqbkssq8FhOuQ%2FDtFn9cSo9L9Wf%2FiV5cSndORyCaAaFF21B7klxb1ah9oKGFqGVHKMsayzzOLNm67vey%2BN9yLMtQNCARSfgay0h35igxUsFpF9YTzvAKAzwhg8OTlrA42r2yszea8HhkXs6ItUSI9pkC5xNPTJEVIDbMCgskTnaTjP6XUV0kT0PyUpo5lmDnnsasadRVKpGkXv6y9ey4&X-Amz-Signature=34dd1a9ec80dc3dbaf1c99fab30f57622effa4ba63118a44023850a5dbf838b7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665GAKN2JA%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T050351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEoaCXVzLXdlc3QtMiJIMEYCIQD4530kdRrGxnMu21gLpYDkH7%2FtMKzQp7kJF0TFS5WfyQIhANWpXVjYkHn%2FxtT%2BycNjsKuf9WG%2BPdlFH6HQRgqsVKdHKv8DCBIQABoMNjM3NDIzMTgzODA1IgwQGWVhSTeefTUNw3Iq3AM2O9xC3gT8ZlNNFG3BWfv%2B4Uw%2BDeEc5bMVhK7Eu3iRGwo7Kgrd7865F%2BnVaqMhllx9%2BNRZo1ypco0wu10jxsKGTSdtySMSbn3IEqgnWtuY28ghSnlp3CzethVmSXSUAonA1cpRU0pNe0mxzTmgYqh5q9MO%2Bjwoqfn6fiYAlCrV16ok2pthUFoahGviJ0OLNZh9xednUfqCBglV0c14brTH7oNtn0gHCj5d0gSStE4M5GPTQNhHd3GUamZXGrFUurw1bkJe5njYgO8Uk721b5wR2%2B0rbanCjst6h2xJ6EQwf91UCWih7HgwlvSAiV7PHc0l8DJpSy5YbcGiT%2F712q5lee5jheAgutIdu04lyyK7j3yLtqZpXAdDz%2FqrdUOK6WUlAsacC4zjqno6y1mkodNrNcGawHjnukF2xaJUMV5SIVweVsaJAVNijebOxQqQTei3mxuSLZs%2F2kc543d%2BFudSBLZCkBBXhPDqDPadmbW22mP3qfAi1NOUamFZMoTK%2B1LzZxGJuNeiGzL%2FozGOtrT%2F2nsbdEpYmuTK7c6wHOxwFo2Jt%2BMP4kebl2n85bd%2BXTDs5iC9bMEyFmI5Lo0Pg9XrBNKIuX%2B5tMFnAWd7xYrIxqfLzLisHBJHCVR8BzCZn7PYBjqkAWt%2FCcBfgqbkssq8FhOuQ%2FDtFn9cSo9L9Wf%2FiV5cSndORyCaAaFF21B7klxb1ah9oKGFqGVHKMsayzzOLNm67vey%2BN9yLMtQNCARSfgay0h35igxUsFpF9YTzvAKAzwhg8OTlrA42r2yszea8HhkXs6ItUSI9pkC5xNPTJEVIDbMCgskTnaTjP6XUV0kT0PyUpo5lmDnnsasadRVKpGkXv6y9ey4&X-Amz-Signature=d66358a34f2ca03310abdd7a013793669265cc2eea3e4db774a3baaac6c98bff&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665GAKN2JA%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T050351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEoaCXVzLXdlc3QtMiJIMEYCIQD4530kdRrGxnMu21gLpYDkH7%2FtMKzQp7kJF0TFS5WfyQIhANWpXVjYkHn%2FxtT%2BycNjsKuf9WG%2BPdlFH6HQRgqsVKdHKv8DCBIQABoMNjM3NDIzMTgzODA1IgwQGWVhSTeefTUNw3Iq3AM2O9xC3gT8ZlNNFG3BWfv%2B4Uw%2BDeEc5bMVhK7Eu3iRGwo7Kgrd7865F%2BnVaqMhllx9%2BNRZo1ypco0wu10jxsKGTSdtySMSbn3IEqgnWtuY28ghSnlp3CzethVmSXSUAonA1cpRU0pNe0mxzTmgYqh5q9MO%2Bjwoqfn6fiYAlCrV16ok2pthUFoahGviJ0OLNZh9xednUfqCBglV0c14brTH7oNtn0gHCj5d0gSStE4M5GPTQNhHd3GUamZXGrFUurw1bkJe5njYgO8Uk721b5wR2%2B0rbanCjst6h2xJ6EQwf91UCWih7HgwlvSAiV7PHc0l8DJpSy5YbcGiT%2F712q5lee5jheAgutIdu04lyyK7j3yLtqZpXAdDz%2FqrdUOK6WUlAsacC4zjqno6y1mkodNrNcGawHjnukF2xaJUMV5SIVweVsaJAVNijebOxQqQTei3mxuSLZs%2F2kc543d%2BFudSBLZCkBBXhPDqDPadmbW22mP3qfAi1NOUamFZMoTK%2B1LzZxGJuNeiGzL%2FozGOtrT%2F2nsbdEpYmuTK7c6wHOxwFo2Jt%2BMP4kebl2n85bd%2BXTDs5iC9bMEyFmI5Lo0Pg9XrBNKIuX%2B5tMFnAWd7xYrIxqfLzLisHBJHCVR8BzCZn7PYBjqkAWt%2FCcBfgqbkssq8FhOuQ%2FDtFn9cSo9L9Wf%2FiV5cSndORyCaAaFF21B7klxb1ah9oKGFqGVHKMsayzzOLNm67vey%2BN9yLMtQNCARSfgay0h35igxUsFpF9YTzvAKAzwhg8OTlrA42r2yszea8HhkXs6ItUSI9pkC5xNPTJEVIDbMCgskTnaTjP6XUV0kT0PyUpo5lmDnnsasadRVKpGkXv6y9ey4&X-Amz-Signature=01243ff49a49dab5fd5355c3970d7826a77b05db75ff35fa36b8c3253b48ee4c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665GAKN2JA%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T050351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEoaCXVzLXdlc3QtMiJIMEYCIQD4530kdRrGxnMu21gLpYDkH7%2FtMKzQp7kJF0TFS5WfyQIhANWpXVjYkHn%2FxtT%2BycNjsKuf9WG%2BPdlFH6HQRgqsVKdHKv8DCBIQABoMNjM3NDIzMTgzODA1IgwQGWVhSTeefTUNw3Iq3AM2O9xC3gT8ZlNNFG3BWfv%2B4Uw%2BDeEc5bMVhK7Eu3iRGwo7Kgrd7865F%2BnVaqMhllx9%2BNRZo1ypco0wu10jxsKGTSdtySMSbn3IEqgnWtuY28ghSnlp3CzethVmSXSUAonA1cpRU0pNe0mxzTmgYqh5q9MO%2Bjwoqfn6fiYAlCrV16ok2pthUFoahGviJ0OLNZh9xednUfqCBglV0c14brTH7oNtn0gHCj5d0gSStE4M5GPTQNhHd3GUamZXGrFUurw1bkJe5njYgO8Uk721b5wR2%2B0rbanCjst6h2xJ6EQwf91UCWih7HgwlvSAiV7PHc0l8DJpSy5YbcGiT%2F712q5lee5jheAgutIdu04lyyK7j3yLtqZpXAdDz%2FqrdUOK6WUlAsacC4zjqno6y1mkodNrNcGawHjnukF2xaJUMV5SIVweVsaJAVNijebOxQqQTei3mxuSLZs%2F2kc543d%2BFudSBLZCkBBXhPDqDPadmbW22mP3qfAi1NOUamFZMoTK%2B1LzZxGJuNeiGzL%2FozGOtrT%2F2nsbdEpYmuTK7c6wHOxwFo2Jt%2BMP4kebl2n85bd%2BXTDs5iC9bMEyFmI5Lo0Pg9XrBNKIuX%2B5tMFnAWd7xYrIxqfLzLisHBJHCVR8BzCZn7PYBjqkAWt%2FCcBfgqbkssq8FhOuQ%2FDtFn9cSo9L9Wf%2FiV5cSndORyCaAaFF21B7klxb1ah9oKGFqGVHKMsayzzOLNm67vey%2BN9yLMtQNCARSfgay0h35igxUsFpF9YTzvAKAzwhg8OTlrA42r2yszea8HhkXs6ItUSI9pkC5xNPTJEVIDbMCgskTnaTjP6XUV0kT0PyUpo5lmDnnsasadRVKpGkXv6y9ey4&X-Amz-Signature=5efde57e60cc82b6a21bf2bd0a8c5f8d88465e10831f4ef09b5724978ed6321c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665GAKN2JA%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T050351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEoaCXVzLXdlc3QtMiJIMEYCIQD4530kdRrGxnMu21gLpYDkH7%2FtMKzQp7kJF0TFS5WfyQIhANWpXVjYkHn%2FxtT%2BycNjsKuf9WG%2BPdlFH6HQRgqsVKdHKv8DCBIQABoMNjM3NDIzMTgzODA1IgwQGWVhSTeefTUNw3Iq3AM2O9xC3gT8ZlNNFG3BWfv%2B4Uw%2BDeEc5bMVhK7Eu3iRGwo7Kgrd7865F%2BnVaqMhllx9%2BNRZo1ypco0wu10jxsKGTSdtySMSbn3IEqgnWtuY28ghSnlp3CzethVmSXSUAonA1cpRU0pNe0mxzTmgYqh5q9MO%2Bjwoqfn6fiYAlCrV16ok2pthUFoahGviJ0OLNZh9xednUfqCBglV0c14brTH7oNtn0gHCj5d0gSStE4M5GPTQNhHd3GUamZXGrFUurw1bkJe5njYgO8Uk721b5wR2%2B0rbanCjst6h2xJ6EQwf91UCWih7HgwlvSAiV7PHc0l8DJpSy5YbcGiT%2F712q5lee5jheAgutIdu04lyyK7j3yLtqZpXAdDz%2FqrdUOK6WUlAsacC4zjqno6y1mkodNrNcGawHjnukF2xaJUMV5SIVweVsaJAVNijebOxQqQTei3mxuSLZs%2F2kc543d%2BFudSBLZCkBBXhPDqDPadmbW22mP3qfAi1NOUamFZMoTK%2B1LzZxGJuNeiGzL%2FozGOtrT%2F2nsbdEpYmuTK7c6wHOxwFo2Jt%2BMP4kebl2n85bd%2BXTDs5iC9bMEyFmI5Lo0Pg9XrBNKIuX%2B5tMFnAWd7xYrIxqfLzLisHBJHCVR8BzCZn7PYBjqkAWt%2FCcBfgqbkssq8FhOuQ%2FDtFn9cSo9L9Wf%2FiV5cSndORyCaAaFF21B7klxb1ah9oKGFqGVHKMsayzzOLNm67vey%2BN9yLMtQNCARSfgay0h35igxUsFpF9YTzvAKAzwhg8OTlrA42r2yszea8HhkXs6ItUSI9pkC5xNPTJEVIDbMCgskTnaTjP6XUV0kT0PyUpo5lmDnnsasadRVKpGkXv6y9ey4&X-Amz-Signature=c6b195477c125fa6359b5d7bf8d56cb8c247db42dacb33eb15b7f2e237241822&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665GAKN2JA%2F20261130%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261130T050351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEoaCXVzLXdlc3QtMiJIMEYCIQD4530kdRrGxnMu21gLpYDkH7%2FtMKzQp7kJF0TFS5WfyQIhANWpXVjYkHn%2FxtT%2BycNjsKuf9WG%2BPdlFH6HQRgqsVKdHKv8DCBIQABoMNjM3NDIzMTgzODA1IgwQGWVhSTeefTUNw3Iq3AM2O9xC3gT8ZlNNFG3BWfv%2B4Uw%2BDeEc5bMVhK7Eu3iRGwo7Kgrd7865F%2BnVaqMhllx9%2BNRZo1ypco0wu10jxsKGTSdtySMSbn3IEqgnWtuY28ghSnlp3CzethVmSXSUAonA1cpRU0pNe0mxzTmgYqh5q9MO%2Bjwoqfn6fiYAlCrV16ok2pthUFoahGviJ0OLNZh9xednUfqCBglV0c14brTH7oNtn0gHCj5d0gSStE4M5GPTQNhHd3GUamZXGrFUurw1bkJe5njYgO8Uk721b5wR2%2B0rbanCjst6h2xJ6EQwf91UCWih7HgwlvSAiV7PHc0l8DJpSy5YbcGiT%2F712q5lee5jheAgutIdu04lyyK7j3yLtqZpXAdDz%2FqrdUOK6WUlAsacC4zjqno6y1mkodNrNcGawHjnukF2xaJUMV5SIVweVsaJAVNijebOxQqQTei3mxuSLZs%2F2kc543d%2BFudSBLZCkBBXhPDqDPadmbW22mP3qfAi1NOUamFZMoTK%2B1LzZxGJuNeiGzL%2FozGOtrT%2F2nsbdEpYmuTK7c6wHOxwFo2Jt%2BMP4kebl2n85bd%2BXTDs5iC9bMEyFmI5Lo0Pg9XrBNKIuX%2B5tMFnAWd7xYrIxqfLzLisHBJHCVR8BzCZn7PYBjqkAWt%2FCcBfgqbkssq8FhOuQ%2FDtFn9cSo9L9Wf%2FiV5cSndORyCaAaFF21B7klxb1ah9oKGFqGVHKMsayzzOLNm67vey%2BN9yLMtQNCARSfgay0h35igxUsFpF9YTzvAKAzwhg8OTlrA42r2yszea8HhkXs6ItUSI9pkC5xNPTJEVIDbMCgskTnaTjP6XUV0kT0PyUpo5lmDnnsasadRVKpGkXv6y9ey4&X-Amz-Signature=3527f1aee55ed2eb9337e34aa0f47d2ad69de711abaf1802ba18577465890d12&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
