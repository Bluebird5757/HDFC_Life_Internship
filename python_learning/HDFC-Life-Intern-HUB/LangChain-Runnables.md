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
fetched_at: '2026-12-13T10:45:33.245Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667CQUK7NH%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T104528Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBzfq8HhFoMb4FjUNVUO%2BKVsN8pPj7iJOe1hCr3BufS7AiEAuL7Xnlnu%2FHiCSy8jPLr%2FTon8t%2F5oU54M3KiwYkwEg2sq%2FwMITxAAGgw2Mzc0MjMxODM4MDUiDLghVRPn23xWyWbYWircA2yaI%2BGBaYtHJbw3Z4tKFQknSa%2FHlOcGs29ocTi34pnm%2BYVhZcOPVHWJe%2FxxnupL3lLFTAxFu3pLVQN2Pa9uXlwueTm%2BO8q1MRf5Iye2fg7xnyIWQSeIpETuujy8kW5ARiMSczDNkQSoXOpx0zJTxUeh2JFfnOw831rVewJZ80p4yZYtZGhOO12BC0pg%2BVOqrokhPWC0Fkn7COtVOemda0PfS66Dy%2BfifrzDBTmVTiAn9HN5ol3pYQT3Q4JuDM0XS%2BH9RkhCbxvKpUCq790VYqGOVLAwFHlN1xSHT2PytnT8PwxsRGDmbmhEn76hu%2BL13TEJp3Qdr9GeRE25rdfAXstpIxtQLsrfidK2%2FA9NOfAL11EIOfGDTZ5SED0eZLRKk%2Fag0oN2EwmI%2BQxC1AMIlDG6kW0pdXb8erilntwEQ0pG7u63oYwppxSvlk2UIVhu1VPfKjWEo4MLOu6bmSDDNCee26E6n8B93UD6%2BWfiqeCj6484UA9WpYGH54Iu9V3RH6JnGR3gNf2Q7DAHSyC1q2zYgFF8FQt16aSxVT920d7Cg6RZQ6Mw%2Bhfq5FKwJldu8D5bcFwat33FF1HoTqIUUfqSckykBIE1b0P0QnR7W9Sv6RloXANo6uGvVftUMN%2BC%2BdgGOqUB6XEdAYP7VKx0Am5TiL8pdDQI3VOhHfzQfOm4VqDw78N3pjZsKJxCUOCGrGnhbvOBDJ0Hqo3ibOOXwftD60wUBmKhJZQvqf2t8W6MpdYOZyeZlWZFy1lF6uPe2NmxvFLC9eQCpNAKCZ6RO%2ByaS%2Bf5yyGRRccty8QXTjEtqnEm8xN8OK%2BWRWqUPkvOAcQMZcMkGxvhSmgmCUcRA1gJBxhiUWNpJ2JT&X-Amz-Signature=a47b8cf6c4890b82044c68732bd10a973eb5e94b13ceaafc9dd9b19ed3a0cb26&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d42e0d82e9802fda&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667CQUK7NH%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T104528Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBzfq8HhFoMb4FjUNVUO%2BKVsN8pPj7iJOe1hCr3BufS7AiEAuL7Xnlnu%2FHiCSy8jPLr%2FTon8t%2F5oU54M3KiwYkwEg2sq%2FwMITxAAGgw2Mzc0MjMxODM4MDUiDLghVRPn23xWyWbYWircA2yaI%2BGBaYtHJbw3Z4tKFQknSa%2FHlOcGs29ocTi34pnm%2BYVhZcOPVHWJe%2FxxnupL3lLFTAxFu3pLVQN2Pa9uXlwueTm%2BO8q1MRf5Iye2fg7xnyIWQSeIpETuujy8kW5ARiMSczDNkQSoXOpx0zJTxUeh2JFfnOw831rVewJZ80p4yZYtZGhOO12BC0pg%2BVOqrokhPWC0Fkn7COtVOemda0PfS66Dy%2BfifrzDBTmVTiAn9HN5ol3pYQT3Q4JuDM0XS%2BH9RkhCbxvKpUCq790VYqGOVLAwFHlN1xSHT2PytnT8PwxsRGDmbmhEn76hu%2BL13TEJp3Qdr9GeRE25rdfAXstpIxtQLsrfidK2%2FA9NOfAL11EIOfGDTZ5SED0eZLRKk%2Fag0oN2EwmI%2BQxC1AMIlDG6kW0pdXb8erilntwEQ0pG7u63oYwppxSvlk2UIVhu1VPfKjWEo4MLOu6bmSDDNCee26E6n8B93UD6%2BWfiqeCj6484UA9WpYGH54Iu9V3RH6JnGR3gNf2Q7DAHSyC1q2zYgFF8FQt16aSxVT920d7Cg6RZQ6Mw%2Bhfq5FKwJldu8D5bcFwat33FF1HoTqIUUfqSckykBIE1b0P0QnR7W9Sv6RloXANo6uGvVftUMN%2BC%2BdgGOqUB6XEdAYP7VKx0Am5TiL8pdDQI3VOhHfzQfOm4VqDw78N3pjZsKJxCUOCGrGnhbvOBDJ0Hqo3ibOOXwftD60wUBmKhJZQvqf2t8W6MpdYOZyeZlWZFy1lF6uPe2NmxvFLC9eQCpNAKCZ6RO%2ByaS%2Bf5yyGRRccty8QXTjEtqnEm8xN8OK%2BWRWqUPkvOAcQMZcMkGxvhSmgmCUcRA1gJBxhiUWNpJ2JT&X-Amz-Signature=867320dbb9129a2151a1bda0ecf2eb505a9a0793a8552cd5ccafe1b6d5926181&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=21fb98e9518fd619&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667CQUK7NH%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T104528Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBzfq8HhFoMb4FjUNVUO%2BKVsN8pPj7iJOe1hCr3BufS7AiEAuL7Xnlnu%2FHiCSy8jPLr%2FTon8t%2F5oU54M3KiwYkwEg2sq%2FwMITxAAGgw2Mzc0MjMxODM4MDUiDLghVRPn23xWyWbYWircA2yaI%2BGBaYtHJbw3Z4tKFQknSa%2FHlOcGs29ocTi34pnm%2BYVhZcOPVHWJe%2FxxnupL3lLFTAxFu3pLVQN2Pa9uXlwueTm%2BO8q1MRf5Iye2fg7xnyIWQSeIpETuujy8kW5ARiMSczDNkQSoXOpx0zJTxUeh2JFfnOw831rVewJZ80p4yZYtZGhOO12BC0pg%2BVOqrokhPWC0Fkn7COtVOemda0PfS66Dy%2BfifrzDBTmVTiAn9HN5ol3pYQT3Q4JuDM0XS%2BH9RkhCbxvKpUCq790VYqGOVLAwFHlN1xSHT2PytnT8PwxsRGDmbmhEn76hu%2BL13TEJp3Qdr9GeRE25rdfAXstpIxtQLsrfidK2%2FA9NOfAL11EIOfGDTZ5SED0eZLRKk%2Fag0oN2EwmI%2BQxC1AMIlDG6kW0pdXb8erilntwEQ0pG7u63oYwppxSvlk2UIVhu1VPfKjWEo4MLOu6bmSDDNCee26E6n8B93UD6%2BWfiqeCj6484UA9WpYGH54Iu9V3RH6JnGR3gNf2Q7DAHSyC1q2zYgFF8FQt16aSxVT920d7Cg6RZQ6Mw%2Bhfq5FKwJldu8D5bcFwat33FF1HoTqIUUfqSckykBIE1b0P0QnR7W9Sv6RloXANo6uGvVftUMN%2BC%2BdgGOqUB6XEdAYP7VKx0Am5TiL8pdDQI3VOhHfzQfOm4VqDw78N3pjZsKJxCUOCGrGnhbvOBDJ0Hqo3ibOOXwftD60wUBmKhJZQvqf2t8W6MpdYOZyeZlWZFy1lF6uPe2NmxvFLC9eQCpNAKCZ6RO%2ByaS%2Bf5yyGRRccty8QXTjEtqnEm8xN8OK%2BWRWqUPkvOAcQMZcMkGxvhSmgmCUcRA1gJBxhiUWNpJ2JT&X-Amz-Signature=4def01667d8006215510ee3af9800c965636f3d68d155a205eebad50c3e3a49b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ab169ede981d1cab&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667CQUK7NH%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T104528Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBzfq8HhFoMb4FjUNVUO%2BKVsN8pPj7iJOe1hCr3BufS7AiEAuL7Xnlnu%2FHiCSy8jPLr%2FTon8t%2F5oU54M3KiwYkwEg2sq%2FwMITxAAGgw2Mzc0MjMxODM4MDUiDLghVRPn23xWyWbYWircA2yaI%2BGBaYtHJbw3Z4tKFQknSa%2FHlOcGs29ocTi34pnm%2BYVhZcOPVHWJe%2FxxnupL3lLFTAxFu3pLVQN2Pa9uXlwueTm%2BO8q1MRf5Iye2fg7xnyIWQSeIpETuujy8kW5ARiMSczDNkQSoXOpx0zJTxUeh2JFfnOw831rVewJZ80p4yZYtZGhOO12BC0pg%2BVOqrokhPWC0Fkn7COtVOemda0PfS66Dy%2BfifrzDBTmVTiAn9HN5ol3pYQT3Q4JuDM0XS%2BH9RkhCbxvKpUCq790VYqGOVLAwFHlN1xSHT2PytnT8PwxsRGDmbmhEn76hu%2BL13TEJp3Qdr9GeRE25rdfAXstpIxtQLsrfidK2%2FA9NOfAL11EIOfGDTZ5SED0eZLRKk%2Fag0oN2EwmI%2BQxC1AMIlDG6kW0pdXb8erilntwEQ0pG7u63oYwppxSvlk2UIVhu1VPfKjWEo4MLOu6bmSDDNCee26E6n8B93UD6%2BWfiqeCj6484UA9WpYGH54Iu9V3RH6JnGR3gNf2Q7DAHSyC1q2zYgFF8FQt16aSxVT920d7Cg6RZQ6Mw%2Bhfq5FKwJldu8D5bcFwat33FF1HoTqIUUfqSckykBIE1b0P0QnR7W9Sv6RloXANo6uGvVftUMN%2BC%2BdgGOqUB6XEdAYP7VKx0Am5TiL8pdDQI3VOhHfzQfOm4VqDw78N3pjZsKJxCUOCGrGnhbvOBDJ0Hqo3ibOOXwftD60wUBmKhJZQvqf2t8W6MpdYOZyeZlWZFy1lF6uPe2NmxvFLC9eQCpNAKCZ6RO%2ByaS%2Bf5yyGRRccty8QXTjEtqnEm8xN8OK%2BWRWqUPkvOAcQMZcMkGxvhSmgmCUcRA1gJBxhiUWNpJ2JT&X-Amz-Signature=e10d129886ad5ac18942f2b6fbaa5438868fca742d563886b1f4bb6d08160607&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=efc4fd236c241cd3&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667CQUK7NH%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T104528Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBzfq8HhFoMb4FjUNVUO%2BKVsN8pPj7iJOe1hCr3BufS7AiEAuL7Xnlnu%2FHiCSy8jPLr%2FTon8t%2F5oU54M3KiwYkwEg2sq%2FwMITxAAGgw2Mzc0MjMxODM4MDUiDLghVRPn23xWyWbYWircA2yaI%2BGBaYtHJbw3Z4tKFQknSa%2FHlOcGs29ocTi34pnm%2BYVhZcOPVHWJe%2FxxnupL3lLFTAxFu3pLVQN2Pa9uXlwueTm%2BO8q1MRf5Iye2fg7xnyIWQSeIpETuujy8kW5ARiMSczDNkQSoXOpx0zJTxUeh2JFfnOw831rVewJZ80p4yZYtZGhOO12BC0pg%2BVOqrokhPWC0Fkn7COtVOemda0PfS66Dy%2BfifrzDBTmVTiAn9HN5ol3pYQT3Q4JuDM0XS%2BH9RkhCbxvKpUCq790VYqGOVLAwFHlN1xSHT2PytnT8PwxsRGDmbmhEn76hu%2BL13TEJp3Qdr9GeRE25rdfAXstpIxtQLsrfidK2%2FA9NOfAL11EIOfGDTZ5SED0eZLRKk%2Fag0oN2EwmI%2BQxC1AMIlDG6kW0pdXb8erilntwEQ0pG7u63oYwppxSvlk2UIVhu1VPfKjWEo4MLOu6bmSDDNCee26E6n8B93UD6%2BWfiqeCj6484UA9WpYGH54Iu9V3RH6JnGR3gNf2Q7DAHSyC1q2zYgFF8FQt16aSxVT920d7Cg6RZQ6Mw%2Bhfq5FKwJldu8D5bcFwat33FF1HoTqIUUfqSckykBIE1b0P0QnR7W9Sv6RloXANo6uGvVftUMN%2BC%2BdgGOqUB6XEdAYP7VKx0Am5TiL8pdDQI3VOhHfzQfOm4VqDw78N3pjZsKJxCUOCGrGnhbvOBDJ0Hqo3ibOOXwftD60wUBmKhJZQvqf2t8W6MpdYOZyeZlWZFy1lF6uPe2NmxvFLC9eQCpNAKCZ6RO%2ByaS%2Bf5yyGRRccty8QXTjEtqnEm8xN8OK%2BWRWqUPkvOAcQMZcMkGxvhSmgmCUcRA1gJBxhiUWNpJ2JT&X-Amz-Signature=4c2e31e29aef83d488710db95a19decda8aeff78cef226d7dd0b52b4ca0dd289&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=97f513c68c961349&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667CQUK7NH%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T104528Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBzfq8HhFoMb4FjUNVUO%2BKVsN8pPj7iJOe1hCr3BufS7AiEAuL7Xnlnu%2FHiCSy8jPLr%2FTon8t%2F5oU54M3KiwYkwEg2sq%2FwMITxAAGgw2Mzc0MjMxODM4MDUiDLghVRPn23xWyWbYWircA2yaI%2BGBaYtHJbw3Z4tKFQknSa%2FHlOcGs29ocTi34pnm%2BYVhZcOPVHWJe%2FxxnupL3lLFTAxFu3pLVQN2Pa9uXlwueTm%2BO8q1MRf5Iye2fg7xnyIWQSeIpETuujy8kW5ARiMSczDNkQSoXOpx0zJTxUeh2JFfnOw831rVewJZ80p4yZYtZGhOO12BC0pg%2BVOqrokhPWC0Fkn7COtVOemda0PfS66Dy%2BfifrzDBTmVTiAn9HN5ol3pYQT3Q4JuDM0XS%2BH9RkhCbxvKpUCq790VYqGOVLAwFHlN1xSHT2PytnT8PwxsRGDmbmhEn76hu%2BL13TEJp3Qdr9GeRE25rdfAXstpIxtQLsrfidK2%2FA9NOfAL11EIOfGDTZ5SED0eZLRKk%2Fag0oN2EwmI%2BQxC1AMIlDG6kW0pdXb8erilntwEQ0pG7u63oYwppxSvlk2UIVhu1VPfKjWEo4MLOu6bmSDDNCee26E6n8B93UD6%2BWfiqeCj6484UA9WpYGH54Iu9V3RH6JnGR3gNf2Q7DAHSyC1q2zYgFF8FQt16aSxVT920d7Cg6RZQ6Mw%2Bhfq5FKwJldu8D5bcFwat33FF1HoTqIUUfqSckykBIE1b0P0QnR7W9Sv6RloXANo6uGvVftUMN%2BC%2BdgGOqUB6XEdAYP7VKx0Am5TiL8pdDQI3VOhHfzQfOm4VqDw78N3pjZsKJxCUOCGrGnhbvOBDJ0Hqo3ibOOXwftD60wUBmKhJZQvqf2t8W6MpdYOZyeZlWZFy1lF6uPe2NmxvFLC9eQCpNAKCZ6RO%2ByaS%2Bf5yyGRRccty8QXTjEtqnEm8xN8OK%2BWRWqUPkvOAcQMZcMkGxvhSmgmCUcRA1gJBxhiUWNpJ2JT&X-Amz-Signature=6582f0e24b5eb48fac0ae42d01ff0100612758edd79d4fcd1d2e488e6b961399&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a7320859b9158b2c&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667CQUK7NH%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T104528Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBzfq8HhFoMb4FjUNVUO%2BKVsN8pPj7iJOe1hCr3BufS7AiEAuL7Xnlnu%2FHiCSy8jPLr%2FTon8t%2F5oU54M3KiwYkwEg2sq%2FwMITxAAGgw2Mzc0MjMxODM4MDUiDLghVRPn23xWyWbYWircA2yaI%2BGBaYtHJbw3Z4tKFQknSa%2FHlOcGs29ocTi34pnm%2BYVhZcOPVHWJe%2FxxnupL3lLFTAxFu3pLVQN2Pa9uXlwueTm%2BO8q1MRf5Iye2fg7xnyIWQSeIpETuujy8kW5ARiMSczDNkQSoXOpx0zJTxUeh2JFfnOw831rVewJZ80p4yZYtZGhOO12BC0pg%2BVOqrokhPWC0Fkn7COtVOemda0PfS66Dy%2BfifrzDBTmVTiAn9HN5ol3pYQT3Q4JuDM0XS%2BH9RkhCbxvKpUCq790VYqGOVLAwFHlN1xSHT2PytnT8PwxsRGDmbmhEn76hu%2BL13TEJp3Qdr9GeRE25rdfAXstpIxtQLsrfidK2%2FA9NOfAL11EIOfGDTZ5SED0eZLRKk%2Fag0oN2EwmI%2BQxC1AMIlDG6kW0pdXb8erilntwEQ0pG7u63oYwppxSvlk2UIVhu1VPfKjWEo4MLOu6bmSDDNCee26E6n8B93UD6%2BWfiqeCj6484UA9WpYGH54Iu9V3RH6JnGR3gNf2Q7DAHSyC1q2zYgFF8FQt16aSxVT920d7Cg6RZQ6Mw%2Bhfq5FKwJldu8D5bcFwat33FF1HoTqIUUfqSckykBIE1b0P0QnR7W9Sv6RloXANo6uGvVftUMN%2BC%2BdgGOqUB6XEdAYP7VKx0Am5TiL8pdDQI3VOhHfzQfOm4VqDw78N3pjZsKJxCUOCGrGnhbvOBDJ0Hqo3ibOOXwftD60wUBmKhJZQvqf2t8W6MpdYOZyeZlWZFy1lF6uPe2NmxvFLC9eQCpNAKCZ6RO%2ByaS%2Bf5yyGRRccty8QXTjEtqnEm8xN8OK%2BWRWqUPkvOAcQMZcMkGxvhSmgmCUcRA1gJBxhiUWNpJ2JT&X-Amz-Signature=26da5df1cba4b0ae6280dd1d4c86c4e0ddd50aba45d5858a7e4f9af1ccd9fbb5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a3b2aa9e17fdd011&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667CQUK7NH%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T104528Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBzfq8HhFoMb4FjUNVUO%2BKVsN8pPj7iJOe1hCr3BufS7AiEAuL7Xnlnu%2FHiCSy8jPLr%2FTon8t%2F5oU54M3KiwYkwEg2sq%2FwMITxAAGgw2Mzc0MjMxODM4MDUiDLghVRPn23xWyWbYWircA2yaI%2BGBaYtHJbw3Z4tKFQknSa%2FHlOcGs29ocTi34pnm%2BYVhZcOPVHWJe%2FxxnupL3lLFTAxFu3pLVQN2Pa9uXlwueTm%2BO8q1MRf5Iye2fg7xnyIWQSeIpETuujy8kW5ARiMSczDNkQSoXOpx0zJTxUeh2JFfnOw831rVewJZ80p4yZYtZGhOO12BC0pg%2BVOqrokhPWC0Fkn7COtVOemda0PfS66Dy%2BfifrzDBTmVTiAn9HN5ol3pYQT3Q4JuDM0XS%2BH9RkhCbxvKpUCq790VYqGOVLAwFHlN1xSHT2PytnT8PwxsRGDmbmhEn76hu%2BL13TEJp3Qdr9GeRE25rdfAXstpIxtQLsrfidK2%2FA9NOfAL11EIOfGDTZ5SED0eZLRKk%2Fag0oN2EwmI%2BQxC1AMIlDG6kW0pdXb8erilntwEQ0pG7u63oYwppxSvlk2UIVhu1VPfKjWEo4MLOu6bmSDDNCee26E6n8B93UD6%2BWfiqeCj6484UA9WpYGH54Iu9V3RH6JnGR3gNf2Q7DAHSyC1q2zYgFF8FQt16aSxVT920d7Cg6RZQ6Mw%2Bhfq5FKwJldu8D5bcFwat33FF1HoTqIUUfqSckykBIE1b0P0QnR7W9Sv6RloXANo6uGvVftUMN%2BC%2BdgGOqUB6XEdAYP7VKx0Am5TiL8pdDQI3VOhHfzQfOm4VqDw78N3pjZsKJxCUOCGrGnhbvOBDJ0Hqo3ibOOXwftD60wUBmKhJZQvqf2t8W6MpdYOZyeZlWZFy1lF6uPe2NmxvFLC9eQCpNAKCZ6RO%2ByaS%2Bf5yyGRRccty8QXTjEtqnEm8xN8OK%2BWRWqUPkvOAcQMZcMkGxvhSmgmCUcRA1gJBxhiUWNpJ2JT&X-Amz-Signature=bcec165d4be6731885f5ec9aaabfa864bfa7c868df951faca3418a8a0a46ae4b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5cff68aaf5eec87e&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667CQUK7NH%2F20261213%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261213T104528Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIBzfq8HhFoMb4FjUNVUO%2BKVsN8pPj7iJOe1hCr3BufS7AiEAuL7Xnlnu%2FHiCSy8jPLr%2FTon8t%2F5oU54M3KiwYkwEg2sq%2FwMITxAAGgw2Mzc0MjMxODM4MDUiDLghVRPn23xWyWbYWircA2yaI%2BGBaYtHJbw3Z4tKFQknSa%2FHlOcGs29ocTi34pnm%2BYVhZcOPVHWJe%2FxxnupL3lLFTAxFu3pLVQN2Pa9uXlwueTm%2BO8q1MRf5Iye2fg7xnyIWQSeIpETuujy8kW5ARiMSczDNkQSoXOpx0zJTxUeh2JFfnOw831rVewJZ80p4yZYtZGhOO12BC0pg%2BVOqrokhPWC0Fkn7COtVOemda0PfS66Dy%2BfifrzDBTmVTiAn9HN5ol3pYQT3Q4JuDM0XS%2BH9RkhCbxvKpUCq790VYqGOVLAwFHlN1xSHT2PytnT8PwxsRGDmbmhEn76hu%2BL13TEJp3Qdr9GeRE25rdfAXstpIxtQLsrfidK2%2FA9NOfAL11EIOfGDTZ5SED0eZLRKk%2Fag0oN2EwmI%2BQxC1AMIlDG6kW0pdXb8erilntwEQ0pG7u63oYwppxSvlk2UIVhu1VPfKjWEo4MLOu6bmSDDNCee26E6n8B93UD6%2BWfiqeCj6484UA9WpYGH54Iu9V3RH6JnGR3gNf2Q7DAHSyC1q2zYgFF8FQt16aSxVT920d7Cg6RZQ6Mw%2Bhfq5FKwJldu8D5bcFwat33FF1HoTqIUUfqSckykBIE1b0P0QnR7W9Sv6RloXANo6uGvVftUMN%2BC%2BdgGOqUB6XEdAYP7VKx0Am5TiL8pdDQI3VOhHfzQfOm4VqDw78N3pjZsKJxCUOCGrGnhbvOBDJ0Hqo3ibOOXwftD60wUBmKhJZQvqf2t8W6MpdYOZyeZlWZFy1lF6uPe2NmxvFLC9eQCpNAKCZ6RO%2ByaS%2Bf5yyGRRccty8QXTjEtqnEm8xN8OK%2BWRWqUPkvOAcQMZcMkGxvhSmgmCUcRA1gJBxhiUWNpJ2JT&X-Amz-Signature=c2681295df15452ef8cac8cb892db65718fa323bb69578a4da9c45912a1972fe&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6c46c63d276f589f&x-notion-source=api)
