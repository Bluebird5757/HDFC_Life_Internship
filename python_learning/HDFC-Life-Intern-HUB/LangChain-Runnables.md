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
fetched_at: '2026-12-27T03:23:44.927Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QX7G5XXV%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032340Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCnosC336W%2BnWi5ekxdXMvWDTouONyciL4h3WJmV07UCwIgWSTjqplKExjinr2V2aJJ8urhB2EPH0%2FUVEwKixLVcXAqlwQImv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLmgFU4%2FRTnZna632yrrA2WXyOVjAuH4mwtM6cRLrtM4a08AMXGOEaGE3pg1OCmgjgDjv%2BYqqD1rLFq6l2TyuzJJpMq0%2FkEU9jFYi8ZGUVRumSdlOQoFEaGAISg3XCcLkyiA%2FqNtxLOQ5X5M82cHYVBK3EHU5uY2YT5XgNns2IE9PA%2Fs8R3f%2Bil6vCKWk4tU6MnzferdpoldpHuNLyTOrte4Ztdm0FVT8Y02xLt6utUzXZO0eaV3kVlmNLSPPhjHVhCccgWQM%2Ftq6vEA%2FHOGdmtif04evhADhhU8i1iKL0amPikulMATOo6xqb3Xlt10qGhxYxjypZHeytZeydNG4OU9B3PD4IxQ1p9UgJTIIPz5wnoFCsMnkDjlwbZ0Ji158q4OjoFoNC9zW%2FXpAXg1wGm%2Fvfxn5qEN6a5mUD3XxakqFOogQLF7yhZGbm2%2FpGGQ6HqE%2BN4qqe1jVuy9%2F%2F07kYznqSbHu4k%2Bvt5bAyVJhIZa4%2ByaaSNtYjQSg8IuM2nmk9JEhuGXsTvjy4rXbau4S1bh7wJUSFIuV8%2F1YFDm9CrKy4q4dv6Es4T9yNRaLZoulRDzHWcZ4wNukEDRgXgp3%2F5CpU0tEJPrM8bzzt7QNLKUTu9mmXQE4pD36RiAlfxmFmIR6Ps6FHVshiWhKRLyXx9Es%2BmvQljDyeGfMN%2FawdkGOpYBwj1dLzfPhFyCnhbYYIkt%2FpOFRPP4S1UOW%2Fd8gFtqVubdmKo9ZhW0ByUONbMFHTEBiO6zVG4N%2BmHx1aQO3N46mu0UZ0MCJ%2Bwv0mwLuCJp%2BBfd3laPZAzpgbU%2BwJhZWIPzR6skoT0rvpGvxOs7sIGRCl%2F8RP4OMZ6JJBkHOZo9hNdfduxkg2%2FU6kGRdoeDwKi9ZqdU8wH%2F&X-Amz-Signature=91be0083c410126f5cce02850a2d28795caa5b052d0e3b6bd5811e2b03e7c10b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=894163bd40ba8390&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QX7G5XXV%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032340Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCnosC336W%2BnWi5ekxdXMvWDTouONyciL4h3WJmV07UCwIgWSTjqplKExjinr2V2aJJ8urhB2EPH0%2FUVEwKixLVcXAqlwQImv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLmgFU4%2FRTnZna632yrrA2WXyOVjAuH4mwtM6cRLrtM4a08AMXGOEaGE3pg1OCmgjgDjv%2BYqqD1rLFq6l2TyuzJJpMq0%2FkEU9jFYi8ZGUVRumSdlOQoFEaGAISg3XCcLkyiA%2FqNtxLOQ5X5M82cHYVBK3EHU5uY2YT5XgNns2IE9PA%2Fs8R3f%2Bil6vCKWk4tU6MnzferdpoldpHuNLyTOrte4Ztdm0FVT8Y02xLt6utUzXZO0eaV3kVlmNLSPPhjHVhCccgWQM%2Ftq6vEA%2FHOGdmtif04evhADhhU8i1iKL0amPikulMATOo6xqb3Xlt10qGhxYxjypZHeytZeydNG4OU9B3PD4IxQ1p9UgJTIIPz5wnoFCsMnkDjlwbZ0Ji158q4OjoFoNC9zW%2FXpAXg1wGm%2Fvfxn5qEN6a5mUD3XxakqFOogQLF7yhZGbm2%2FpGGQ6HqE%2BN4qqe1jVuy9%2F%2F07kYznqSbHu4k%2Bvt5bAyVJhIZa4%2ByaaSNtYjQSg8IuM2nmk9JEhuGXsTvjy4rXbau4S1bh7wJUSFIuV8%2F1YFDm9CrKy4q4dv6Es4T9yNRaLZoulRDzHWcZ4wNukEDRgXgp3%2F5CpU0tEJPrM8bzzt7QNLKUTu9mmXQE4pD36RiAlfxmFmIR6Ps6FHVshiWhKRLyXx9Es%2BmvQljDyeGfMN%2FawdkGOpYBwj1dLzfPhFyCnhbYYIkt%2FpOFRPP4S1UOW%2Fd8gFtqVubdmKo9ZhW0ByUONbMFHTEBiO6zVG4N%2BmHx1aQO3N46mu0UZ0MCJ%2Bwv0mwLuCJp%2BBfd3laPZAzpgbU%2BwJhZWIPzR6skoT0rvpGvxOs7sIGRCl%2F8RP4OMZ6JJBkHOZo9hNdfduxkg2%2FU6kGRdoeDwKi9ZqdU8wH%2F&X-Amz-Signature=f7646c0c648af8460d35fe6fb26b3a1b2fe5a4d4083d091da6b346d57d4c39c5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=43636862153df5ab&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QX7G5XXV%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032340Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCnosC336W%2BnWi5ekxdXMvWDTouONyciL4h3WJmV07UCwIgWSTjqplKExjinr2V2aJJ8urhB2EPH0%2FUVEwKixLVcXAqlwQImv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLmgFU4%2FRTnZna632yrrA2WXyOVjAuH4mwtM6cRLrtM4a08AMXGOEaGE3pg1OCmgjgDjv%2BYqqD1rLFq6l2TyuzJJpMq0%2FkEU9jFYi8ZGUVRumSdlOQoFEaGAISg3XCcLkyiA%2FqNtxLOQ5X5M82cHYVBK3EHU5uY2YT5XgNns2IE9PA%2Fs8R3f%2Bil6vCKWk4tU6MnzferdpoldpHuNLyTOrte4Ztdm0FVT8Y02xLt6utUzXZO0eaV3kVlmNLSPPhjHVhCccgWQM%2Ftq6vEA%2FHOGdmtif04evhADhhU8i1iKL0amPikulMATOo6xqb3Xlt10qGhxYxjypZHeytZeydNG4OU9B3PD4IxQ1p9UgJTIIPz5wnoFCsMnkDjlwbZ0Ji158q4OjoFoNC9zW%2FXpAXg1wGm%2Fvfxn5qEN6a5mUD3XxakqFOogQLF7yhZGbm2%2FpGGQ6HqE%2BN4qqe1jVuy9%2F%2F07kYznqSbHu4k%2Bvt5bAyVJhIZa4%2ByaaSNtYjQSg8IuM2nmk9JEhuGXsTvjy4rXbau4S1bh7wJUSFIuV8%2F1YFDm9CrKy4q4dv6Es4T9yNRaLZoulRDzHWcZ4wNukEDRgXgp3%2F5CpU0tEJPrM8bzzt7QNLKUTu9mmXQE4pD36RiAlfxmFmIR6Ps6FHVshiWhKRLyXx9Es%2BmvQljDyeGfMN%2FawdkGOpYBwj1dLzfPhFyCnhbYYIkt%2FpOFRPP4S1UOW%2Fd8gFtqVubdmKo9ZhW0ByUONbMFHTEBiO6zVG4N%2BmHx1aQO3N46mu0UZ0MCJ%2Bwv0mwLuCJp%2BBfd3laPZAzpgbU%2BwJhZWIPzR6skoT0rvpGvxOs7sIGRCl%2F8RP4OMZ6JJBkHOZo9hNdfduxkg2%2FU6kGRdoeDwKi9ZqdU8wH%2F&X-Amz-Signature=6d9b437730da6b5493ff638264ca231e0b8de1d54f28f9c658c98d0aa5e0495d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7af6a9be74f24a08&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QX7G5XXV%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032340Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCnosC336W%2BnWi5ekxdXMvWDTouONyciL4h3WJmV07UCwIgWSTjqplKExjinr2V2aJJ8urhB2EPH0%2FUVEwKixLVcXAqlwQImv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLmgFU4%2FRTnZna632yrrA2WXyOVjAuH4mwtM6cRLrtM4a08AMXGOEaGE3pg1OCmgjgDjv%2BYqqD1rLFq6l2TyuzJJpMq0%2FkEU9jFYi8ZGUVRumSdlOQoFEaGAISg3XCcLkyiA%2FqNtxLOQ5X5M82cHYVBK3EHU5uY2YT5XgNns2IE9PA%2Fs8R3f%2Bil6vCKWk4tU6MnzferdpoldpHuNLyTOrte4Ztdm0FVT8Y02xLt6utUzXZO0eaV3kVlmNLSPPhjHVhCccgWQM%2Ftq6vEA%2FHOGdmtif04evhADhhU8i1iKL0amPikulMATOo6xqb3Xlt10qGhxYxjypZHeytZeydNG4OU9B3PD4IxQ1p9UgJTIIPz5wnoFCsMnkDjlwbZ0Ji158q4OjoFoNC9zW%2FXpAXg1wGm%2Fvfxn5qEN6a5mUD3XxakqFOogQLF7yhZGbm2%2FpGGQ6HqE%2BN4qqe1jVuy9%2F%2F07kYznqSbHu4k%2Bvt5bAyVJhIZa4%2ByaaSNtYjQSg8IuM2nmk9JEhuGXsTvjy4rXbau4S1bh7wJUSFIuV8%2F1YFDm9CrKy4q4dv6Es4T9yNRaLZoulRDzHWcZ4wNukEDRgXgp3%2F5CpU0tEJPrM8bzzt7QNLKUTu9mmXQE4pD36RiAlfxmFmIR6Ps6FHVshiWhKRLyXx9Es%2BmvQljDyeGfMN%2FawdkGOpYBwj1dLzfPhFyCnhbYYIkt%2FpOFRPP4S1UOW%2Fd8gFtqVubdmKo9ZhW0ByUONbMFHTEBiO6zVG4N%2BmHx1aQO3N46mu0UZ0MCJ%2Bwv0mwLuCJp%2BBfd3laPZAzpgbU%2BwJhZWIPzR6skoT0rvpGvxOs7sIGRCl%2F8RP4OMZ6JJBkHOZo9hNdfduxkg2%2FU6kGRdoeDwKi9ZqdU8wH%2F&X-Amz-Signature=97465f98401a003a3340e04921716a00eee6ae8bd2addd9f573b1a06e74aef25&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=470a6fb40e214cdb&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QX7G5XXV%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032340Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCnosC336W%2BnWi5ekxdXMvWDTouONyciL4h3WJmV07UCwIgWSTjqplKExjinr2V2aJJ8urhB2EPH0%2FUVEwKixLVcXAqlwQImv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLmgFU4%2FRTnZna632yrrA2WXyOVjAuH4mwtM6cRLrtM4a08AMXGOEaGE3pg1OCmgjgDjv%2BYqqD1rLFq6l2TyuzJJpMq0%2FkEU9jFYi8ZGUVRumSdlOQoFEaGAISg3XCcLkyiA%2FqNtxLOQ5X5M82cHYVBK3EHU5uY2YT5XgNns2IE9PA%2Fs8R3f%2Bil6vCKWk4tU6MnzferdpoldpHuNLyTOrte4Ztdm0FVT8Y02xLt6utUzXZO0eaV3kVlmNLSPPhjHVhCccgWQM%2Ftq6vEA%2FHOGdmtif04evhADhhU8i1iKL0amPikulMATOo6xqb3Xlt10qGhxYxjypZHeytZeydNG4OU9B3PD4IxQ1p9UgJTIIPz5wnoFCsMnkDjlwbZ0Ji158q4OjoFoNC9zW%2FXpAXg1wGm%2Fvfxn5qEN6a5mUD3XxakqFOogQLF7yhZGbm2%2FpGGQ6HqE%2BN4qqe1jVuy9%2F%2F07kYznqSbHu4k%2Bvt5bAyVJhIZa4%2ByaaSNtYjQSg8IuM2nmk9JEhuGXsTvjy4rXbau4S1bh7wJUSFIuV8%2F1YFDm9CrKy4q4dv6Es4T9yNRaLZoulRDzHWcZ4wNukEDRgXgp3%2F5CpU0tEJPrM8bzzt7QNLKUTu9mmXQE4pD36RiAlfxmFmIR6Ps6FHVshiWhKRLyXx9Es%2BmvQljDyeGfMN%2FawdkGOpYBwj1dLzfPhFyCnhbYYIkt%2FpOFRPP4S1UOW%2Fd8gFtqVubdmKo9ZhW0ByUONbMFHTEBiO6zVG4N%2BmHx1aQO3N46mu0UZ0MCJ%2Bwv0mwLuCJp%2BBfd3laPZAzpgbU%2BwJhZWIPzR6skoT0rvpGvxOs7sIGRCl%2F8RP4OMZ6JJBkHOZo9hNdfduxkg2%2FU6kGRdoeDwKi9ZqdU8wH%2F&X-Amz-Signature=c3c8e3f437aa1f404f832ca38e776d0111269f8864d8abba25df1235b74fe8eb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=994d0103fd7c9f4a&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QX7G5XXV%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032340Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCnosC336W%2BnWi5ekxdXMvWDTouONyciL4h3WJmV07UCwIgWSTjqplKExjinr2V2aJJ8urhB2EPH0%2FUVEwKixLVcXAqlwQImv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLmgFU4%2FRTnZna632yrrA2WXyOVjAuH4mwtM6cRLrtM4a08AMXGOEaGE3pg1OCmgjgDjv%2BYqqD1rLFq6l2TyuzJJpMq0%2FkEU9jFYi8ZGUVRumSdlOQoFEaGAISg3XCcLkyiA%2FqNtxLOQ5X5M82cHYVBK3EHU5uY2YT5XgNns2IE9PA%2Fs8R3f%2Bil6vCKWk4tU6MnzferdpoldpHuNLyTOrte4Ztdm0FVT8Y02xLt6utUzXZO0eaV3kVlmNLSPPhjHVhCccgWQM%2Ftq6vEA%2FHOGdmtif04evhADhhU8i1iKL0amPikulMATOo6xqb3Xlt10qGhxYxjypZHeytZeydNG4OU9B3PD4IxQ1p9UgJTIIPz5wnoFCsMnkDjlwbZ0Ji158q4OjoFoNC9zW%2FXpAXg1wGm%2Fvfxn5qEN6a5mUD3XxakqFOogQLF7yhZGbm2%2FpGGQ6HqE%2BN4qqe1jVuy9%2F%2F07kYznqSbHu4k%2Bvt5bAyVJhIZa4%2ByaaSNtYjQSg8IuM2nmk9JEhuGXsTvjy4rXbau4S1bh7wJUSFIuV8%2F1YFDm9CrKy4q4dv6Es4T9yNRaLZoulRDzHWcZ4wNukEDRgXgp3%2F5CpU0tEJPrM8bzzt7QNLKUTu9mmXQE4pD36RiAlfxmFmIR6Ps6FHVshiWhKRLyXx9Es%2BmvQljDyeGfMN%2FawdkGOpYBwj1dLzfPhFyCnhbYYIkt%2FpOFRPP4S1UOW%2Fd8gFtqVubdmKo9ZhW0ByUONbMFHTEBiO6zVG4N%2BmHx1aQO3N46mu0UZ0MCJ%2Bwv0mwLuCJp%2BBfd3laPZAzpgbU%2BwJhZWIPzR6skoT0rvpGvxOs7sIGRCl%2F8RP4OMZ6JJBkHOZo9hNdfduxkg2%2FU6kGRdoeDwKi9ZqdU8wH%2F&X-Amz-Signature=a23b74b3409a11df263eeca2e7f96a1a45eca300f2eb6564a1fa960720bd0a8d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=394d4642cc3abe13&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QX7G5XXV%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032340Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCnosC336W%2BnWi5ekxdXMvWDTouONyciL4h3WJmV07UCwIgWSTjqplKExjinr2V2aJJ8urhB2EPH0%2FUVEwKixLVcXAqlwQImv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLmgFU4%2FRTnZna632yrrA2WXyOVjAuH4mwtM6cRLrtM4a08AMXGOEaGE3pg1OCmgjgDjv%2BYqqD1rLFq6l2TyuzJJpMq0%2FkEU9jFYi8ZGUVRumSdlOQoFEaGAISg3XCcLkyiA%2FqNtxLOQ5X5M82cHYVBK3EHU5uY2YT5XgNns2IE9PA%2Fs8R3f%2Bil6vCKWk4tU6MnzferdpoldpHuNLyTOrte4Ztdm0FVT8Y02xLt6utUzXZO0eaV3kVlmNLSPPhjHVhCccgWQM%2Ftq6vEA%2FHOGdmtif04evhADhhU8i1iKL0amPikulMATOo6xqb3Xlt10qGhxYxjypZHeytZeydNG4OU9B3PD4IxQ1p9UgJTIIPz5wnoFCsMnkDjlwbZ0Ji158q4OjoFoNC9zW%2FXpAXg1wGm%2Fvfxn5qEN6a5mUD3XxakqFOogQLF7yhZGbm2%2FpGGQ6HqE%2BN4qqe1jVuy9%2F%2F07kYznqSbHu4k%2Bvt5bAyVJhIZa4%2ByaaSNtYjQSg8IuM2nmk9JEhuGXsTvjy4rXbau4S1bh7wJUSFIuV8%2F1YFDm9CrKy4q4dv6Es4T9yNRaLZoulRDzHWcZ4wNukEDRgXgp3%2F5CpU0tEJPrM8bzzt7QNLKUTu9mmXQE4pD36RiAlfxmFmIR6Ps6FHVshiWhKRLyXx9Es%2BmvQljDyeGfMN%2FawdkGOpYBwj1dLzfPhFyCnhbYYIkt%2FpOFRPP4S1UOW%2Fd8gFtqVubdmKo9ZhW0ByUONbMFHTEBiO6zVG4N%2BmHx1aQO3N46mu0UZ0MCJ%2Bwv0mwLuCJp%2BBfd3laPZAzpgbU%2BwJhZWIPzR6skoT0rvpGvxOs7sIGRCl%2F8RP4OMZ6JJBkHOZo9hNdfduxkg2%2FU6kGRdoeDwKi9ZqdU8wH%2F&X-Amz-Signature=78dcd9d04c486cc2e819a06a536a81d23832a9b9a14bf7707f58d204d5daa18a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=19eab23f50c4500e&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QX7G5XXV%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032340Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCnosC336W%2BnWi5ekxdXMvWDTouONyciL4h3WJmV07UCwIgWSTjqplKExjinr2V2aJJ8urhB2EPH0%2FUVEwKixLVcXAqlwQImv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLmgFU4%2FRTnZna632yrrA2WXyOVjAuH4mwtM6cRLrtM4a08AMXGOEaGE3pg1OCmgjgDjv%2BYqqD1rLFq6l2TyuzJJpMq0%2FkEU9jFYi8ZGUVRumSdlOQoFEaGAISg3XCcLkyiA%2FqNtxLOQ5X5M82cHYVBK3EHU5uY2YT5XgNns2IE9PA%2Fs8R3f%2Bil6vCKWk4tU6MnzferdpoldpHuNLyTOrte4Ztdm0FVT8Y02xLt6utUzXZO0eaV3kVlmNLSPPhjHVhCccgWQM%2Ftq6vEA%2FHOGdmtif04evhADhhU8i1iKL0amPikulMATOo6xqb3Xlt10qGhxYxjypZHeytZeydNG4OU9B3PD4IxQ1p9UgJTIIPz5wnoFCsMnkDjlwbZ0Ji158q4OjoFoNC9zW%2FXpAXg1wGm%2Fvfxn5qEN6a5mUD3XxakqFOogQLF7yhZGbm2%2FpGGQ6HqE%2BN4qqe1jVuy9%2F%2F07kYznqSbHu4k%2Bvt5bAyVJhIZa4%2ByaaSNtYjQSg8IuM2nmk9JEhuGXsTvjy4rXbau4S1bh7wJUSFIuV8%2F1YFDm9CrKy4q4dv6Es4T9yNRaLZoulRDzHWcZ4wNukEDRgXgp3%2F5CpU0tEJPrM8bzzt7QNLKUTu9mmXQE4pD36RiAlfxmFmIR6Ps6FHVshiWhKRLyXx9Es%2BmvQljDyeGfMN%2FawdkGOpYBwj1dLzfPhFyCnhbYYIkt%2FpOFRPP4S1UOW%2Fd8gFtqVubdmKo9ZhW0ByUONbMFHTEBiO6zVG4N%2BmHx1aQO3N46mu0UZ0MCJ%2Bwv0mwLuCJp%2BBfd3laPZAzpgbU%2BwJhZWIPzR6skoT0rvpGvxOs7sIGRCl%2F8RP4OMZ6JJBkHOZo9hNdfduxkg2%2FU6kGRdoeDwKi9ZqdU8wH%2F&X-Amz-Signature=54c04524a9d86f93539bdbcd5ce2a2822d0fef3d8142fda1258e8ea8dcb462c3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c1c4f02e8cff03e1&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QX7G5XXV%2F20261227%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261227T032340Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCnosC336W%2BnWi5ekxdXMvWDTouONyciL4h3WJmV07UCwIgWSTjqplKExjinr2V2aJJ8urhB2EPH0%2FUVEwKixLVcXAqlwQImv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLmgFU4%2FRTnZna632yrrA2WXyOVjAuH4mwtM6cRLrtM4a08AMXGOEaGE3pg1OCmgjgDjv%2BYqqD1rLFq6l2TyuzJJpMq0%2FkEU9jFYi8ZGUVRumSdlOQoFEaGAISg3XCcLkyiA%2FqNtxLOQ5X5M82cHYVBK3EHU5uY2YT5XgNns2IE9PA%2Fs8R3f%2Bil6vCKWk4tU6MnzferdpoldpHuNLyTOrte4Ztdm0FVT8Y02xLt6utUzXZO0eaV3kVlmNLSPPhjHVhCccgWQM%2Ftq6vEA%2FHOGdmtif04evhADhhU8i1iKL0amPikulMATOo6xqb3Xlt10qGhxYxjypZHeytZeydNG4OU9B3PD4IxQ1p9UgJTIIPz5wnoFCsMnkDjlwbZ0Ji158q4OjoFoNC9zW%2FXpAXg1wGm%2Fvfxn5qEN6a5mUD3XxakqFOogQLF7yhZGbm2%2FpGGQ6HqE%2BN4qqe1jVuy9%2F%2F07kYznqSbHu4k%2Bvt5bAyVJhIZa4%2ByaaSNtYjQSg8IuM2nmk9JEhuGXsTvjy4rXbau4S1bh7wJUSFIuV8%2F1YFDm9CrKy4q4dv6Es4T9yNRaLZoulRDzHWcZ4wNukEDRgXgp3%2F5CpU0tEJPrM8bzzt7QNLKUTu9mmXQE4pD36RiAlfxmFmIR6Ps6FHVshiWhKRLyXx9Es%2BmvQljDyeGfMN%2FawdkGOpYBwj1dLzfPhFyCnhbYYIkt%2FpOFRPP4S1UOW%2Fd8gFtqVubdmKo9ZhW0ByUONbMFHTEBiO6zVG4N%2BmHx1aQO3N46mu0UZ0MCJ%2Bwv0mwLuCJp%2BBfd3laPZAzpgbU%2BwJhZWIPzR6skoT0rvpGvxOs7sIGRCl%2F8RP4OMZ6JJBkHOZo9hNdfduxkg2%2FU6kGRdoeDwKi9ZqdU8wH%2F&X-Amz-Signature=7acc6999c65f17df8a5091c279f269a7c2fa864ac1351453af363481872bea67&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c6e5f1f8d89d906c&x-notion-source=api)
