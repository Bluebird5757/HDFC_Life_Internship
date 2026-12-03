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
fetched_at: '2026-12-03T22:47:52.849Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RT4ZHZLM%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T224745Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC%2F%2FSQg45MML6a2jqd3r2ae05wchBrnx9kPf0M02ovPcQIhAOxKhvw7Uen0LlFKkn23fzHneWdW8xO%2BVXATgEe7w%2F4RKv8DCG4QABoMNjM3NDIzMTgzODA1IgxVWQySenz9sq1rq%2Bgq3ANiYtjgJ72uFPQYRoWc4K7jS7zmGzy8BZRw27AMzGxWDsaOo9jp5Ve44vhv0IGcVEK5zrv9owhPoVZf9yoz7xin6wu453KUIIgQc1W%2FsGqh2KRsPHqkR69lzGITKLFi6Umw0gPZOc%2FYH%2FvfKgEe7J%2BeVWSOTCRT%2BGCBrh%2BWeuxrRTVcbXFHiT8G2rWVvg2xA8X7qPbxlYdR2udAtfh0lvdxXcHwYKb8tlBF%2BQnRUlf0Z11SQGw2j6%2F9FCSi6w6R7znLb25VU%2FKqJbZyvfQ4dOT1NdtWobT56vcC5Kctl4KBoUVhfbv2alzVMPWy5IAapvnqZRW9GDpzwmZD9fcb2fzIx8TILYmOzfK7Lt3aHoNZFjYCfJofIWAgeWoK5jUzrFka1MYkcDDjr4JHEVkxIxQI%2BsPSuB%2Bee5GHbm%2FqkOU%2BwlD1OVVW6abHdivNEUHw4h0x0ewo2OXSJO7SP20ulY0wkpRESrDUDO8h8tPFQNQH%2BgVrNeg81VhCfebhFaByjovrdyWg8hSbdVopFUXBQslW5axNVD4hBD32qLitbz%2B9CVQ0OKIiRKVdtzBd8cY3%2BrKSEhr7C2o5nKM11T%2BoMxyFC3v6sePSjey9lq9D1MO2b9gB68JL5q8yxDXrrzCKzMfYBjqkATMfpD8ZA97P%2BYeZjzQca0NwpvWKT47trD5Y4jfgTfnVlhEtHt66iiQspcfrr9%2FtuIiZ4LlkEqQn0yiEb0Zc6E5UpdWvUuzXqJxebEfByQrX%2FRUcIkT2FS8m3khCLuVUPVaH96XOFll6R2O1qIDNG8a7I4S%2FrdpcB2IwbpXoba9OS6Fi7hRJvFwMcC4XYo%2FGlCnLae5RmK0BVO4aYPOA9Un%2B798W&X-Amz-Signature=f405fb864b0ab9631c5380b9747bd2ab5313a36b5ca0c224da16f3720bb1f830&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RT4ZHZLM%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T224745Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC%2F%2FSQg45MML6a2jqd3r2ae05wchBrnx9kPf0M02ovPcQIhAOxKhvw7Uen0LlFKkn23fzHneWdW8xO%2BVXATgEe7w%2F4RKv8DCG4QABoMNjM3NDIzMTgzODA1IgxVWQySenz9sq1rq%2Bgq3ANiYtjgJ72uFPQYRoWc4K7jS7zmGzy8BZRw27AMzGxWDsaOo9jp5Ve44vhv0IGcVEK5zrv9owhPoVZf9yoz7xin6wu453KUIIgQc1W%2FsGqh2KRsPHqkR69lzGITKLFi6Umw0gPZOc%2FYH%2FvfKgEe7J%2BeVWSOTCRT%2BGCBrh%2BWeuxrRTVcbXFHiT8G2rWVvg2xA8X7qPbxlYdR2udAtfh0lvdxXcHwYKb8tlBF%2BQnRUlf0Z11SQGw2j6%2F9FCSi6w6R7znLb25VU%2FKqJbZyvfQ4dOT1NdtWobT56vcC5Kctl4KBoUVhfbv2alzVMPWy5IAapvnqZRW9GDpzwmZD9fcb2fzIx8TILYmOzfK7Lt3aHoNZFjYCfJofIWAgeWoK5jUzrFka1MYkcDDjr4JHEVkxIxQI%2BsPSuB%2Bee5GHbm%2FqkOU%2BwlD1OVVW6abHdivNEUHw4h0x0ewo2OXSJO7SP20ulY0wkpRESrDUDO8h8tPFQNQH%2BgVrNeg81VhCfebhFaByjovrdyWg8hSbdVopFUXBQslW5axNVD4hBD32qLitbz%2B9CVQ0OKIiRKVdtzBd8cY3%2BrKSEhr7C2o5nKM11T%2BoMxyFC3v6sePSjey9lq9D1MO2b9gB68JL5q8yxDXrrzCKzMfYBjqkATMfpD8ZA97P%2BYeZjzQca0NwpvWKT47trD5Y4jfgTfnVlhEtHt66iiQspcfrr9%2FtuIiZ4LlkEqQn0yiEb0Zc6E5UpdWvUuzXqJxebEfByQrX%2FRUcIkT2FS8m3khCLuVUPVaH96XOFll6R2O1qIDNG8a7I4S%2FrdpcB2IwbpXoba9OS6Fi7hRJvFwMcC4XYo%2FGlCnLae5RmK0BVO4aYPOA9Un%2B798W&X-Amz-Signature=90a1b10ea5c58ea0dce5ec89684f9d432cedd54f7aae949ff8b0931a3b0018b3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RT4ZHZLM%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T224745Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC%2F%2FSQg45MML6a2jqd3r2ae05wchBrnx9kPf0M02ovPcQIhAOxKhvw7Uen0LlFKkn23fzHneWdW8xO%2BVXATgEe7w%2F4RKv8DCG4QABoMNjM3NDIzMTgzODA1IgxVWQySenz9sq1rq%2Bgq3ANiYtjgJ72uFPQYRoWc4K7jS7zmGzy8BZRw27AMzGxWDsaOo9jp5Ve44vhv0IGcVEK5zrv9owhPoVZf9yoz7xin6wu453KUIIgQc1W%2FsGqh2KRsPHqkR69lzGITKLFi6Umw0gPZOc%2FYH%2FvfKgEe7J%2BeVWSOTCRT%2BGCBrh%2BWeuxrRTVcbXFHiT8G2rWVvg2xA8X7qPbxlYdR2udAtfh0lvdxXcHwYKb8tlBF%2BQnRUlf0Z11SQGw2j6%2F9FCSi6w6R7znLb25VU%2FKqJbZyvfQ4dOT1NdtWobT56vcC5Kctl4KBoUVhfbv2alzVMPWy5IAapvnqZRW9GDpzwmZD9fcb2fzIx8TILYmOzfK7Lt3aHoNZFjYCfJofIWAgeWoK5jUzrFka1MYkcDDjr4JHEVkxIxQI%2BsPSuB%2Bee5GHbm%2FqkOU%2BwlD1OVVW6abHdivNEUHw4h0x0ewo2OXSJO7SP20ulY0wkpRESrDUDO8h8tPFQNQH%2BgVrNeg81VhCfebhFaByjovrdyWg8hSbdVopFUXBQslW5axNVD4hBD32qLitbz%2B9CVQ0OKIiRKVdtzBd8cY3%2BrKSEhr7C2o5nKM11T%2BoMxyFC3v6sePSjey9lq9D1MO2b9gB68JL5q8yxDXrrzCKzMfYBjqkATMfpD8ZA97P%2BYeZjzQca0NwpvWKT47trD5Y4jfgTfnVlhEtHt66iiQspcfrr9%2FtuIiZ4LlkEqQn0yiEb0Zc6E5UpdWvUuzXqJxebEfByQrX%2FRUcIkT2FS8m3khCLuVUPVaH96XOFll6R2O1qIDNG8a7I4S%2FrdpcB2IwbpXoba9OS6Fi7hRJvFwMcC4XYo%2FGlCnLae5RmK0BVO4aYPOA9Un%2B798W&X-Amz-Signature=f6098d5b7a805f01c654d0346ad6e0c2e217c6d25086719af01fd253cb646fd5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RT4ZHZLM%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T224745Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC%2F%2FSQg45MML6a2jqd3r2ae05wchBrnx9kPf0M02ovPcQIhAOxKhvw7Uen0LlFKkn23fzHneWdW8xO%2BVXATgEe7w%2F4RKv8DCG4QABoMNjM3NDIzMTgzODA1IgxVWQySenz9sq1rq%2Bgq3ANiYtjgJ72uFPQYRoWc4K7jS7zmGzy8BZRw27AMzGxWDsaOo9jp5Ve44vhv0IGcVEK5zrv9owhPoVZf9yoz7xin6wu453KUIIgQc1W%2FsGqh2KRsPHqkR69lzGITKLFi6Umw0gPZOc%2FYH%2FvfKgEe7J%2BeVWSOTCRT%2BGCBrh%2BWeuxrRTVcbXFHiT8G2rWVvg2xA8X7qPbxlYdR2udAtfh0lvdxXcHwYKb8tlBF%2BQnRUlf0Z11SQGw2j6%2F9FCSi6w6R7znLb25VU%2FKqJbZyvfQ4dOT1NdtWobT56vcC5Kctl4KBoUVhfbv2alzVMPWy5IAapvnqZRW9GDpzwmZD9fcb2fzIx8TILYmOzfK7Lt3aHoNZFjYCfJofIWAgeWoK5jUzrFka1MYkcDDjr4JHEVkxIxQI%2BsPSuB%2Bee5GHbm%2FqkOU%2BwlD1OVVW6abHdivNEUHw4h0x0ewo2OXSJO7SP20ulY0wkpRESrDUDO8h8tPFQNQH%2BgVrNeg81VhCfebhFaByjovrdyWg8hSbdVopFUXBQslW5axNVD4hBD32qLitbz%2B9CVQ0OKIiRKVdtzBd8cY3%2BrKSEhr7C2o5nKM11T%2BoMxyFC3v6sePSjey9lq9D1MO2b9gB68JL5q8yxDXrrzCKzMfYBjqkATMfpD8ZA97P%2BYeZjzQca0NwpvWKT47trD5Y4jfgTfnVlhEtHt66iiQspcfrr9%2FtuIiZ4LlkEqQn0yiEb0Zc6E5UpdWvUuzXqJxebEfByQrX%2FRUcIkT2FS8m3khCLuVUPVaH96XOFll6R2O1qIDNG8a7I4S%2FrdpcB2IwbpXoba9OS6Fi7hRJvFwMcC4XYo%2FGlCnLae5RmK0BVO4aYPOA9Un%2B798W&X-Amz-Signature=212b0cbabfab87845f4e1284924b360d0a51236b4452a4f532d88dcbc1498c4d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RT4ZHZLM%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T224745Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC%2F%2FSQg45MML6a2jqd3r2ae05wchBrnx9kPf0M02ovPcQIhAOxKhvw7Uen0LlFKkn23fzHneWdW8xO%2BVXATgEe7w%2F4RKv8DCG4QABoMNjM3NDIzMTgzODA1IgxVWQySenz9sq1rq%2Bgq3ANiYtjgJ72uFPQYRoWc4K7jS7zmGzy8BZRw27AMzGxWDsaOo9jp5Ve44vhv0IGcVEK5zrv9owhPoVZf9yoz7xin6wu453KUIIgQc1W%2FsGqh2KRsPHqkR69lzGITKLFi6Umw0gPZOc%2FYH%2FvfKgEe7J%2BeVWSOTCRT%2BGCBrh%2BWeuxrRTVcbXFHiT8G2rWVvg2xA8X7qPbxlYdR2udAtfh0lvdxXcHwYKb8tlBF%2BQnRUlf0Z11SQGw2j6%2F9FCSi6w6R7znLb25VU%2FKqJbZyvfQ4dOT1NdtWobT56vcC5Kctl4KBoUVhfbv2alzVMPWy5IAapvnqZRW9GDpzwmZD9fcb2fzIx8TILYmOzfK7Lt3aHoNZFjYCfJofIWAgeWoK5jUzrFka1MYkcDDjr4JHEVkxIxQI%2BsPSuB%2Bee5GHbm%2FqkOU%2BwlD1OVVW6abHdivNEUHw4h0x0ewo2OXSJO7SP20ulY0wkpRESrDUDO8h8tPFQNQH%2BgVrNeg81VhCfebhFaByjovrdyWg8hSbdVopFUXBQslW5axNVD4hBD32qLitbz%2B9CVQ0OKIiRKVdtzBd8cY3%2BrKSEhr7C2o5nKM11T%2BoMxyFC3v6sePSjey9lq9D1MO2b9gB68JL5q8yxDXrrzCKzMfYBjqkATMfpD8ZA97P%2BYeZjzQca0NwpvWKT47trD5Y4jfgTfnVlhEtHt66iiQspcfrr9%2FtuIiZ4LlkEqQn0yiEb0Zc6E5UpdWvUuzXqJxebEfByQrX%2FRUcIkT2FS8m3khCLuVUPVaH96XOFll6R2O1qIDNG8a7I4S%2FrdpcB2IwbpXoba9OS6Fi7hRJvFwMcC4XYo%2FGlCnLae5RmK0BVO4aYPOA9Un%2B798W&X-Amz-Signature=0a1488d33aea4053e4f2636c2e38edcc0f019559d8a42ae47dcad42351ffff71&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RT4ZHZLM%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T224745Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC%2F%2FSQg45MML6a2jqd3r2ae05wchBrnx9kPf0M02ovPcQIhAOxKhvw7Uen0LlFKkn23fzHneWdW8xO%2BVXATgEe7w%2F4RKv8DCG4QABoMNjM3NDIzMTgzODA1IgxVWQySenz9sq1rq%2Bgq3ANiYtjgJ72uFPQYRoWc4K7jS7zmGzy8BZRw27AMzGxWDsaOo9jp5Ve44vhv0IGcVEK5zrv9owhPoVZf9yoz7xin6wu453KUIIgQc1W%2FsGqh2KRsPHqkR69lzGITKLFi6Umw0gPZOc%2FYH%2FvfKgEe7J%2BeVWSOTCRT%2BGCBrh%2BWeuxrRTVcbXFHiT8G2rWVvg2xA8X7qPbxlYdR2udAtfh0lvdxXcHwYKb8tlBF%2BQnRUlf0Z11SQGw2j6%2F9FCSi6w6R7znLb25VU%2FKqJbZyvfQ4dOT1NdtWobT56vcC5Kctl4KBoUVhfbv2alzVMPWy5IAapvnqZRW9GDpzwmZD9fcb2fzIx8TILYmOzfK7Lt3aHoNZFjYCfJofIWAgeWoK5jUzrFka1MYkcDDjr4JHEVkxIxQI%2BsPSuB%2Bee5GHbm%2FqkOU%2BwlD1OVVW6abHdivNEUHw4h0x0ewo2OXSJO7SP20ulY0wkpRESrDUDO8h8tPFQNQH%2BgVrNeg81VhCfebhFaByjovrdyWg8hSbdVopFUXBQslW5axNVD4hBD32qLitbz%2B9CVQ0OKIiRKVdtzBd8cY3%2BrKSEhr7C2o5nKM11T%2BoMxyFC3v6sePSjey9lq9D1MO2b9gB68JL5q8yxDXrrzCKzMfYBjqkATMfpD8ZA97P%2BYeZjzQca0NwpvWKT47trD5Y4jfgTfnVlhEtHt66iiQspcfrr9%2FtuIiZ4LlkEqQn0yiEb0Zc6E5UpdWvUuzXqJxebEfByQrX%2FRUcIkT2FS8m3khCLuVUPVaH96XOFll6R2O1qIDNG8a7I4S%2FrdpcB2IwbpXoba9OS6Fi7hRJvFwMcC4XYo%2FGlCnLae5RmK0BVO4aYPOA9Un%2B798W&X-Amz-Signature=3ee702cab16b70fdb7b30de1f778f0c3f70502c301f83104c8ba9843482e86ca&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RT4ZHZLM%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T224745Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC%2F%2FSQg45MML6a2jqd3r2ae05wchBrnx9kPf0M02ovPcQIhAOxKhvw7Uen0LlFKkn23fzHneWdW8xO%2BVXATgEe7w%2F4RKv8DCG4QABoMNjM3NDIzMTgzODA1IgxVWQySenz9sq1rq%2Bgq3ANiYtjgJ72uFPQYRoWc4K7jS7zmGzy8BZRw27AMzGxWDsaOo9jp5Ve44vhv0IGcVEK5zrv9owhPoVZf9yoz7xin6wu453KUIIgQc1W%2FsGqh2KRsPHqkR69lzGITKLFi6Umw0gPZOc%2FYH%2FvfKgEe7J%2BeVWSOTCRT%2BGCBrh%2BWeuxrRTVcbXFHiT8G2rWVvg2xA8X7qPbxlYdR2udAtfh0lvdxXcHwYKb8tlBF%2BQnRUlf0Z11SQGw2j6%2F9FCSi6w6R7znLb25VU%2FKqJbZyvfQ4dOT1NdtWobT56vcC5Kctl4KBoUVhfbv2alzVMPWy5IAapvnqZRW9GDpzwmZD9fcb2fzIx8TILYmOzfK7Lt3aHoNZFjYCfJofIWAgeWoK5jUzrFka1MYkcDDjr4JHEVkxIxQI%2BsPSuB%2Bee5GHbm%2FqkOU%2BwlD1OVVW6abHdivNEUHw4h0x0ewo2OXSJO7SP20ulY0wkpRESrDUDO8h8tPFQNQH%2BgVrNeg81VhCfebhFaByjovrdyWg8hSbdVopFUXBQslW5axNVD4hBD32qLitbz%2B9CVQ0OKIiRKVdtzBd8cY3%2BrKSEhr7C2o5nKM11T%2BoMxyFC3v6sePSjey9lq9D1MO2b9gB68JL5q8yxDXrrzCKzMfYBjqkATMfpD8ZA97P%2BYeZjzQca0NwpvWKT47trD5Y4jfgTfnVlhEtHt66iiQspcfrr9%2FtuIiZ4LlkEqQn0yiEb0Zc6E5UpdWvUuzXqJxebEfByQrX%2FRUcIkT2FS8m3khCLuVUPVaH96XOFll6R2O1qIDNG8a7I4S%2FrdpcB2IwbpXoba9OS6Fi7hRJvFwMcC4XYo%2FGlCnLae5RmK0BVO4aYPOA9Un%2B798W&X-Amz-Signature=58e344393d24afb025fbf37b98142fe008d62fefae3ef59b009f98481ddbe99e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RT4ZHZLM%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T224745Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC%2F%2FSQg45MML6a2jqd3r2ae05wchBrnx9kPf0M02ovPcQIhAOxKhvw7Uen0LlFKkn23fzHneWdW8xO%2BVXATgEe7w%2F4RKv8DCG4QABoMNjM3NDIzMTgzODA1IgxVWQySenz9sq1rq%2Bgq3ANiYtjgJ72uFPQYRoWc4K7jS7zmGzy8BZRw27AMzGxWDsaOo9jp5Ve44vhv0IGcVEK5zrv9owhPoVZf9yoz7xin6wu453KUIIgQc1W%2FsGqh2KRsPHqkR69lzGITKLFi6Umw0gPZOc%2FYH%2FvfKgEe7J%2BeVWSOTCRT%2BGCBrh%2BWeuxrRTVcbXFHiT8G2rWVvg2xA8X7qPbxlYdR2udAtfh0lvdxXcHwYKb8tlBF%2BQnRUlf0Z11SQGw2j6%2F9FCSi6w6R7znLb25VU%2FKqJbZyvfQ4dOT1NdtWobT56vcC5Kctl4KBoUVhfbv2alzVMPWy5IAapvnqZRW9GDpzwmZD9fcb2fzIx8TILYmOzfK7Lt3aHoNZFjYCfJofIWAgeWoK5jUzrFka1MYkcDDjr4JHEVkxIxQI%2BsPSuB%2Bee5GHbm%2FqkOU%2BwlD1OVVW6abHdivNEUHw4h0x0ewo2OXSJO7SP20ulY0wkpRESrDUDO8h8tPFQNQH%2BgVrNeg81VhCfebhFaByjovrdyWg8hSbdVopFUXBQslW5axNVD4hBD32qLitbz%2B9CVQ0OKIiRKVdtzBd8cY3%2BrKSEhr7C2o5nKM11T%2BoMxyFC3v6sePSjey9lq9D1MO2b9gB68JL5q8yxDXrrzCKzMfYBjqkATMfpD8ZA97P%2BYeZjzQca0NwpvWKT47trD5Y4jfgTfnVlhEtHt66iiQspcfrr9%2FtuIiZ4LlkEqQn0yiEb0Zc6E5UpdWvUuzXqJxebEfByQrX%2FRUcIkT2FS8m3khCLuVUPVaH96XOFll6R2O1qIDNG8a7I4S%2FrdpcB2IwbpXoba9OS6Fi7hRJvFwMcC4XYo%2FGlCnLae5RmK0BVO4aYPOA9Un%2B798W&X-Amz-Signature=eebe17ba931f90fb5fd058056fb1d9719f979537042947b72e9c6438cb3aad0e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RT4ZHZLM%2F20261203%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261203T224745Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKb%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC%2F%2FSQg45MML6a2jqd3r2ae05wchBrnx9kPf0M02ovPcQIhAOxKhvw7Uen0LlFKkn23fzHneWdW8xO%2BVXATgEe7w%2F4RKv8DCG4QABoMNjM3NDIzMTgzODA1IgxVWQySenz9sq1rq%2Bgq3ANiYtjgJ72uFPQYRoWc4K7jS7zmGzy8BZRw27AMzGxWDsaOo9jp5Ve44vhv0IGcVEK5zrv9owhPoVZf9yoz7xin6wu453KUIIgQc1W%2FsGqh2KRsPHqkR69lzGITKLFi6Umw0gPZOc%2FYH%2FvfKgEe7J%2BeVWSOTCRT%2BGCBrh%2BWeuxrRTVcbXFHiT8G2rWVvg2xA8X7qPbxlYdR2udAtfh0lvdxXcHwYKb8tlBF%2BQnRUlf0Z11SQGw2j6%2F9FCSi6w6R7znLb25VU%2FKqJbZyvfQ4dOT1NdtWobT56vcC5Kctl4KBoUVhfbv2alzVMPWy5IAapvnqZRW9GDpzwmZD9fcb2fzIx8TILYmOzfK7Lt3aHoNZFjYCfJofIWAgeWoK5jUzrFka1MYkcDDjr4JHEVkxIxQI%2BsPSuB%2Bee5GHbm%2FqkOU%2BwlD1OVVW6abHdivNEUHw4h0x0ewo2OXSJO7SP20ulY0wkpRESrDUDO8h8tPFQNQH%2BgVrNeg81VhCfebhFaByjovrdyWg8hSbdVopFUXBQslW5axNVD4hBD32qLitbz%2B9CVQ0OKIiRKVdtzBd8cY3%2BrKSEhr7C2o5nKM11T%2BoMxyFC3v6sePSjey9lq9D1MO2b9gB68JL5q8yxDXrrzCKzMfYBjqkATMfpD8ZA97P%2BYeZjzQca0NwpvWKT47trD5Y4jfgTfnVlhEtHt66iiQspcfrr9%2FtuIiZ4LlkEqQn0yiEb0Zc6E5UpdWvUuzXqJxebEfByQrX%2FRUcIkT2FS8m3khCLuVUPVaH96XOFll6R2O1qIDNG8a7I4S%2FrdpcB2IwbpXoba9OS6Fi7hRJvFwMcC4XYo%2FGlCnLae5RmK0BVO4aYPOA9Un%2B798W&X-Amz-Signature=6e3c001803e40893f1e0d9eaac0311a6b5ac6653999b122930aa8a9199de1f43&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
