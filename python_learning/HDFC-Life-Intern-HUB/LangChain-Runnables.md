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
fetched_at: '2026-12-11T12:47:06.110Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466URLA3OLD%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T124659Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJHMEUCIAGHzJaO9G7ph6pgZjDtvrrQIhGJck93%2BcUghksXsGp3AiEA2S3UrsDasTgBbJrtgQU9R4NYTRZwSSZNVEFdWwg14okq%2FwMIJBAAGgw2Mzc0MjMxODM4MDUiDJmIDMCAH2Q4Rv86NCrcA2FgNfHKaRMGXF%2BJXEeVGyBpNLfuRpcDL57Rzhl%2BkHVLmUX48zwEFFLDhMxg8xjs47aTobuuJaL66mYEK76FtN1OgjLJ4V860oWRYMlLosmyqJTSp1hQDigsRpDaC3aI64FYffNy12DFtSdgXS%2BVLkTDVnANxvor1yuBpOn2XrSF6Qx0ja3mWRFAN%2BWIbdlG%2BNUFHuYM%2FxxBo8qPZhiqYoJE%2FBqbMGEB7JQWNhvYCBiUkt0L1qzffJgb1SEt98Y18CunxeDkdQzLTM8nlD7bN4q5GAwqp%2FQJiAZ3Ue4BwCR9Xu0kLiGACqDckJ3JEWURSiNhAH79oa8FvbhTOB%2BYzRQTJJFt5pFHR0fpAQhRnUd%2FO1Lb5eBM3Ena4iTJOoLOljO4p%2F0KrInn3n3A1xnzEWwVI8CSWDgZnHJQuM4vdgaw8RZJstEbyNNuP8FDQQIBa7Z2cL1gwLl6tHRc2bno1q8PTwtroH%2FDeY2zt6Wco9p5igdYyo1lBBWvz%2FikEgL4CgClVcoGO96rWkbcLyy4agCVUp6jd4wQNiCAwC3Zwz5XL0MLbg4fr7ztedGsjcMEXZ9KYmeq9RMgCAeaUE1JpdAW4SO19%2BeBKyjwV3IGIUmoDmjbgKOqliycX82KMPOt79gGOqUB6KQWOBdgZude6OVUN%2B3DDKhtRj3t9ZBgmAE5Xb49Qg2bTN1ER7y0dyMvyFo8OaxJIt%2F%2Bm4zTLeQrhqDbhH8I2pYOrwg9Ulkt%2B5Tzp%2ByjVBk4dmRca9wcCwQp9bIFkq08Mo%2BSMIoXpi8xmtZE7vqM6IsZKF9e8zgVVUnvt2OWeeyB4ddkCpgoFKIqzslowTRoqK6SPN2kDxGiSIEIOTd6QlcO01e2&X-Amz-Signature=52b6ee3dc14371ba31eab455154041efd8e152e3ae9ddf959d59e15002daf30e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7a67afd0d642b85f&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466URLA3OLD%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T124659Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJHMEUCIAGHzJaO9G7ph6pgZjDtvrrQIhGJck93%2BcUghksXsGp3AiEA2S3UrsDasTgBbJrtgQU9R4NYTRZwSSZNVEFdWwg14okq%2FwMIJBAAGgw2Mzc0MjMxODM4MDUiDJmIDMCAH2Q4Rv86NCrcA2FgNfHKaRMGXF%2BJXEeVGyBpNLfuRpcDL57Rzhl%2BkHVLmUX48zwEFFLDhMxg8xjs47aTobuuJaL66mYEK76FtN1OgjLJ4V860oWRYMlLosmyqJTSp1hQDigsRpDaC3aI64FYffNy12DFtSdgXS%2BVLkTDVnANxvor1yuBpOn2XrSF6Qx0ja3mWRFAN%2BWIbdlG%2BNUFHuYM%2FxxBo8qPZhiqYoJE%2FBqbMGEB7JQWNhvYCBiUkt0L1qzffJgb1SEt98Y18CunxeDkdQzLTM8nlD7bN4q5GAwqp%2FQJiAZ3Ue4BwCR9Xu0kLiGACqDckJ3JEWURSiNhAH79oa8FvbhTOB%2BYzRQTJJFt5pFHR0fpAQhRnUd%2FO1Lb5eBM3Ena4iTJOoLOljO4p%2F0KrInn3n3A1xnzEWwVI8CSWDgZnHJQuM4vdgaw8RZJstEbyNNuP8FDQQIBa7Z2cL1gwLl6tHRc2bno1q8PTwtroH%2FDeY2zt6Wco9p5igdYyo1lBBWvz%2FikEgL4CgClVcoGO96rWkbcLyy4agCVUp6jd4wQNiCAwC3Zwz5XL0MLbg4fr7ztedGsjcMEXZ9KYmeq9RMgCAeaUE1JpdAW4SO19%2BeBKyjwV3IGIUmoDmjbgKOqliycX82KMPOt79gGOqUB6KQWOBdgZude6OVUN%2B3DDKhtRj3t9ZBgmAE5Xb49Qg2bTN1ER7y0dyMvyFo8OaxJIt%2F%2Bm4zTLeQrhqDbhH8I2pYOrwg9Ulkt%2B5Tzp%2ByjVBk4dmRca9wcCwQp9bIFkq08Mo%2BSMIoXpi8xmtZE7vqM6IsZKF9e8zgVVUnvt2OWeeyB4ddkCpgoFKIqzslowTRoqK6SPN2kDxGiSIEIOTd6QlcO01e2&X-Amz-Signature=448c362d7ac9d94ffce366c29da498337e126dffd8098e3ff34f2642c9144f72&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d70e75a941b9133e&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466URLA3OLD%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T124659Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJHMEUCIAGHzJaO9G7ph6pgZjDtvrrQIhGJck93%2BcUghksXsGp3AiEA2S3UrsDasTgBbJrtgQU9R4NYTRZwSSZNVEFdWwg14okq%2FwMIJBAAGgw2Mzc0MjMxODM4MDUiDJmIDMCAH2Q4Rv86NCrcA2FgNfHKaRMGXF%2BJXEeVGyBpNLfuRpcDL57Rzhl%2BkHVLmUX48zwEFFLDhMxg8xjs47aTobuuJaL66mYEK76FtN1OgjLJ4V860oWRYMlLosmyqJTSp1hQDigsRpDaC3aI64FYffNy12DFtSdgXS%2BVLkTDVnANxvor1yuBpOn2XrSF6Qx0ja3mWRFAN%2BWIbdlG%2BNUFHuYM%2FxxBo8qPZhiqYoJE%2FBqbMGEB7JQWNhvYCBiUkt0L1qzffJgb1SEt98Y18CunxeDkdQzLTM8nlD7bN4q5GAwqp%2FQJiAZ3Ue4BwCR9Xu0kLiGACqDckJ3JEWURSiNhAH79oa8FvbhTOB%2BYzRQTJJFt5pFHR0fpAQhRnUd%2FO1Lb5eBM3Ena4iTJOoLOljO4p%2F0KrInn3n3A1xnzEWwVI8CSWDgZnHJQuM4vdgaw8RZJstEbyNNuP8FDQQIBa7Z2cL1gwLl6tHRc2bno1q8PTwtroH%2FDeY2zt6Wco9p5igdYyo1lBBWvz%2FikEgL4CgClVcoGO96rWkbcLyy4agCVUp6jd4wQNiCAwC3Zwz5XL0MLbg4fr7ztedGsjcMEXZ9KYmeq9RMgCAeaUE1JpdAW4SO19%2BeBKyjwV3IGIUmoDmjbgKOqliycX82KMPOt79gGOqUB6KQWOBdgZude6OVUN%2B3DDKhtRj3t9ZBgmAE5Xb49Qg2bTN1ER7y0dyMvyFo8OaxJIt%2F%2Bm4zTLeQrhqDbhH8I2pYOrwg9Ulkt%2B5Tzp%2ByjVBk4dmRca9wcCwQp9bIFkq08Mo%2BSMIoXpi8xmtZE7vqM6IsZKF9e8zgVVUnvt2OWeeyB4ddkCpgoFKIqzslowTRoqK6SPN2kDxGiSIEIOTd6QlcO01e2&X-Amz-Signature=6e8a8db62b0193374397b4fb7a3e3b2d5ea9c462064575b01c7d25395f7b2fe6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1e69027198d97638&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466URLA3OLD%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T124659Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJHMEUCIAGHzJaO9G7ph6pgZjDtvrrQIhGJck93%2BcUghksXsGp3AiEA2S3UrsDasTgBbJrtgQU9R4NYTRZwSSZNVEFdWwg14okq%2FwMIJBAAGgw2Mzc0MjMxODM4MDUiDJmIDMCAH2Q4Rv86NCrcA2FgNfHKaRMGXF%2BJXEeVGyBpNLfuRpcDL57Rzhl%2BkHVLmUX48zwEFFLDhMxg8xjs47aTobuuJaL66mYEK76FtN1OgjLJ4V860oWRYMlLosmyqJTSp1hQDigsRpDaC3aI64FYffNy12DFtSdgXS%2BVLkTDVnANxvor1yuBpOn2XrSF6Qx0ja3mWRFAN%2BWIbdlG%2BNUFHuYM%2FxxBo8qPZhiqYoJE%2FBqbMGEB7JQWNhvYCBiUkt0L1qzffJgb1SEt98Y18CunxeDkdQzLTM8nlD7bN4q5GAwqp%2FQJiAZ3Ue4BwCR9Xu0kLiGACqDckJ3JEWURSiNhAH79oa8FvbhTOB%2BYzRQTJJFt5pFHR0fpAQhRnUd%2FO1Lb5eBM3Ena4iTJOoLOljO4p%2F0KrInn3n3A1xnzEWwVI8CSWDgZnHJQuM4vdgaw8RZJstEbyNNuP8FDQQIBa7Z2cL1gwLl6tHRc2bno1q8PTwtroH%2FDeY2zt6Wco9p5igdYyo1lBBWvz%2FikEgL4CgClVcoGO96rWkbcLyy4agCVUp6jd4wQNiCAwC3Zwz5XL0MLbg4fr7ztedGsjcMEXZ9KYmeq9RMgCAeaUE1JpdAW4SO19%2BeBKyjwV3IGIUmoDmjbgKOqliycX82KMPOt79gGOqUB6KQWOBdgZude6OVUN%2B3DDKhtRj3t9ZBgmAE5Xb49Qg2bTN1ER7y0dyMvyFo8OaxJIt%2F%2Bm4zTLeQrhqDbhH8I2pYOrwg9Ulkt%2B5Tzp%2ByjVBk4dmRca9wcCwQp9bIFkq08Mo%2BSMIoXpi8xmtZE7vqM6IsZKF9e8zgVVUnvt2OWeeyB4ddkCpgoFKIqzslowTRoqK6SPN2kDxGiSIEIOTd6QlcO01e2&X-Amz-Signature=5541fd305f74c6e54b7e8bdd027b7548a48ab63ef0ada5ea0285c8ac7d3af851&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=33d164c8d0cdbb2a&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466URLA3OLD%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T124659Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJHMEUCIAGHzJaO9G7ph6pgZjDtvrrQIhGJck93%2BcUghksXsGp3AiEA2S3UrsDasTgBbJrtgQU9R4NYTRZwSSZNVEFdWwg14okq%2FwMIJBAAGgw2Mzc0MjMxODM4MDUiDJmIDMCAH2Q4Rv86NCrcA2FgNfHKaRMGXF%2BJXEeVGyBpNLfuRpcDL57Rzhl%2BkHVLmUX48zwEFFLDhMxg8xjs47aTobuuJaL66mYEK76FtN1OgjLJ4V860oWRYMlLosmyqJTSp1hQDigsRpDaC3aI64FYffNy12DFtSdgXS%2BVLkTDVnANxvor1yuBpOn2XrSF6Qx0ja3mWRFAN%2BWIbdlG%2BNUFHuYM%2FxxBo8qPZhiqYoJE%2FBqbMGEB7JQWNhvYCBiUkt0L1qzffJgb1SEt98Y18CunxeDkdQzLTM8nlD7bN4q5GAwqp%2FQJiAZ3Ue4BwCR9Xu0kLiGACqDckJ3JEWURSiNhAH79oa8FvbhTOB%2BYzRQTJJFt5pFHR0fpAQhRnUd%2FO1Lb5eBM3Ena4iTJOoLOljO4p%2F0KrInn3n3A1xnzEWwVI8CSWDgZnHJQuM4vdgaw8RZJstEbyNNuP8FDQQIBa7Z2cL1gwLl6tHRc2bno1q8PTwtroH%2FDeY2zt6Wco9p5igdYyo1lBBWvz%2FikEgL4CgClVcoGO96rWkbcLyy4agCVUp6jd4wQNiCAwC3Zwz5XL0MLbg4fr7ztedGsjcMEXZ9KYmeq9RMgCAeaUE1JpdAW4SO19%2BeBKyjwV3IGIUmoDmjbgKOqliycX82KMPOt79gGOqUB6KQWOBdgZude6OVUN%2B3DDKhtRj3t9ZBgmAE5Xb49Qg2bTN1ER7y0dyMvyFo8OaxJIt%2F%2Bm4zTLeQrhqDbhH8I2pYOrwg9Ulkt%2B5Tzp%2ByjVBk4dmRca9wcCwQp9bIFkq08Mo%2BSMIoXpi8xmtZE7vqM6IsZKF9e8zgVVUnvt2OWeeyB4ddkCpgoFKIqzslowTRoqK6SPN2kDxGiSIEIOTd6QlcO01e2&X-Amz-Signature=d6680fd7c5f985885085502170a7935b54981a13455db12b9764e117397a80b7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0cda841eec3dbe6e&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466URLA3OLD%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T124659Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJHMEUCIAGHzJaO9G7ph6pgZjDtvrrQIhGJck93%2BcUghksXsGp3AiEA2S3UrsDasTgBbJrtgQU9R4NYTRZwSSZNVEFdWwg14okq%2FwMIJBAAGgw2Mzc0MjMxODM4MDUiDJmIDMCAH2Q4Rv86NCrcA2FgNfHKaRMGXF%2BJXEeVGyBpNLfuRpcDL57Rzhl%2BkHVLmUX48zwEFFLDhMxg8xjs47aTobuuJaL66mYEK76FtN1OgjLJ4V860oWRYMlLosmyqJTSp1hQDigsRpDaC3aI64FYffNy12DFtSdgXS%2BVLkTDVnANxvor1yuBpOn2XrSF6Qx0ja3mWRFAN%2BWIbdlG%2BNUFHuYM%2FxxBo8qPZhiqYoJE%2FBqbMGEB7JQWNhvYCBiUkt0L1qzffJgb1SEt98Y18CunxeDkdQzLTM8nlD7bN4q5GAwqp%2FQJiAZ3Ue4BwCR9Xu0kLiGACqDckJ3JEWURSiNhAH79oa8FvbhTOB%2BYzRQTJJFt5pFHR0fpAQhRnUd%2FO1Lb5eBM3Ena4iTJOoLOljO4p%2F0KrInn3n3A1xnzEWwVI8CSWDgZnHJQuM4vdgaw8RZJstEbyNNuP8FDQQIBa7Z2cL1gwLl6tHRc2bno1q8PTwtroH%2FDeY2zt6Wco9p5igdYyo1lBBWvz%2FikEgL4CgClVcoGO96rWkbcLyy4agCVUp6jd4wQNiCAwC3Zwz5XL0MLbg4fr7ztedGsjcMEXZ9KYmeq9RMgCAeaUE1JpdAW4SO19%2BeBKyjwV3IGIUmoDmjbgKOqliycX82KMPOt79gGOqUB6KQWOBdgZude6OVUN%2B3DDKhtRj3t9ZBgmAE5Xb49Qg2bTN1ER7y0dyMvyFo8OaxJIt%2F%2Bm4zTLeQrhqDbhH8I2pYOrwg9Ulkt%2B5Tzp%2ByjVBk4dmRca9wcCwQp9bIFkq08Mo%2BSMIoXpi8xmtZE7vqM6IsZKF9e8zgVVUnvt2OWeeyB4ddkCpgoFKIqzslowTRoqK6SPN2kDxGiSIEIOTd6QlcO01e2&X-Amz-Signature=1a51731f44fd1618bd1cbe44a405d76c5e97946249275b838d1af35cddbaab10&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=33b9a53c24eb3dc3&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466URLA3OLD%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T124659Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJHMEUCIAGHzJaO9G7ph6pgZjDtvrrQIhGJck93%2BcUghksXsGp3AiEA2S3UrsDasTgBbJrtgQU9R4NYTRZwSSZNVEFdWwg14okq%2FwMIJBAAGgw2Mzc0MjMxODM4MDUiDJmIDMCAH2Q4Rv86NCrcA2FgNfHKaRMGXF%2BJXEeVGyBpNLfuRpcDL57Rzhl%2BkHVLmUX48zwEFFLDhMxg8xjs47aTobuuJaL66mYEK76FtN1OgjLJ4V860oWRYMlLosmyqJTSp1hQDigsRpDaC3aI64FYffNy12DFtSdgXS%2BVLkTDVnANxvor1yuBpOn2XrSF6Qx0ja3mWRFAN%2BWIbdlG%2BNUFHuYM%2FxxBo8qPZhiqYoJE%2FBqbMGEB7JQWNhvYCBiUkt0L1qzffJgb1SEt98Y18CunxeDkdQzLTM8nlD7bN4q5GAwqp%2FQJiAZ3Ue4BwCR9Xu0kLiGACqDckJ3JEWURSiNhAH79oa8FvbhTOB%2BYzRQTJJFt5pFHR0fpAQhRnUd%2FO1Lb5eBM3Ena4iTJOoLOljO4p%2F0KrInn3n3A1xnzEWwVI8CSWDgZnHJQuM4vdgaw8RZJstEbyNNuP8FDQQIBa7Z2cL1gwLl6tHRc2bno1q8PTwtroH%2FDeY2zt6Wco9p5igdYyo1lBBWvz%2FikEgL4CgClVcoGO96rWkbcLyy4agCVUp6jd4wQNiCAwC3Zwz5XL0MLbg4fr7ztedGsjcMEXZ9KYmeq9RMgCAeaUE1JpdAW4SO19%2BeBKyjwV3IGIUmoDmjbgKOqliycX82KMPOt79gGOqUB6KQWOBdgZude6OVUN%2B3DDKhtRj3t9ZBgmAE5Xb49Qg2bTN1ER7y0dyMvyFo8OaxJIt%2F%2Bm4zTLeQrhqDbhH8I2pYOrwg9Ulkt%2B5Tzp%2ByjVBk4dmRca9wcCwQp9bIFkq08Mo%2BSMIoXpi8xmtZE7vqM6IsZKF9e8zgVVUnvt2OWeeyB4ddkCpgoFKIqzslowTRoqK6SPN2kDxGiSIEIOTd6QlcO01e2&X-Amz-Signature=7d166501c0f1d7b5aeb43f48ffd6f27e4fdd874c1d3618fdbad902b4ea0567e2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=39e7face8d3824ac&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466URLA3OLD%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T124659Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJHMEUCIAGHzJaO9G7ph6pgZjDtvrrQIhGJck93%2BcUghksXsGp3AiEA2S3UrsDasTgBbJrtgQU9R4NYTRZwSSZNVEFdWwg14okq%2FwMIJBAAGgw2Mzc0MjMxODM4MDUiDJmIDMCAH2Q4Rv86NCrcA2FgNfHKaRMGXF%2BJXEeVGyBpNLfuRpcDL57Rzhl%2BkHVLmUX48zwEFFLDhMxg8xjs47aTobuuJaL66mYEK76FtN1OgjLJ4V860oWRYMlLosmyqJTSp1hQDigsRpDaC3aI64FYffNy12DFtSdgXS%2BVLkTDVnANxvor1yuBpOn2XrSF6Qx0ja3mWRFAN%2BWIbdlG%2BNUFHuYM%2FxxBo8qPZhiqYoJE%2FBqbMGEB7JQWNhvYCBiUkt0L1qzffJgb1SEt98Y18CunxeDkdQzLTM8nlD7bN4q5GAwqp%2FQJiAZ3Ue4BwCR9Xu0kLiGACqDckJ3JEWURSiNhAH79oa8FvbhTOB%2BYzRQTJJFt5pFHR0fpAQhRnUd%2FO1Lb5eBM3Ena4iTJOoLOljO4p%2F0KrInn3n3A1xnzEWwVI8CSWDgZnHJQuM4vdgaw8RZJstEbyNNuP8FDQQIBa7Z2cL1gwLl6tHRc2bno1q8PTwtroH%2FDeY2zt6Wco9p5igdYyo1lBBWvz%2FikEgL4CgClVcoGO96rWkbcLyy4agCVUp6jd4wQNiCAwC3Zwz5XL0MLbg4fr7ztedGsjcMEXZ9KYmeq9RMgCAeaUE1JpdAW4SO19%2BeBKyjwV3IGIUmoDmjbgKOqliycX82KMPOt79gGOqUB6KQWOBdgZude6OVUN%2B3DDKhtRj3t9ZBgmAE5Xb49Qg2bTN1ER7y0dyMvyFo8OaxJIt%2F%2Bm4zTLeQrhqDbhH8I2pYOrwg9Ulkt%2B5Tzp%2ByjVBk4dmRca9wcCwQp9bIFkq08Mo%2BSMIoXpi8xmtZE7vqM6IsZKF9e8zgVVUnvt2OWeeyB4ddkCpgoFKIqzslowTRoqK6SPN2kDxGiSIEIOTd6QlcO01e2&X-Amz-Signature=a0c7ca4e8a68707c0c540ffb4b3c7ccac071b19db6b246610e3f82ef4e937668&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c42db2e77b6a745d&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466URLA3OLD%2F20261211%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261211T124659Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJHMEUCIAGHzJaO9G7ph6pgZjDtvrrQIhGJck93%2BcUghksXsGp3AiEA2S3UrsDasTgBbJrtgQU9R4NYTRZwSSZNVEFdWwg14okq%2FwMIJBAAGgw2Mzc0MjMxODM4MDUiDJmIDMCAH2Q4Rv86NCrcA2FgNfHKaRMGXF%2BJXEeVGyBpNLfuRpcDL57Rzhl%2BkHVLmUX48zwEFFLDhMxg8xjs47aTobuuJaL66mYEK76FtN1OgjLJ4V860oWRYMlLosmyqJTSp1hQDigsRpDaC3aI64FYffNy12DFtSdgXS%2BVLkTDVnANxvor1yuBpOn2XrSF6Qx0ja3mWRFAN%2BWIbdlG%2BNUFHuYM%2FxxBo8qPZhiqYoJE%2FBqbMGEB7JQWNhvYCBiUkt0L1qzffJgb1SEt98Y18CunxeDkdQzLTM8nlD7bN4q5GAwqp%2FQJiAZ3Ue4BwCR9Xu0kLiGACqDckJ3JEWURSiNhAH79oa8FvbhTOB%2BYzRQTJJFt5pFHR0fpAQhRnUd%2FO1Lb5eBM3Ena4iTJOoLOljO4p%2F0KrInn3n3A1xnzEWwVI8CSWDgZnHJQuM4vdgaw8RZJstEbyNNuP8FDQQIBa7Z2cL1gwLl6tHRc2bno1q8PTwtroH%2FDeY2zt6Wco9p5igdYyo1lBBWvz%2FikEgL4CgClVcoGO96rWkbcLyy4agCVUp6jd4wQNiCAwC3Zwz5XL0MLbg4fr7ztedGsjcMEXZ9KYmeq9RMgCAeaUE1JpdAW4SO19%2BeBKyjwV3IGIUmoDmjbgKOqliycX82KMPOt79gGOqUB6KQWOBdgZude6OVUN%2B3DDKhtRj3t9ZBgmAE5Xb49Qg2bTN1ER7y0dyMvyFo8OaxJIt%2F%2Bm4zTLeQrhqDbhH8I2pYOrwg9Ulkt%2B5Tzp%2ByjVBk4dmRca9wcCwQp9bIFkq08Mo%2BSMIoXpi8xmtZE7vqM6IsZKF9e8zgVVUnvt2OWeeyB4ddkCpgoFKIqzslowTRoqK6SPN2kDxGiSIEIOTd6QlcO01e2&X-Amz-Signature=4b8d7d9f918aec491b762384bc00f1edd02a8dadcbdccab52db9cc4be517d84d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=44b0e90056dc0507&x-notion-source=api)
