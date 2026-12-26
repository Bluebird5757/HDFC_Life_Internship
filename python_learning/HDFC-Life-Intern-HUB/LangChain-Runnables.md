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
fetched_at: '2026-12-26T03:48:27.903Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V2RPJ3SA%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034822Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGDVZ2NRZ72%2FzIH43wStujbA%2FXiXEXqU6bCFhX6InsDtAiEAperNzADlJB5Ag%2BFOneDFzXfvem%2FUvhULA6v%2Fauxa7QwqlwQIhP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCIGDe9HVp2SkFFlIyrrA4V0910T7knSMepB%2B5oNgGXVJADByqxXb85t1LkyIHkQX8%2BpVygz28s8STSA%2BFcutUQysoqnQE6kYxV9nzgkoh3YUaHukfUDglGWMPRrtJnyTKXUEVz89jm0E0XXlsVjNviTcNaycMacjPDloClaHoi91BfX%2FE6QUY6RFKWnU1paORCcdQwMXwFKvwB4%2FGNkL%2BjUc57LTIgjoTcNF9pJkcR1D4IaE4%2BJ2tXH%2F2p0o6Dyzjq0fzmwfe3vQPPPASfrb9n2XdQGDN2NroU9EgwThWH%2BqzscpsHjufIVOdkfGyYqqxiNHUU%2ByL%2BbeUEnaC4oJDBTOt9YOo12lcT16vP3rVdjjyRZ0ZazRWP7YQw3obbVK27w3d8I7oOV11JQKJbkBGc46YJ%2BTpWbP3UKscnCFIpPfuUjA%2B5oRyEhZ2Iv9W%2FP9JgJL7KS7qivUrg22YZOwr3vdXktBKNMhiTlBGCPEAjC2sDPD%2FN%2ByJaKTAVQUcr%2BarmiYMZJLG4Oi58KBp8W6ZaW%2Bae2mCF5CiEkSF%2B98lH8WlijSUqStMGtYp0F0v0NLCw0BSg66K8qwfMAvLWpt7QtHxSC2s9H%2FdXINaE4mfdGqR1cMQvGFU8F%2BCt7%2FOfs0Ym14wwMTgaXydB%2F%2BfCHICrqmKstfSofsym9MIjmvNkGOpYB4anE9YoPugXp5hUXz0q4Hz%2FjvahoyQuT%2Fisi9Bvr2jhtPytLUEp8ONSHavvTSKjG4rEUlNKkWOIRNOkhQOtbEErOqdXKSC5QMj052Yz23q%2Bp%2BHriKmgoN5QGj9FM4av9xRCmmnUIt4uGns%2Biaca9A89TzzdT1FXahwkJrKjzyk1PLhqpA%2FfzpatR%2FD2N7LfNtipPP8X9&X-Amz-Signature=ad87f1f7f273a8b9e58bd191fe48ef2e986b2ca7617ab1bbb5912299dcf38804&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d4f28d2fa6dea297&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V2RPJ3SA%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034822Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGDVZ2NRZ72%2FzIH43wStujbA%2FXiXEXqU6bCFhX6InsDtAiEAperNzADlJB5Ag%2BFOneDFzXfvem%2FUvhULA6v%2Fauxa7QwqlwQIhP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCIGDe9HVp2SkFFlIyrrA4V0910T7knSMepB%2B5oNgGXVJADByqxXb85t1LkyIHkQX8%2BpVygz28s8STSA%2BFcutUQysoqnQE6kYxV9nzgkoh3YUaHukfUDglGWMPRrtJnyTKXUEVz89jm0E0XXlsVjNviTcNaycMacjPDloClaHoi91BfX%2FE6QUY6RFKWnU1paORCcdQwMXwFKvwB4%2FGNkL%2BjUc57LTIgjoTcNF9pJkcR1D4IaE4%2BJ2tXH%2F2p0o6Dyzjq0fzmwfe3vQPPPASfrb9n2XdQGDN2NroU9EgwThWH%2BqzscpsHjufIVOdkfGyYqqxiNHUU%2ByL%2BbeUEnaC4oJDBTOt9YOo12lcT16vP3rVdjjyRZ0ZazRWP7YQw3obbVK27w3d8I7oOV11JQKJbkBGc46YJ%2BTpWbP3UKscnCFIpPfuUjA%2B5oRyEhZ2Iv9W%2FP9JgJL7KS7qivUrg22YZOwr3vdXktBKNMhiTlBGCPEAjC2sDPD%2FN%2ByJaKTAVQUcr%2BarmiYMZJLG4Oi58KBp8W6ZaW%2Bae2mCF5CiEkSF%2B98lH8WlijSUqStMGtYp0F0v0NLCw0BSg66K8qwfMAvLWpt7QtHxSC2s9H%2FdXINaE4mfdGqR1cMQvGFU8F%2BCt7%2FOfs0Ym14wwMTgaXydB%2F%2BfCHICrqmKstfSofsym9MIjmvNkGOpYB4anE9YoPugXp5hUXz0q4Hz%2FjvahoyQuT%2Fisi9Bvr2jhtPytLUEp8ONSHavvTSKjG4rEUlNKkWOIRNOkhQOtbEErOqdXKSC5QMj052Yz23q%2Bp%2BHriKmgoN5QGj9FM4av9xRCmmnUIt4uGns%2Biaca9A89TzzdT1FXahwkJrKjzyk1PLhqpA%2FfzpatR%2FD2N7LfNtipPP8X9&X-Amz-Signature=2c525471c0018d348d573a2909743f5eed7c85ec703b52cc36e06c2fcd019986&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e35ab40920921f70&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V2RPJ3SA%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034822Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGDVZ2NRZ72%2FzIH43wStujbA%2FXiXEXqU6bCFhX6InsDtAiEAperNzADlJB5Ag%2BFOneDFzXfvem%2FUvhULA6v%2Fauxa7QwqlwQIhP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCIGDe9HVp2SkFFlIyrrA4V0910T7knSMepB%2B5oNgGXVJADByqxXb85t1LkyIHkQX8%2BpVygz28s8STSA%2BFcutUQysoqnQE6kYxV9nzgkoh3YUaHukfUDglGWMPRrtJnyTKXUEVz89jm0E0XXlsVjNviTcNaycMacjPDloClaHoi91BfX%2FE6QUY6RFKWnU1paORCcdQwMXwFKvwB4%2FGNkL%2BjUc57LTIgjoTcNF9pJkcR1D4IaE4%2BJ2tXH%2F2p0o6Dyzjq0fzmwfe3vQPPPASfrb9n2XdQGDN2NroU9EgwThWH%2BqzscpsHjufIVOdkfGyYqqxiNHUU%2ByL%2BbeUEnaC4oJDBTOt9YOo12lcT16vP3rVdjjyRZ0ZazRWP7YQw3obbVK27w3d8I7oOV11JQKJbkBGc46YJ%2BTpWbP3UKscnCFIpPfuUjA%2B5oRyEhZ2Iv9W%2FP9JgJL7KS7qivUrg22YZOwr3vdXktBKNMhiTlBGCPEAjC2sDPD%2FN%2ByJaKTAVQUcr%2BarmiYMZJLG4Oi58KBp8W6ZaW%2Bae2mCF5CiEkSF%2B98lH8WlijSUqStMGtYp0F0v0NLCw0BSg66K8qwfMAvLWpt7QtHxSC2s9H%2FdXINaE4mfdGqR1cMQvGFU8F%2BCt7%2FOfs0Ym14wwMTgaXydB%2F%2BfCHICrqmKstfSofsym9MIjmvNkGOpYB4anE9YoPugXp5hUXz0q4Hz%2FjvahoyQuT%2Fisi9Bvr2jhtPytLUEp8ONSHavvTSKjG4rEUlNKkWOIRNOkhQOtbEErOqdXKSC5QMj052Yz23q%2Bp%2BHriKmgoN5QGj9FM4av9xRCmmnUIt4uGns%2Biaca9A89TzzdT1FXahwkJrKjzyk1PLhqpA%2FfzpatR%2FD2N7LfNtipPP8X9&X-Amz-Signature=d02c221099589145cf6dafb589eea20dda13b102c605dd6d68b7e3139c39d44a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c4407391ee8f6534&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V2RPJ3SA%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034822Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGDVZ2NRZ72%2FzIH43wStujbA%2FXiXEXqU6bCFhX6InsDtAiEAperNzADlJB5Ag%2BFOneDFzXfvem%2FUvhULA6v%2Fauxa7QwqlwQIhP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCIGDe9HVp2SkFFlIyrrA4V0910T7knSMepB%2B5oNgGXVJADByqxXb85t1LkyIHkQX8%2BpVygz28s8STSA%2BFcutUQysoqnQE6kYxV9nzgkoh3YUaHukfUDglGWMPRrtJnyTKXUEVz89jm0E0XXlsVjNviTcNaycMacjPDloClaHoi91BfX%2FE6QUY6RFKWnU1paORCcdQwMXwFKvwB4%2FGNkL%2BjUc57LTIgjoTcNF9pJkcR1D4IaE4%2BJ2tXH%2F2p0o6Dyzjq0fzmwfe3vQPPPASfrb9n2XdQGDN2NroU9EgwThWH%2BqzscpsHjufIVOdkfGyYqqxiNHUU%2ByL%2BbeUEnaC4oJDBTOt9YOo12lcT16vP3rVdjjyRZ0ZazRWP7YQw3obbVK27w3d8I7oOV11JQKJbkBGc46YJ%2BTpWbP3UKscnCFIpPfuUjA%2B5oRyEhZ2Iv9W%2FP9JgJL7KS7qivUrg22YZOwr3vdXktBKNMhiTlBGCPEAjC2sDPD%2FN%2ByJaKTAVQUcr%2BarmiYMZJLG4Oi58KBp8W6ZaW%2Bae2mCF5CiEkSF%2B98lH8WlijSUqStMGtYp0F0v0NLCw0BSg66K8qwfMAvLWpt7QtHxSC2s9H%2FdXINaE4mfdGqR1cMQvGFU8F%2BCt7%2FOfs0Ym14wwMTgaXydB%2F%2BfCHICrqmKstfSofsym9MIjmvNkGOpYB4anE9YoPugXp5hUXz0q4Hz%2FjvahoyQuT%2Fisi9Bvr2jhtPytLUEp8ONSHavvTSKjG4rEUlNKkWOIRNOkhQOtbEErOqdXKSC5QMj052Yz23q%2Bp%2BHriKmgoN5QGj9FM4av9xRCmmnUIt4uGns%2Biaca9A89TzzdT1FXahwkJrKjzyk1PLhqpA%2FfzpatR%2FD2N7LfNtipPP8X9&X-Amz-Signature=eedf2ea5cbf2fb3e545dbd992c43645b5167ccc09c41deb2ef3a51d2f74decd3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a3fb06dc0630564f&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V2RPJ3SA%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034822Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGDVZ2NRZ72%2FzIH43wStujbA%2FXiXEXqU6bCFhX6InsDtAiEAperNzADlJB5Ag%2BFOneDFzXfvem%2FUvhULA6v%2Fauxa7QwqlwQIhP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCIGDe9HVp2SkFFlIyrrA4V0910T7knSMepB%2B5oNgGXVJADByqxXb85t1LkyIHkQX8%2BpVygz28s8STSA%2BFcutUQysoqnQE6kYxV9nzgkoh3YUaHukfUDglGWMPRrtJnyTKXUEVz89jm0E0XXlsVjNviTcNaycMacjPDloClaHoi91BfX%2FE6QUY6RFKWnU1paORCcdQwMXwFKvwB4%2FGNkL%2BjUc57LTIgjoTcNF9pJkcR1D4IaE4%2BJ2tXH%2F2p0o6Dyzjq0fzmwfe3vQPPPASfrb9n2XdQGDN2NroU9EgwThWH%2BqzscpsHjufIVOdkfGyYqqxiNHUU%2ByL%2BbeUEnaC4oJDBTOt9YOo12lcT16vP3rVdjjyRZ0ZazRWP7YQw3obbVK27w3d8I7oOV11JQKJbkBGc46YJ%2BTpWbP3UKscnCFIpPfuUjA%2B5oRyEhZ2Iv9W%2FP9JgJL7KS7qivUrg22YZOwr3vdXktBKNMhiTlBGCPEAjC2sDPD%2FN%2ByJaKTAVQUcr%2BarmiYMZJLG4Oi58KBp8W6ZaW%2Bae2mCF5CiEkSF%2B98lH8WlijSUqStMGtYp0F0v0NLCw0BSg66K8qwfMAvLWpt7QtHxSC2s9H%2FdXINaE4mfdGqR1cMQvGFU8F%2BCt7%2FOfs0Ym14wwMTgaXydB%2F%2BfCHICrqmKstfSofsym9MIjmvNkGOpYB4anE9YoPugXp5hUXz0q4Hz%2FjvahoyQuT%2Fisi9Bvr2jhtPytLUEp8ONSHavvTSKjG4rEUlNKkWOIRNOkhQOtbEErOqdXKSC5QMj052Yz23q%2Bp%2BHriKmgoN5QGj9FM4av9xRCmmnUIt4uGns%2Biaca9A89TzzdT1FXahwkJrKjzyk1PLhqpA%2FfzpatR%2FD2N7LfNtipPP8X9&X-Amz-Signature=c19fcb875c8c4de72dc7784fa6f623cdba9a36868fdbf2990f6b46a2cc57c525&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9abb18758af2a0d6&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V2RPJ3SA%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034822Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGDVZ2NRZ72%2FzIH43wStujbA%2FXiXEXqU6bCFhX6InsDtAiEAperNzADlJB5Ag%2BFOneDFzXfvem%2FUvhULA6v%2Fauxa7QwqlwQIhP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCIGDe9HVp2SkFFlIyrrA4V0910T7knSMepB%2B5oNgGXVJADByqxXb85t1LkyIHkQX8%2BpVygz28s8STSA%2BFcutUQysoqnQE6kYxV9nzgkoh3YUaHukfUDglGWMPRrtJnyTKXUEVz89jm0E0XXlsVjNviTcNaycMacjPDloClaHoi91BfX%2FE6QUY6RFKWnU1paORCcdQwMXwFKvwB4%2FGNkL%2BjUc57LTIgjoTcNF9pJkcR1D4IaE4%2BJ2tXH%2F2p0o6Dyzjq0fzmwfe3vQPPPASfrb9n2XdQGDN2NroU9EgwThWH%2BqzscpsHjufIVOdkfGyYqqxiNHUU%2ByL%2BbeUEnaC4oJDBTOt9YOo12lcT16vP3rVdjjyRZ0ZazRWP7YQw3obbVK27w3d8I7oOV11JQKJbkBGc46YJ%2BTpWbP3UKscnCFIpPfuUjA%2B5oRyEhZ2Iv9W%2FP9JgJL7KS7qivUrg22YZOwr3vdXktBKNMhiTlBGCPEAjC2sDPD%2FN%2ByJaKTAVQUcr%2BarmiYMZJLG4Oi58KBp8W6ZaW%2Bae2mCF5CiEkSF%2B98lH8WlijSUqStMGtYp0F0v0NLCw0BSg66K8qwfMAvLWpt7QtHxSC2s9H%2FdXINaE4mfdGqR1cMQvGFU8F%2BCt7%2FOfs0Ym14wwMTgaXydB%2F%2BfCHICrqmKstfSofsym9MIjmvNkGOpYB4anE9YoPugXp5hUXz0q4Hz%2FjvahoyQuT%2Fisi9Bvr2jhtPytLUEp8ONSHavvTSKjG4rEUlNKkWOIRNOkhQOtbEErOqdXKSC5QMj052Yz23q%2Bp%2BHriKmgoN5QGj9FM4av9xRCmmnUIt4uGns%2Biaca9A89TzzdT1FXahwkJrKjzyk1PLhqpA%2FfzpatR%2FD2N7LfNtipPP8X9&X-Amz-Signature=61343390ac1f112fb58565e86f16b6b136368014c925feb29fb2120978f1c466&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b59a48d3d402c46e&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V2RPJ3SA%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034822Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGDVZ2NRZ72%2FzIH43wStujbA%2FXiXEXqU6bCFhX6InsDtAiEAperNzADlJB5Ag%2BFOneDFzXfvem%2FUvhULA6v%2Fauxa7QwqlwQIhP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCIGDe9HVp2SkFFlIyrrA4V0910T7knSMepB%2B5oNgGXVJADByqxXb85t1LkyIHkQX8%2BpVygz28s8STSA%2BFcutUQysoqnQE6kYxV9nzgkoh3YUaHukfUDglGWMPRrtJnyTKXUEVz89jm0E0XXlsVjNviTcNaycMacjPDloClaHoi91BfX%2FE6QUY6RFKWnU1paORCcdQwMXwFKvwB4%2FGNkL%2BjUc57LTIgjoTcNF9pJkcR1D4IaE4%2BJ2tXH%2F2p0o6Dyzjq0fzmwfe3vQPPPASfrb9n2XdQGDN2NroU9EgwThWH%2BqzscpsHjufIVOdkfGyYqqxiNHUU%2ByL%2BbeUEnaC4oJDBTOt9YOo12lcT16vP3rVdjjyRZ0ZazRWP7YQw3obbVK27w3d8I7oOV11JQKJbkBGc46YJ%2BTpWbP3UKscnCFIpPfuUjA%2B5oRyEhZ2Iv9W%2FP9JgJL7KS7qivUrg22YZOwr3vdXktBKNMhiTlBGCPEAjC2sDPD%2FN%2ByJaKTAVQUcr%2BarmiYMZJLG4Oi58KBp8W6ZaW%2Bae2mCF5CiEkSF%2B98lH8WlijSUqStMGtYp0F0v0NLCw0BSg66K8qwfMAvLWpt7QtHxSC2s9H%2FdXINaE4mfdGqR1cMQvGFU8F%2BCt7%2FOfs0Ym14wwMTgaXydB%2F%2BfCHICrqmKstfSofsym9MIjmvNkGOpYB4anE9YoPugXp5hUXz0q4Hz%2FjvahoyQuT%2Fisi9Bvr2jhtPytLUEp8ONSHavvTSKjG4rEUlNKkWOIRNOkhQOtbEErOqdXKSC5QMj052Yz23q%2Bp%2BHriKmgoN5QGj9FM4av9xRCmmnUIt4uGns%2Biaca9A89TzzdT1FXahwkJrKjzyk1PLhqpA%2FfzpatR%2FD2N7LfNtipPP8X9&X-Amz-Signature=d7032df7d6d4d422d50788ba5fb72da5fe88a272560bbf57bb5304d66e2c54f9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=919de6dd572b814a&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V2RPJ3SA%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034822Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGDVZ2NRZ72%2FzIH43wStujbA%2FXiXEXqU6bCFhX6InsDtAiEAperNzADlJB5Ag%2BFOneDFzXfvem%2FUvhULA6v%2Fauxa7QwqlwQIhP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCIGDe9HVp2SkFFlIyrrA4V0910T7knSMepB%2B5oNgGXVJADByqxXb85t1LkyIHkQX8%2BpVygz28s8STSA%2BFcutUQysoqnQE6kYxV9nzgkoh3YUaHukfUDglGWMPRrtJnyTKXUEVz89jm0E0XXlsVjNviTcNaycMacjPDloClaHoi91BfX%2FE6QUY6RFKWnU1paORCcdQwMXwFKvwB4%2FGNkL%2BjUc57LTIgjoTcNF9pJkcR1D4IaE4%2BJ2tXH%2F2p0o6Dyzjq0fzmwfe3vQPPPASfrb9n2XdQGDN2NroU9EgwThWH%2BqzscpsHjufIVOdkfGyYqqxiNHUU%2ByL%2BbeUEnaC4oJDBTOt9YOo12lcT16vP3rVdjjyRZ0ZazRWP7YQw3obbVK27w3d8I7oOV11JQKJbkBGc46YJ%2BTpWbP3UKscnCFIpPfuUjA%2B5oRyEhZ2Iv9W%2FP9JgJL7KS7qivUrg22YZOwr3vdXktBKNMhiTlBGCPEAjC2sDPD%2FN%2ByJaKTAVQUcr%2BarmiYMZJLG4Oi58KBp8W6ZaW%2Bae2mCF5CiEkSF%2B98lH8WlijSUqStMGtYp0F0v0NLCw0BSg66K8qwfMAvLWpt7QtHxSC2s9H%2FdXINaE4mfdGqR1cMQvGFU8F%2BCt7%2FOfs0Ym14wwMTgaXydB%2F%2BfCHICrqmKstfSofsym9MIjmvNkGOpYB4anE9YoPugXp5hUXz0q4Hz%2FjvahoyQuT%2Fisi9Bvr2jhtPytLUEp8ONSHavvTSKjG4rEUlNKkWOIRNOkhQOtbEErOqdXKSC5QMj052Yz23q%2Bp%2BHriKmgoN5QGj9FM4av9xRCmmnUIt4uGns%2Biaca9A89TzzdT1FXahwkJrKjzyk1PLhqpA%2FfzpatR%2FD2N7LfNtipPP8X9&X-Amz-Signature=32fec23aea1a7ba79f1856889c927c3e2ec9b4fae8acf90837bf72164372d2b0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ce993e07679164db&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466V2RPJ3SA%2F20261226%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261226T034822Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELz%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGDVZ2NRZ72%2FzIH43wStujbA%2FXiXEXqU6bCFhX6InsDtAiEAperNzADlJB5Ag%2BFOneDFzXfvem%2FUvhULA6v%2Fauxa7QwqlwQIhP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCIGDe9HVp2SkFFlIyrrA4V0910T7knSMepB%2B5oNgGXVJADByqxXb85t1LkyIHkQX8%2BpVygz28s8STSA%2BFcutUQysoqnQE6kYxV9nzgkoh3YUaHukfUDglGWMPRrtJnyTKXUEVz89jm0E0XXlsVjNviTcNaycMacjPDloClaHoi91BfX%2FE6QUY6RFKWnU1paORCcdQwMXwFKvwB4%2FGNkL%2BjUc57LTIgjoTcNF9pJkcR1D4IaE4%2BJ2tXH%2F2p0o6Dyzjq0fzmwfe3vQPPPASfrb9n2XdQGDN2NroU9EgwThWH%2BqzscpsHjufIVOdkfGyYqqxiNHUU%2ByL%2BbeUEnaC4oJDBTOt9YOo12lcT16vP3rVdjjyRZ0ZazRWP7YQw3obbVK27w3d8I7oOV11JQKJbkBGc46YJ%2BTpWbP3UKscnCFIpPfuUjA%2B5oRyEhZ2Iv9W%2FP9JgJL7KS7qivUrg22YZOwr3vdXktBKNMhiTlBGCPEAjC2sDPD%2FN%2ByJaKTAVQUcr%2BarmiYMZJLG4Oi58KBp8W6ZaW%2Bae2mCF5CiEkSF%2B98lH8WlijSUqStMGtYp0F0v0NLCw0BSg66K8qwfMAvLWpt7QtHxSC2s9H%2FdXINaE4mfdGqR1cMQvGFU8F%2BCt7%2FOfs0Ym14wwMTgaXydB%2F%2BfCHICrqmKstfSofsym9MIjmvNkGOpYB4anE9YoPugXp5hUXz0q4Hz%2FjvahoyQuT%2Fisi9Bvr2jhtPytLUEp8ONSHavvTSKjG4rEUlNKkWOIRNOkhQOtbEErOqdXKSC5QMj052Yz23q%2Bp%2BHriKmgoN5QGj9FM4av9xRCmmnUIt4uGns%2Biaca9A89TzzdT1FXahwkJrKjzyk1PLhqpA%2FfzpatR%2FD2N7LfNtipPP8X9&X-Amz-Signature=67a0322e4fedd53a6c0ed17b942c1c2a2342b03a3a3c888626d0c58d56bb3e92&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=537a76983b8c256e&x-notion-source=api)
