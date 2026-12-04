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
fetched_at: '2026-12-04T12:00:55.487Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VGEIBE27%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120050Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIC6CKBhJrdf7%2BREJnEbL0Vw4TOSf02Xuk5snZcvBfINZAiEAx%2FqwpTX7MnqlOq%2FCyegfXhyhHaopo%2BpScB3JQE%2F%2BdAUq%2FwMIexAAGgw2Mzc0MjMxODM4MDUiDGGSXIwMzkxLCKTAZSrcA3L2a3FLKOvo5K5wKVvP18h8OiNT2iZ0a5nLp01IfTNmmdg0EzZdRG0xoL%2FaZRq8frojiPYs5s0rWAJKGVS00YjWU1%2BVrB83nVEjQE9HwsQg%2Bwm9SCawKl5AzEX2wstgKyx%2BrZtooahfB%2BmRJadeJfv8bc32v%2FZDkCGX82H0%2FUfbZwopV1pA28Rnrt7%2Bnd7GH6sqRG2MDzUN%2Fz2Vap1HdNGUsLGxZgS6WZ0NUegBvoE8SROIEPDFYVu7TVV2Y53h7D8mjbTJU%2BGJD8%2FJTygnkrKBkv0%2Fh69iXv7B3Y9jwwcg7Zgac5fTWsrHpLp356Nl8UVZn8PVM29sxmxQCtwFCZNqwk%2FCVj5A9yov7sfBSg%2BeiTuEX5QucXaNOAI7OMo2BxNA%2FD1N7Ivl2MeOlq5mC09DIvtVZsH8VM560rqWCMhwKsqDimX2CermMek1NpaMfq9uf1YsPYl7sOI5rkDJbWWwifpoLPAMOekeOt4vxqB%2FhBhRZU41Di1LtdZDEt%2BsI1UptnaC2KfUp7vEVOL0eY8TznYy57unT6eY%2BGl%2Bn0k4kzt%2B81Csy2q8f839nu1jz21RA5DpGlWi3ylQrYKtGsH0ZgnpJBgBrq3kidWiPVBXtIMd1ZLUFaNW%2FMTlMK6uytgGOqUBdh7%2FMoDYZh3DVsH11icHH%2B455QiVQ0ZpJOcTPX326LR79FdO4sQOjTEOTLWoFTB5IWXVjYrBVkZBJmIAo0o5qx%2FGAONCI%2BG7GZvCNjWgZvUp1L2Jmwq83PtNRTcVrP8ZmsExQFwt3E1CNjSRgYVz3cy21B7RRtBmPLLpOSrllxmbEXiyZotIxlzDQb%2BfpaqaxExWoG4YVh3IvZdiw5lVXx0qNhA2&X-Amz-Signature=57f84bfa3cb4532a1f41558f186e8ba63d657f044503775a8c6855b47057c41b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VGEIBE27%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120050Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIC6CKBhJrdf7%2BREJnEbL0Vw4TOSf02Xuk5snZcvBfINZAiEAx%2FqwpTX7MnqlOq%2FCyegfXhyhHaopo%2BpScB3JQE%2F%2BdAUq%2FwMIexAAGgw2Mzc0MjMxODM4MDUiDGGSXIwMzkxLCKTAZSrcA3L2a3FLKOvo5K5wKVvP18h8OiNT2iZ0a5nLp01IfTNmmdg0EzZdRG0xoL%2FaZRq8frojiPYs5s0rWAJKGVS00YjWU1%2BVrB83nVEjQE9HwsQg%2Bwm9SCawKl5AzEX2wstgKyx%2BrZtooahfB%2BmRJadeJfv8bc32v%2FZDkCGX82H0%2FUfbZwopV1pA28Rnrt7%2Bnd7GH6sqRG2MDzUN%2Fz2Vap1HdNGUsLGxZgS6WZ0NUegBvoE8SROIEPDFYVu7TVV2Y53h7D8mjbTJU%2BGJD8%2FJTygnkrKBkv0%2Fh69iXv7B3Y9jwwcg7Zgac5fTWsrHpLp356Nl8UVZn8PVM29sxmxQCtwFCZNqwk%2FCVj5A9yov7sfBSg%2BeiTuEX5QucXaNOAI7OMo2BxNA%2FD1N7Ivl2MeOlq5mC09DIvtVZsH8VM560rqWCMhwKsqDimX2CermMek1NpaMfq9uf1YsPYl7sOI5rkDJbWWwifpoLPAMOekeOt4vxqB%2FhBhRZU41Di1LtdZDEt%2BsI1UptnaC2KfUp7vEVOL0eY8TznYy57unT6eY%2BGl%2Bn0k4kzt%2B81Csy2q8f839nu1jz21RA5DpGlWi3ylQrYKtGsH0ZgnpJBgBrq3kidWiPVBXtIMd1ZLUFaNW%2FMTlMK6uytgGOqUBdh7%2FMoDYZh3DVsH11icHH%2B455QiVQ0ZpJOcTPX326LR79FdO4sQOjTEOTLWoFTB5IWXVjYrBVkZBJmIAo0o5qx%2FGAONCI%2BG7GZvCNjWgZvUp1L2Jmwq83PtNRTcVrP8ZmsExQFwt3E1CNjSRgYVz3cy21B7RRtBmPLLpOSrllxmbEXiyZotIxlzDQb%2BfpaqaxExWoG4YVh3IvZdiw5lVXx0qNhA2&X-Amz-Signature=0d9fa62ad24e9e0050d9d522b4cdea366a3d7a7191d6e7b25369fab76422592d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VGEIBE27%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120050Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIC6CKBhJrdf7%2BREJnEbL0Vw4TOSf02Xuk5snZcvBfINZAiEAx%2FqwpTX7MnqlOq%2FCyegfXhyhHaopo%2BpScB3JQE%2F%2BdAUq%2FwMIexAAGgw2Mzc0MjMxODM4MDUiDGGSXIwMzkxLCKTAZSrcA3L2a3FLKOvo5K5wKVvP18h8OiNT2iZ0a5nLp01IfTNmmdg0EzZdRG0xoL%2FaZRq8frojiPYs5s0rWAJKGVS00YjWU1%2BVrB83nVEjQE9HwsQg%2Bwm9SCawKl5AzEX2wstgKyx%2BrZtooahfB%2BmRJadeJfv8bc32v%2FZDkCGX82H0%2FUfbZwopV1pA28Rnrt7%2Bnd7GH6sqRG2MDzUN%2Fz2Vap1HdNGUsLGxZgS6WZ0NUegBvoE8SROIEPDFYVu7TVV2Y53h7D8mjbTJU%2BGJD8%2FJTygnkrKBkv0%2Fh69iXv7B3Y9jwwcg7Zgac5fTWsrHpLp356Nl8UVZn8PVM29sxmxQCtwFCZNqwk%2FCVj5A9yov7sfBSg%2BeiTuEX5QucXaNOAI7OMo2BxNA%2FD1N7Ivl2MeOlq5mC09DIvtVZsH8VM560rqWCMhwKsqDimX2CermMek1NpaMfq9uf1YsPYl7sOI5rkDJbWWwifpoLPAMOekeOt4vxqB%2FhBhRZU41Di1LtdZDEt%2BsI1UptnaC2KfUp7vEVOL0eY8TznYy57unT6eY%2BGl%2Bn0k4kzt%2B81Csy2q8f839nu1jz21RA5DpGlWi3ylQrYKtGsH0ZgnpJBgBrq3kidWiPVBXtIMd1ZLUFaNW%2FMTlMK6uytgGOqUBdh7%2FMoDYZh3DVsH11icHH%2B455QiVQ0ZpJOcTPX326LR79FdO4sQOjTEOTLWoFTB5IWXVjYrBVkZBJmIAo0o5qx%2FGAONCI%2BG7GZvCNjWgZvUp1L2Jmwq83PtNRTcVrP8ZmsExQFwt3E1CNjSRgYVz3cy21B7RRtBmPLLpOSrllxmbEXiyZotIxlzDQb%2BfpaqaxExWoG4YVh3IvZdiw5lVXx0qNhA2&X-Amz-Signature=75a31eae34fdeb9abe03395f3c03d59c74d39a54625575fc7188ba6a9c736040&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VGEIBE27%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120050Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIC6CKBhJrdf7%2BREJnEbL0Vw4TOSf02Xuk5snZcvBfINZAiEAx%2FqwpTX7MnqlOq%2FCyegfXhyhHaopo%2BpScB3JQE%2F%2BdAUq%2FwMIexAAGgw2Mzc0MjMxODM4MDUiDGGSXIwMzkxLCKTAZSrcA3L2a3FLKOvo5K5wKVvP18h8OiNT2iZ0a5nLp01IfTNmmdg0EzZdRG0xoL%2FaZRq8frojiPYs5s0rWAJKGVS00YjWU1%2BVrB83nVEjQE9HwsQg%2Bwm9SCawKl5AzEX2wstgKyx%2BrZtooahfB%2BmRJadeJfv8bc32v%2FZDkCGX82H0%2FUfbZwopV1pA28Rnrt7%2Bnd7GH6sqRG2MDzUN%2Fz2Vap1HdNGUsLGxZgS6WZ0NUegBvoE8SROIEPDFYVu7TVV2Y53h7D8mjbTJU%2BGJD8%2FJTygnkrKBkv0%2Fh69iXv7B3Y9jwwcg7Zgac5fTWsrHpLp356Nl8UVZn8PVM29sxmxQCtwFCZNqwk%2FCVj5A9yov7sfBSg%2BeiTuEX5QucXaNOAI7OMo2BxNA%2FD1N7Ivl2MeOlq5mC09DIvtVZsH8VM560rqWCMhwKsqDimX2CermMek1NpaMfq9uf1YsPYl7sOI5rkDJbWWwifpoLPAMOekeOt4vxqB%2FhBhRZU41Di1LtdZDEt%2BsI1UptnaC2KfUp7vEVOL0eY8TznYy57unT6eY%2BGl%2Bn0k4kzt%2B81Csy2q8f839nu1jz21RA5DpGlWi3ylQrYKtGsH0ZgnpJBgBrq3kidWiPVBXtIMd1ZLUFaNW%2FMTlMK6uytgGOqUBdh7%2FMoDYZh3DVsH11icHH%2B455QiVQ0ZpJOcTPX326LR79FdO4sQOjTEOTLWoFTB5IWXVjYrBVkZBJmIAo0o5qx%2FGAONCI%2BG7GZvCNjWgZvUp1L2Jmwq83PtNRTcVrP8ZmsExQFwt3E1CNjSRgYVz3cy21B7RRtBmPLLpOSrllxmbEXiyZotIxlzDQb%2BfpaqaxExWoG4YVh3IvZdiw5lVXx0qNhA2&X-Amz-Signature=0e09ecc6b2f17f54df68d22e47fd9e10c05278c74524ffaca50ed29bd8f6f10f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VGEIBE27%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120050Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIC6CKBhJrdf7%2BREJnEbL0Vw4TOSf02Xuk5snZcvBfINZAiEAx%2FqwpTX7MnqlOq%2FCyegfXhyhHaopo%2BpScB3JQE%2F%2BdAUq%2FwMIexAAGgw2Mzc0MjMxODM4MDUiDGGSXIwMzkxLCKTAZSrcA3L2a3FLKOvo5K5wKVvP18h8OiNT2iZ0a5nLp01IfTNmmdg0EzZdRG0xoL%2FaZRq8frojiPYs5s0rWAJKGVS00YjWU1%2BVrB83nVEjQE9HwsQg%2Bwm9SCawKl5AzEX2wstgKyx%2BrZtooahfB%2BmRJadeJfv8bc32v%2FZDkCGX82H0%2FUfbZwopV1pA28Rnrt7%2Bnd7GH6sqRG2MDzUN%2Fz2Vap1HdNGUsLGxZgS6WZ0NUegBvoE8SROIEPDFYVu7TVV2Y53h7D8mjbTJU%2BGJD8%2FJTygnkrKBkv0%2Fh69iXv7B3Y9jwwcg7Zgac5fTWsrHpLp356Nl8UVZn8PVM29sxmxQCtwFCZNqwk%2FCVj5A9yov7sfBSg%2BeiTuEX5QucXaNOAI7OMo2BxNA%2FD1N7Ivl2MeOlq5mC09DIvtVZsH8VM560rqWCMhwKsqDimX2CermMek1NpaMfq9uf1YsPYl7sOI5rkDJbWWwifpoLPAMOekeOt4vxqB%2FhBhRZU41Di1LtdZDEt%2BsI1UptnaC2KfUp7vEVOL0eY8TznYy57unT6eY%2BGl%2Bn0k4kzt%2B81Csy2q8f839nu1jz21RA5DpGlWi3ylQrYKtGsH0ZgnpJBgBrq3kidWiPVBXtIMd1ZLUFaNW%2FMTlMK6uytgGOqUBdh7%2FMoDYZh3DVsH11icHH%2B455QiVQ0ZpJOcTPX326LR79FdO4sQOjTEOTLWoFTB5IWXVjYrBVkZBJmIAo0o5qx%2FGAONCI%2BG7GZvCNjWgZvUp1L2Jmwq83PtNRTcVrP8ZmsExQFwt3E1CNjSRgYVz3cy21B7RRtBmPLLpOSrllxmbEXiyZotIxlzDQb%2BfpaqaxExWoG4YVh3IvZdiw5lVXx0qNhA2&X-Amz-Signature=2b912826c04eb7776371471b67ba17b91a0c68617707ad589f9f9330993ebea8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VGEIBE27%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120050Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIC6CKBhJrdf7%2BREJnEbL0Vw4TOSf02Xuk5snZcvBfINZAiEAx%2FqwpTX7MnqlOq%2FCyegfXhyhHaopo%2BpScB3JQE%2F%2BdAUq%2FwMIexAAGgw2Mzc0MjMxODM4MDUiDGGSXIwMzkxLCKTAZSrcA3L2a3FLKOvo5K5wKVvP18h8OiNT2iZ0a5nLp01IfTNmmdg0EzZdRG0xoL%2FaZRq8frojiPYs5s0rWAJKGVS00YjWU1%2BVrB83nVEjQE9HwsQg%2Bwm9SCawKl5AzEX2wstgKyx%2BrZtooahfB%2BmRJadeJfv8bc32v%2FZDkCGX82H0%2FUfbZwopV1pA28Rnrt7%2Bnd7GH6sqRG2MDzUN%2Fz2Vap1HdNGUsLGxZgS6WZ0NUegBvoE8SROIEPDFYVu7TVV2Y53h7D8mjbTJU%2BGJD8%2FJTygnkrKBkv0%2Fh69iXv7B3Y9jwwcg7Zgac5fTWsrHpLp356Nl8UVZn8PVM29sxmxQCtwFCZNqwk%2FCVj5A9yov7sfBSg%2BeiTuEX5QucXaNOAI7OMo2BxNA%2FD1N7Ivl2MeOlq5mC09DIvtVZsH8VM560rqWCMhwKsqDimX2CermMek1NpaMfq9uf1YsPYl7sOI5rkDJbWWwifpoLPAMOekeOt4vxqB%2FhBhRZU41Di1LtdZDEt%2BsI1UptnaC2KfUp7vEVOL0eY8TznYy57unT6eY%2BGl%2Bn0k4kzt%2B81Csy2q8f839nu1jz21RA5DpGlWi3ylQrYKtGsH0ZgnpJBgBrq3kidWiPVBXtIMd1ZLUFaNW%2FMTlMK6uytgGOqUBdh7%2FMoDYZh3DVsH11icHH%2B455QiVQ0ZpJOcTPX326LR79FdO4sQOjTEOTLWoFTB5IWXVjYrBVkZBJmIAo0o5qx%2FGAONCI%2BG7GZvCNjWgZvUp1L2Jmwq83PtNRTcVrP8ZmsExQFwt3E1CNjSRgYVz3cy21B7RRtBmPLLpOSrllxmbEXiyZotIxlzDQb%2BfpaqaxExWoG4YVh3IvZdiw5lVXx0qNhA2&X-Amz-Signature=8303a5421c92c214027058d5d6c66509ddc245b8de5664499adadb32b9afaeb1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VGEIBE27%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120050Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIC6CKBhJrdf7%2BREJnEbL0Vw4TOSf02Xuk5snZcvBfINZAiEAx%2FqwpTX7MnqlOq%2FCyegfXhyhHaopo%2BpScB3JQE%2F%2BdAUq%2FwMIexAAGgw2Mzc0MjMxODM4MDUiDGGSXIwMzkxLCKTAZSrcA3L2a3FLKOvo5K5wKVvP18h8OiNT2iZ0a5nLp01IfTNmmdg0EzZdRG0xoL%2FaZRq8frojiPYs5s0rWAJKGVS00YjWU1%2BVrB83nVEjQE9HwsQg%2Bwm9SCawKl5AzEX2wstgKyx%2BrZtooahfB%2BmRJadeJfv8bc32v%2FZDkCGX82H0%2FUfbZwopV1pA28Rnrt7%2Bnd7GH6sqRG2MDzUN%2Fz2Vap1HdNGUsLGxZgS6WZ0NUegBvoE8SROIEPDFYVu7TVV2Y53h7D8mjbTJU%2BGJD8%2FJTygnkrKBkv0%2Fh69iXv7B3Y9jwwcg7Zgac5fTWsrHpLp356Nl8UVZn8PVM29sxmxQCtwFCZNqwk%2FCVj5A9yov7sfBSg%2BeiTuEX5QucXaNOAI7OMo2BxNA%2FD1N7Ivl2MeOlq5mC09DIvtVZsH8VM560rqWCMhwKsqDimX2CermMek1NpaMfq9uf1YsPYl7sOI5rkDJbWWwifpoLPAMOekeOt4vxqB%2FhBhRZU41Di1LtdZDEt%2BsI1UptnaC2KfUp7vEVOL0eY8TznYy57unT6eY%2BGl%2Bn0k4kzt%2B81Csy2q8f839nu1jz21RA5DpGlWi3ylQrYKtGsH0ZgnpJBgBrq3kidWiPVBXtIMd1ZLUFaNW%2FMTlMK6uytgGOqUBdh7%2FMoDYZh3DVsH11icHH%2B455QiVQ0ZpJOcTPX326LR79FdO4sQOjTEOTLWoFTB5IWXVjYrBVkZBJmIAo0o5qx%2FGAONCI%2BG7GZvCNjWgZvUp1L2Jmwq83PtNRTcVrP8ZmsExQFwt3E1CNjSRgYVz3cy21B7RRtBmPLLpOSrllxmbEXiyZotIxlzDQb%2BfpaqaxExWoG4YVh3IvZdiw5lVXx0qNhA2&X-Amz-Signature=47ea4060771383d20ccf96ac19f3913801ad4a1e609ae395e5ecd43c80227fe4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VGEIBE27%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120050Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIC6CKBhJrdf7%2BREJnEbL0Vw4TOSf02Xuk5snZcvBfINZAiEAx%2FqwpTX7MnqlOq%2FCyegfXhyhHaopo%2BpScB3JQE%2F%2BdAUq%2FwMIexAAGgw2Mzc0MjMxODM4MDUiDGGSXIwMzkxLCKTAZSrcA3L2a3FLKOvo5K5wKVvP18h8OiNT2iZ0a5nLp01IfTNmmdg0EzZdRG0xoL%2FaZRq8frojiPYs5s0rWAJKGVS00YjWU1%2BVrB83nVEjQE9HwsQg%2Bwm9SCawKl5AzEX2wstgKyx%2BrZtooahfB%2BmRJadeJfv8bc32v%2FZDkCGX82H0%2FUfbZwopV1pA28Rnrt7%2Bnd7GH6sqRG2MDzUN%2Fz2Vap1HdNGUsLGxZgS6WZ0NUegBvoE8SROIEPDFYVu7TVV2Y53h7D8mjbTJU%2BGJD8%2FJTygnkrKBkv0%2Fh69iXv7B3Y9jwwcg7Zgac5fTWsrHpLp356Nl8UVZn8PVM29sxmxQCtwFCZNqwk%2FCVj5A9yov7sfBSg%2BeiTuEX5QucXaNOAI7OMo2BxNA%2FD1N7Ivl2MeOlq5mC09DIvtVZsH8VM560rqWCMhwKsqDimX2CermMek1NpaMfq9uf1YsPYl7sOI5rkDJbWWwifpoLPAMOekeOt4vxqB%2FhBhRZU41Di1LtdZDEt%2BsI1UptnaC2KfUp7vEVOL0eY8TznYy57unT6eY%2BGl%2Bn0k4kzt%2B81Csy2q8f839nu1jz21RA5DpGlWi3ylQrYKtGsH0ZgnpJBgBrq3kidWiPVBXtIMd1ZLUFaNW%2FMTlMK6uytgGOqUBdh7%2FMoDYZh3DVsH11icHH%2B455QiVQ0ZpJOcTPX326LR79FdO4sQOjTEOTLWoFTB5IWXVjYrBVkZBJmIAo0o5qx%2FGAONCI%2BG7GZvCNjWgZvUp1L2Jmwq83PtNRTcVrP8ZmsExQFwt3E1CNjSRgYVz3cy21B7RRtBmPLLpOSrllxmbEXiyZotIxlzDQb%2BfpaqaxExWoG4YVh3IvZdiw5lVXx0qNhA2&X-Amz-Signature=4072fb9473d8e14ef7aeb3fd1cf7c84f2ea2dd94864fb1073bb7bad79cc54dc8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VGEIBE27%2F20261204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261204T120050Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjELP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIC6CKBhJrdf7%2BREJnEbL0Vw4TOSf02Xuk5snZcvBfINZAiEAx%2FqwpTX7MnqlOq%2FCyegfXhyhHaopo%2BpScB3JQE%2F%2BdAUq%2FwMIexAAGgw2Mzc0MjMxODM4MDUiDGGSXIwMzkxLCKTAZSrcA3L2a3FLKOvo5K5wKVvP18h8OiNT2iZ0a5nLp01IfTNmmdg0EzZdRG0xoL%2FaZRq8frojiPYs5s0rWAJKGVS00YjWU1%2BVrB83nVEjQE9HwsQg%2Bwm9SCawKl5AzEX2wstgKyx%2BrZtooahfB%2BmRJadeJfv8bc32v%2FZDkCGX82H0%2FUfbZwopV1pA28Rnrt7%2Bnd7GH6sqRG2MDzUN%2Fz2Vap1HdNGUsLGxZgS6WZ0NUegBvoE8SROIEPDFYVu7TVV2Y53h7D8mjbTJU%2BGJD8%2FJTygnkrKBkv0%2Fh69iXv7B3Y9jwwcg7Zgac5fTWsrHpLp356Nl8UVZn8PVM29sxmxQCtwFCZNqwk%2FCVj5A9yov7sfBSg%2BeiTuEX5QucXaNOAI7OMo2BxNA%2FD1N7Ivl2MeOlq5mC09DIvtVZsH8VM560rqWCMhwKsqDimX2CermMek1NpaMfq9uf1YsPYl7sOI5rkDJbWWwifpoLPAMOekeOt4vxqB%2FhBhRZU41Di1LtdZDEt%2BsI1UptnaC2KfUp7vEVOL0eY8TznYy57unT6eY%2BGl%2Bn0k4kzt%2B81Csy2q8f839nu1jz21RA5DpGlWi3ylQrYKtGsH0ZgnpJBgBrq3kidWiPVBXtIMd1ZLUFaNW%2FMTlMK6uytgGOqUBdh7%2FMoDYZh3DVsH11icHH%2B455QiVQ0ZpJOcTPX326LR79FdO4sQOjTEOTLWoFTB5IWXVjYrBVkZBJmIAo0o5qx%2FGAONCI%2BG7GZvCNjWgZvUp1L2Jmwq83PtNRTcVrP8ZmsExQFwt3E1CNjSRgYVz3cy21B7RRtBmPLLpOSrllxmbEXiyZotIxlzDQb%2BfpaqaxExWoG4YVh3IvZdiw5lVXx0qNhA2&X-Amz-Signature=ae4457ab083d64cb2fe10c218b44cd4941b7431047375cc1929d6cb93a669484&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
