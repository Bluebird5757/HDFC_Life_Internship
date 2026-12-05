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
fetched_at: '2026-12-05T05:10:26.298Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663UMJRYW7%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T051020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD2vrne9X85V454423HsaZj%2FSVshcXNYyS3w1EAESwvNQIgQ%2FeoK59EWJCMjV13BIDvPodkrAIxjmME%2BD1rjldsgwYqiAQIjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMOhf3ZDt27qDYP5TyrcA194yZ6Pi4yyn%2Bap8hHZ83yUiodeac8mQBDrzF8WM2qR7ml%2F0WHF9TWSGKI2zNDnkKWHvSY1qcnEuMy6Dv7eC8XyUlXlns1uJ7xl1PoGxNe1fJ5igGVy4o6Hg1hkNs6dKcUxy6VmDagkTDRsV%2Fodxp9OU7%2Fu11ldLvkXeid176zafO%2Fu%2Fcpck%2BsDe0GZwGC3DfTVdodoRk55WMnbdJHUYwW6K0kdYZ8SBSwJ%2F1VPFcdjpKHC5wzNOCL0arHaKgb1%2BDbcK2SrqlEOyRelM4GnRYvrrQIuxXFMU%2Bv2hepMxe43lGfJNu5shM%2FUBFRIw8P3bg%2Frl%2BfMQ5OVWIptcAZdC9OSPz1OtRNQU%2By2LJgLEptd1kLqytokS06fiFlbQ%2BT%2BGa6SHliEDyR5FxmEXkvj9lby4Q%2BHVL%2B%2FMkSbWiwQO68eGx5kg711wCmwMyaLIUm1ySbOsoZCteryIX6bAtRYL9emYObTyJgvkDvYlbGLT2Pv87NoECjM6%2BwfhxgcR6dTBQvLbRw5JFwWa30D%2FX%2B%2FSLpsXbgT3vpknT54KvTEEso%2FqAm97AgZKK4kfo4PIv78rXL4N6j3NHpg8wnRQySHpHJl8pvz3ka%2BFpKv%2FDzqdzpO1%2FiYIye4ko%2FhnjRLMMuZztgGOqUBEu8bsQk6r2LDTkouj47TXmtRoeNQLFD0sBNBhI2l0kKWA8c7HqMfScFlzV3ddj%2BZM%2FN5sHjuEUOotnpI6bsRP0bAR3M6teS1e4nLhBuGI2PpthmGh303a%2BuHEnjHJHp97xPbRLrEexnZj0q%2FfeLUAfGl5SUE%2FGfWGebFjvGIO6WZtadVP4xxIvCmKivXhn6fM09%2B%2BU0o1dPFfaxy9HK55u07DcSe&X-Amz-Signature=432e329db434d570b6dc42367fd60616c4ab28f546d474878360c6f3ff77fa27&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663UMJRYW7%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T051020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD2vrne9X85V454423HsaZj%2FSVshcXNYyS3w1EAESwvNQIgQ%2FeoK59EWJCMjV13BIDvPodkrAIxjmME%2BD1rjldsgwYqiAQIjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMOhf3ZDt27qDYP5TyrcA194yZ6Pi4yyn%2Bap8hHZ83yUiodeac8mQBDrzF8WM2qR7ml%2F0WHF9TWSGKI2zNDnkKWHvSY1qcnEuMy6Dv7eC8XyUlXlns1uJ7xl1PoGxNe1fJ5igGVy4o6Hg1hkNs6dKcUxy6VmDagkTDRsV%2Fodxp9OU7%2Fu11ldLvkXeid176zafO%2Fu%2Fcpck%2BsDe0GZwGC3DfTVdodoRk55WMnbdJHUYwW6K0kdYZ8SBSwJ%2F1VPFcdjpKHC5wzNOCL0arHaKgb1%2BDbcK2SrqlEOyRelM4GnRYvrrQIuxXFMU%2Bv2hepMxe43lGfJNu5shM%2FUBFRIw8P3bg%2Frl%2BfMQ5OVWIptcAZdC9OSPz1OtRNQU%2By2LJgLEptd1kLqytokS06fiFlbQ%2BT%2BGa6SHliEDyR5FxmEXkvj9lby4Q%2BHVL%2B%2FMkSbWiwQO68eGx5kg711wCmwMyaLIUm1ySbOsoZCteryIX6bAtRYL9emYObTyJgvkDvYlbGLT2Pv87NoECjM6%2BwfhxgcR6dTBQvLbRw5JFwWa30D%2FX%2B%2FSLpsXbgT3vpknT54KvTEEso%2FqAm97AgZKK4kfo4PIv78rXL4N6j3NHpg8wnRQySHpHJl8pvz3ka%2BFpKv%2FDzqdzpO1%2FiYIye4ko%2FhnjRLMMuZztgGOqUBEu8bsQk6r2LDTkouj47TXmtRoeNQLFD0sBNBhI2l0kKWA8c7HqMfScFlzV3ddj%2BZM%2FN5sHjuEUOotnpI6bsRP0bAR3M6teS1e4nLhBuGI2PpthmGh303a%2BuHEnjHJHp97xPbRLrEexnZj0q%2FfeLUAfGl5SUE%2FGfWGebFjvGIO6WZtadVP4xxIvCmKivXhn6fM09%2B%2BU0o1dPFfaxy9HK55u07DcSe&X-Amz-Signature=ebe72162eca6cfd425fbd3ad8686d0824f0a7bc774a579b8e7078379f3dbe076&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663UMJRYW7%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T051020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD2vrne9X85V454423HsaZj%2FSVshcXNYyS3w1EAESwvNQIgQ%2FeoK59EWJCMjV13BIDvPodkrAIxjmME%2BD1rjldsgwYqiAQIjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMOhf3ZDt27qDYP5TyrcA194yZ6Pi4yyn%2Bap8hHZ83yUiodeac8mQBDrzF8WM2qR7ml%2F0WHF9TWSGKI2zNDnkKWHvSY1qcnEuMy6Dv7eC8XyUlXlns1uJ7xl1PoGxNe1fJ5igGVy4o6Hg1hkNs6dKcUxy6VmDagkTDRsV%2Fodxp9OU7%2Fu11ldLvkXeid176zafO%2Fu%2Fcpck%2BsDe0GZwGC3DfTVdodoRk55WMnbdJHUYwW6K0kdYZ8SBSwJ%2F1VPFcdjpKHC5wzNOCL0arHaKgb1%2BDbcK2SrqlEOyRelM4GnRYvrrQIuxXFMU%2Bv2hepMxe43lGfJNu5shM%2FUBFRIw8P3bg%2Frl%2BfMQ5OVWIptcAZdC9OSPz1OtRNQU%2By2LJgLEptd1kLqytokS06fiFlbQ%2BT%2BGa6SHliEDyR5FxmEXkvj9lby4Q%2BHVL%2B%2FMkSbWiwQO68eGx5kg711wCmwMyaLIUm1ySbOsoZCteryIX6bAtRYL9emYObTyJgvkDvYlbGLT2Pv87NoECjM6%2BwfhxgcR6dTBQvLbRw5JFwWa30D%2FX%2B%2FSLpsXbgT3vpknT54KvTEEso%2FqAm97AgZKK4kfo4PIv78rXL4N6j3NHpg8wnRQySHpHJl8pvz3ka%2BFpKv%2FDzqdzpO1%2FiYIye4ko%2FhnjRLMMuZztgGOqUBEu8bsQk6r2LDTkouj47TXmtRoeNQLFD0sBNBhI2l0kKWA8c7HqMfScFlzV3ddj%2BZM%2FN5sHjuEUOotnpI6bsRP0bAR3M6teS1e4nLhBuGI2PpthmGh303a%2BuHEnjHJHp97xPbRLrEexnZj0q%2FfeLUAfGl5SUE%2FGfWGebFjvGIO6WZtadVP4xxIvCmKivXhn6fM09%2B%2BU0o1dPFfaxy9HK55u07DcSe&X-Amz-Signature=c6dc918d574c57aa51118aa2a139706126307bfb098d30514064322490461c37&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663UMJRYW7%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T051020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD2vrne9X85V454423HsaZj%2FSVshcXNYyS3w1EAESwvNQIgQ%2FeoK59EWJCMjV13BIDvPodkrAIxjmME%2BD1rjldsgwYqiAQIjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMOhf3ZDt27qDYP5TyrcA194yZ6Pi4yyn%2Bap8hHZ83yUiodeac8mQBDrzF8WM2qR7ml%2F0WHF9TWSGKI2zNDnkKWHvSY1qcnEuMy6Dv7eC8XyUlXlns1uJ7xl1PoGxNe1fJ5igGVy4o6Hg1hkNs6dKcUxy6VmDagkTDRsV%2Fodxp9OU7%2Fu11ldLvkXeid176zafO%2Fu%2Fcpck%2BsDe0GZwGC3DfTVdodoRk55WMnbdJHUYwW6K0kdYZ8SBSwJ%2F1VPFcdjpKHC5wzNOCL0arHaKgb1%2BDbcK2SrqlEOyRelM4GnRYvrrQIuxXFMU%2Bv2hepMxe43lGfJNu5shM%2FUBFRIw8P3bg%2Frl%2BfMQ5OVWIptcAZdC9OSPz1OtRNQU%2By2LJgLEptd1kLqytokS06fiFlbQ%2BT%2BGa6SHliEDyR5FxmEXkvj9lby4Q%2BHVL%2B%2FMkSbWiwQO68eGx5kg711wCmwMyaLIUm1ySbOsoZCteryIX6bAtRYL9emYObTyJgvkDvYlbGLT2Pv87NoECjM6%2BwfhxgcR6dTBQvLbRw5JFwWa30D%2FX%2B%2FSLpsXbgT3vpknT54KvTEEso%2FqAm97AgZKK4kfo4PIv78rXL4N6j3NHpg8wnRQySHpHJl8pvz3ka%2BFpKv%2FDzqdzpO1%2FiYIye4ko%2FhnjRLMMuZztgGOqUBEu8bsQk6r2LDTkouj47TXmtRoeNQLFD0sBNBhI2l0kKWA8c7HqMfScFlzV3ddj%2BZM%2FN5sHjuEUOotnpI6bsRP0bAR3M6teS1e4nLhBuGI2PpthmGh303a%2BuHEnjHJHp97xPbRLrEexnZj0q%2FfeLUAfGl5SUE%2FGfWGebFjvGIO6WZtadVP4xxIvCmKivXhn6fM09%2B%2BU0o1dPFfaxy9HK55u07DcSe&X-Amz-Signature=ed1e657e6563816df205669c2633421b77cec4122f94945439d4f1be02fb0fc3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663UMJRYW7%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T051020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD2vrne9X85V454423HsaZj%2FSVshcXNYyS3w1EAESwvNQIgQ%2FeoK59EWJCMjV13BIDvPodkrAIxjmME%2BD1rjldsgwYqiAQIjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMOhf3ZDt27qDYP5TyrcA194yZ6Pi4yyn%2Bap8hHZ83yUiodeac8mQBDrzF8WM2qR7ml%2F0WHF9TWSGKI2zNDnkKWHvSY1qcnEuMy6Dv7eC8XyUlXlns1uJ7xl1PoGxNe1fJ5igGVy4o6Hg1hkNs6dKcUxy6VmDagkTDRsV%2Fodxp9OU7%2Fu11ldLvkXeid176zafO%2Fu%2Fcpck%2BsDe0GZwGC3DfTVdodoRk55WMnbdJHUYwW6K0kdYZ8SBSwJ%2F1VPFcdjpKHC5wzNOCL0arHaKgb1%2BDbcK2SrqlEOyRelM4GnRYvrrQIuxXFMU%2Bv2hepMxe43lGfJNu5shM%2FUBFRIw8P3bg%2Frl%2BfMQ5OVWIptcAZdC9OSPz1OtRNQU%2By2LJgLEptd1kLqytokS06fiFlbQ%2BT%2BGa6SHliEDyR5FxmEXkvj9lby4Q%2BHVL%2B%2FMkSbWiwQO68eGx5kg711wCmwMyaLIUm1ySbOsoZCteryIX6bAtRYL9emYObTyJgvkDvYlbGLT2Pv87NoECjM6%2BwfhxgcR6dTBQvLbRw5JFwWa30D%2FX%2B%2FSLpsXbgT3vpknT54KvTEEso%2FqAm97AgZKK4kfo4PIv78rXL4N6j3NHpg8wnRQySHpHJl8pvz3ka%2BFpKv%2FDzqdzpO1%2FiYIye4ko%2FhnjRLMMuZztgGOqUBEu8bsQk6r2LDTkouj47TXmtRoeNQLFD0sBNBhI2l0kKWA8c7HqMfScFlzV3ddj%2BZM%2FN5sHjuEUOotnpI6bsRP0bAR3M6teS1e4nLhBuGI2PpthmGh303a%2BuHEnjHJHp97xPbRLrEexnZj0q%2FfeLUAfGl5SUE%2FGfWGebFjvGIO6WZtadVP4xxIvCmKivXhn6fM09%2B%2BU0o1dPFfaxy9HK55u07DcSe&X-Amz-Signature=97492b0cb9a5b65184366e819b54d31ca33e52be573b70f6c11fda18e8cd9d79&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663UMJRYW7%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T051020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD2vrne9X85V454423HsaZj%2FSVshcXNYyS3w1EAESwvNQIgQ%2FeoK59EWJCMjV13BIDvPodkrAIxjmME%2BD1rjldsgwYqiAQIjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMOhf3ZDt27qDYP5TyrcA194yZ6Pi4yyn%2Bap8hHZ83yUiodeac8mQBDrzF8WM2qR7ml%2F0WHF9TWSGKI2zNDnkKWHvSY1qcnEuMy6Dv7eC8XyUlXlns1uJ7xl1PoGxNe1fJ5igGVy4o6Hg1hkNs6dKcUxy6VmDagkTDRsV%2Fodxp9OU7%2Fu11ldLvkXeid176zafO%2Fu%2Fcpck%2BsDe0GZwGC3DfTVdodoRk55WMnbdJHUYwW6K0kdYZ8SBSwJ%2F1VPFcdjpKHC5wzNOCL0arHaKgb1%2BDbcK2SrqlEOyRelM4GnRYvrrQIuxXFMU%2Bv2hepMxe43lGfJNu5shM%2FUBFRIw8P3bg%2Frl%2BfMQ5OVWIptcAZdC9OSPz1OtRNQU%2By2LJgLEptd1kLqytokS06fiFlbQ%2BT%2BGa6SHliEDyR5FxmEXkvj9lby4Q%2BHVL%2B%2FMkSbWiwQO68eGx5kg711wCmwMyaLIUm1ySbOsoZCteryIX6bAtRYL9emYObTyJgvkDvYlbGLT2Pv87NoECjM6%2BwfhxgcR6dTBQvLbRw5JFwWa30D%2FX%2B%2FSLpsXbgT3vpknT54KvTEEso%2FqAm97AgZKK4kfo4PIv78rXL4N6j3NHpg8wnRQySHpHJl8pvz3ka%2BFpKv%2FDzqdzpO1%2FiYIye4ko%2FhnjRLMMuZztgGOqUBEu8bsQk6r2LDTkouj47TXmtRoeNQLFD0sBNBhI2l0kKWA8c7HqMfScFlzV3ddj%2BZM%2FN5sHjuEUOotnpI6bsRP0bAR3M6teS1e4nLhBuGI2PpthmGh303a%2BuHEnjHJHp97xPbRLrEexnZj0q%2FfeLUAfGl5SUE%2FGfWGebFjvGIO6WZtadVP4xxIvCmKivXhn6fM09%2B%2BU0o1dPFfaxy9HK55u07DcSe&X-Amz-Signature=eaa555c95c1975e30965cdc1dde340a6c0c17dc9820e821826208e5c0b7f700b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663UMJRYW7%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T051020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD2vrne9X85V454423HsaZj%2FSVshcXNYyS3w1EAESwvNQIgQ%2FeoK59EWJCMjV13BIDvPodkrAIxjmME%2BD1rjldsgwYqiAQIjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMOhf3ZDt27qDYP5TyrcA194yZ6Pi4yyn%2Bap8hHZ83yUiodeac8mQBDrzF8WM2qR7ml%2F0WHF9TWSGKI2zNDnkKWHvSY1qcnEuMy6Dv7eC8XyUlXlns1uJ7xl1PoGxNe1fJ5igGVy4o6Hg1hkNs6dKcUxy6VmDagkTDRsV%2Fodxp9OU7%2Fu11ldLvkXeid176zafO%2Fu%2Fcpck%2BsDe0GZwGC3DfTVdodoRk55WMnbdJHUYwW6K0kdYZ8SBSwJ%2F1VPFcdjpKHC5wzNOCL0arHaKgb1%2BDbcK2SrqlEOyRelM4GnRYvrrQIuxXFMU%2Bv2hepMxe43lGfJNu5shM%2FUBFRIw8P3bg%2Frl%2BfMQ5OVWIptcAZdC9OSPz1OtRNQU%2By2LJgLEptd1kLqytokS06fiFlbQ%2BT%2BGa6SHliEDyR5FxmEXkvj9lby4Q%2BHVL%2B%2FMkSbWiwQO68eGx5kg711wCmwMyaLIUm1ySbOsoZCteryIX6bAtRYL9emYObTyJgvkDvYlbGLT2Pv87NoECjM6%2BwfhxgcR6dTBQvLbRw5JFwWa30D%2FX%2B%2FSLpsXbgT3vpknT54KvTEEso%2FqAm97AgZKK4kfo4PIv78rXL4N6j3NHpg8wnRQySHpHJl8pvz3ka%2BFpKv%2FDzqdzpO1%2FiYIye4ko%2FhnjRLMMuZztgGOqUBEu8bsQk6r2LDTkouj47TXmtRoeNQLFD0sBNBhI2l0kKWA8c7HqMfScFlzV3ddj%2BZM%2FN5sHjuEUOotnpI6bsRP0bAR3M6teS1e4nLhBuGI2PpthmGh303a%2BuHEnjHJHp97xPbRLrEexnZj0q%2FfeLUAfGl5SUE%2FGfWGebFjvGIO6WZtadVP4xxIvCmKivXhn6fM09%2B%2BU0o1dPFfaxy9HK55u07DcSe&X-Amz-Signature=cd8b004634ac9549c1facc8bd0c98ef4a6d6809bf6c08da44da503b8e3b9597b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663UMJRYW7%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T051020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD2vrne9X85V454423HsaZj%2FSVshcXNYyS3w1EAESwvNQIgQ%2FeoK59EWJCMjV13BIDvPodkrAIxjmME%2BD1rjldsgwYqiAQIjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMOhf3ZDt27qDYP5TyrcA194yZ6Pi4yyn%2Bap8hHZ83yUiodeac8mQBDrzF8WM2qR7ml%2F0WHF9TWSGKI2zNDnkKWHvSY1qcnEuMy6Dv7eC8XyUlXlns1uJ7xl1PoGxNe1fJ5igGVy4o6Hg1hkNs6dKcUxy6VmDagkTDRsV%2Fodxp9OU7%2Fu11ldLvkXeid176zafO%2Fu%2Fcpck%2BsDe0GZwGC3DfTVdodoRk55WMnbdJHUYwW6K0kdYZ8SBSwJ%2F1VPFcdjpKHC5wzNOCL0arHaKgb1%2BDbcK2SrqlEOyRelM4GnRYvrrQIuxXFMU%2Bv2hepMxe43lGfJNu5shM%2FUBFRIw8P3bg%2Frl%2BfMQ5OVWIptcAZdC9OSPz1OtRNQU%2By2LJgLEptd1kLqytokS06fiFlbQ%2BT%2BGa6SHliEDyR5FxmEXkvj9lby4Q%2BHVL%2B%2FMkSbWiwQO68eGx5kg711wCmwMyaLIUm1ySbOsoZCteryIX6bAtRYL9emYObTyJgvkDvYlbGLT2Pv87NoECjM6%2BwfhxgcR6dTBQvLbRw5JFwWa30D%2FX%2B%2FSLpsXbgT3vpknT54KvTEEso%2FqAm97AgZKK4kfo4PIv78rXL4N6j3NHpg8wnRQySHpHJl8pvz3ka%2BFpKv%2FDzqdzpO1%2FiYIye4ko%2FhnjRLMMuZztgGOqUBEu8bsQk6r2LDTkouj47TXmtRoeNQLFD0sBNBhI2l0kKWA8c7HqMfScFlzV3ddj%2BZM%2FN5sHjuEUOotnpI6bsRP0bAR3M6teS1e4nLhBuGI2PpthmGh303a%2BuHEnjHJHp97xPbRLrEexnZj0q%2FfeLUAfGl5SUE%2FGfWGebFjvGIO6WZtadVP4xxIvCmKivXhn6fM09%2B%2BU0o1dPFfaxy9HK55u07DcSe&X-Amz-Signature=0db9e88730611821d78f9bb41247ef6177e7aaeba23c6e9a477db90182399ec5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663UMJRYW7%2F20261205%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261205T051020Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD2vrne9X85V454423HsaZj%2FSVshcXNYyS3w1EAESwvNQIgQ%2FeoK59EWJCMjV13BIDvPodkrAIxjmME%2BD1rjldsgwYqiAQIjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDMOhf3ZDt27qDYP5TyrcA194yZ6Pi4yyn%2Bap8hHZ83yUiodeac8mQBDrzF8WM2qR7ml%2F0WHF9TWSGKI2zNDnkKWHvSY1qcnEuMy6Dv7eC8XyUlXlns1uJ7xl1PoGxNe1fJ5igGVy4o6Hg1hkNs6dKcUxy6VmDagkTDRsV%2Fodxp9OU7%2Fu11ldLvkXeid176zafO%2Fu%2Fcpck%2BsDe0GZwGC3DfTVdodoRk55WMnbdJHUYwW6K0kdYZ8SBSwJ%2F1VPFcdjpKHC5wzNOCL0arHaKgb1%2BDbcK2SrqlEOyRelM4GnRYvrrQIuxXFMU%2Bv2hepMxe43lGfJNu5shM%2FUBFRIw8P3bg%2Frl%2BfMQ5OVWIptcAZdC9OSPz1OtRNQU%2By2LJgLEptd1kLqytokS06fiFlbQ%2BT%2BGa6SHliEDyR5FxmEXkvj9lby4Q%2BHVL%2B%2FMkSbWiwQO68eGx5kg711wCmwMyaLIUm1ySbOsoZCteryIX6bAtRYL9emYObTyJgvkDvYlbGLT2Pv87NoECjM6%2BwfhxgcR6dTBQvLbRw5JFwWa30D%2FX%2B%2FSLpsXbgT3vpknT54KvTEEso%2FqAm97AgZKK4kfo4PIv78rXL4N6j3NHpg8wnRQySHpHJl8pvz3ka%2BFpKv%2FDzqdzpO1%2FiYIye4ko%2FhnjRLMMuZztgGOqUBEu8bsQk6r2LDTkouj47TXmtRoeNQLFD0sBNBhI2l0kKWA8c7HqMfScFlzV3ddj%2BZM%2FN5sHjuEUOotnpI6bsRP0bAR3M6teS1e4nLhBuGI2PpthmGh303a%2BuHEnjHJHp97xPbRLrEexnZj0q%2FfeLUAfGl5SUE%2FGfWGebFjvGIO6WZtadVP4xxIvCmKivXhn6fM09%2B%2BU0o1dPFfaxy9HK55u07DcSe&X-Amz-Signature=f4d4f46cc4d12938a5f60d34e0c9186280a0153ed3c45d27f6def27f406ae836&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
