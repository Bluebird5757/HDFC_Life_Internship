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
fetched_at: '2026-12-19T03:03:26.304Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WDUGQIO5%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T030320Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBIaCXVzLXdlc3QtMiJGMEQCIHyXGgVEkJD%2B41f6K6I7e09NN8VcLj4VdBAuMETCg1QtAiA21bEGxxBMoJ4yqm0Pgl0oHrcz6P4sQvLsYmqCohaU1CqXBAja%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNKOZ%2BoPAInO22%2F5vKusDRhz3ynkePV9iMqn%2BKVfAINPsoPYYoMlWFZ5gtO8Hr3wHg3vALdqlVMq0UXO2AaHmVok8hPJ%2Bmbz08yz617fS7b8zXcQDfeBWNaBEzpdemX3G631VHxxPSXLOKk8X3xc%2BFrXwSnPjslutMZOgmDc%2BGwgDyWkP7BDTtS7CzQGdzkyV2PWP3T8VBMmSOjGuucnm3pA67kj1Mz5ZoO2ZC1oOIODMPCuJW3gXGyfuUa5iqe4kooz0%2BXSmDCuWqJYT3jv6uZpSz9mo47fHtv9jo3eezwPKioojyytHwWpKDNO22hPrFtLBAwvPAh%2FIM5JKTuj%2FCu7SnrwlQVPUxXExKqKKLCT0JBjPQhEMuV3bRRvxhWXejAgprtddxHSJzhVsg97MP9rd3KraXCNoaGfYcOyA9RDI8OPGI3yAUkPNZzyyl6yypyJ2yV1gI%2Bvdz%2FGs9t9AnEB5i7vkoFOF1OBHGRV6jiHJ8eCGTtFa895b5SBWGF5%2BdT2AOHaGhIzfmp%2BuCHwV2vyjSf96dUk%2BvPEPMXEeoE9k0O5qeH%2BBBRzV4lEaeKSMg%2Fjn5eRkvoXlz7SR85wn2hyq4UHwb9345xyjFXyiPbBgsn9PCLTENkJxazxxT7uZ%2BQpxLJS6F3PsugBmOhEWNzUz%2Fi3xLjxnOZQw3L%2BX2QY6lwHzKBgIYKIkMJ%2BV3Q1qOJuUSemFwJVLLjhFZZ0ym8W1erOTeTqjbemY10f64pNYovRoAd0XwCRs4QFMSlmCt1kdwUCSsRI87C7%2BVobjGh1vMe5hlBll9QBDNl1LUREYsauQOxtdlMnHwXQwZwvAIq%2FaRthkhh86oMmA2yVAhNb1Eh8bJSQ5kQ%2BvsVB6kqWWWuVL57ZmuVwf&X-Amz-Signature=a8005eb803b81b6f02abaa7b4a9e8732ca524d40d4cd9ecde628248d5a4cad9f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e4bf97100ff9b35b&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WDUGQIO5%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T030320Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBIaCXVzLXdlc3QtMiJGMEQCIHyXGgVEkJD%2B41f6K6I7e09NN8VcLj4VdBAuMETCg1QtAiA21bEGxxBMoJ4yqm0Pgl0oHrcz6P4sQvLsYmqCohaU1CqXBAja%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNKOZ%2BoPAInO22%2F5vKusDRhz3ynkePV9iMqn%2BKVfAINPsoPYYoMlWFZ5gtO8Hr3wHg3vALdqlVMq0UXO2AaHmVok8hPJ%2Bmbz08yz617fS7b8zXcQDfeBWNaBEzpdemX3G631VHxxPSXLOKk8X3xc%2BFrXwSnPjslutMZOgmDc%2BGwgDyWkP7BDTtS7CzQGdzkyV2PWP3T8VBMmSOjGuucnm3pA67kj1Mz5ZoO2ZC1oOIODMPCuJW3gXGyfuUa5iqe4kooz0%2BXSmDCuWqJYT3jv6uZpSz9mo47fHtv9jo3eezwPKioojyytHwWpKDNO22hPrFtLBAwvPAh%2FIM5JKTuj%2FCu7SnrwlQVPUxXExKqKKLCT0JBjPQhEMuV3bRRvxhWXejAgprtddxHSJzhVsg97MP9rd3KraXCNoaGfYcOyA9RDI8OPGI3yAUkPNZzyyl6yypyJ2yV1gI%2Bvdz%2FGs9t9AnEB5i7vkoFOF1OBHGRV6jiHJ8eCGTtFa895b5SBWGF5%2BdT2AOHaGhIzfmp%2BuCHwV2vyjSf96dUk%2BvPEPMXEeoE9k0O5qeH%2BBBRzV4lEaeKSMg%2Fjn5eRkvoXlz7SR85wn2hyq4UHwb9345xyjFXyiPbBgsn9PCLTENkJxazxxT7uZ%2BQpxLJS6F3PsugBmOhEWNzUz%2Fi3xLjxnOZQw3L%2BX2QY6lwHzKBgIYKIkMJ%2BV3Q1qOJuUSemFwJVLLjhFZZ0ym8W1erOTeTqjbemY10f64pNYovRoAd0XwCRs4QFMSlmCt1kdwUCSsRI87C7%2BVobjGh1vMe5hlBll9QBDNl1LUREYsauQOxtdlMnHwXQwZwvAIq%2FaRthkhh86oMmA2yVAhNb1Eh8bJSQ5kQ%2BvsVB6kqWWWuVL57ZmuVwf&X-Amz-Signature=299d4839890adc788f5e83500c678a5a05d77ee4c3b56ad6c11020e240b6c40b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=626669e62edc26ec&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WDUGQIO5%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T030320Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBIaCXVzLXdlc3QtMiJGMEQCIHyXGgVEkJD%2B41f6K6I7e09NN8VcLj4VdBAuMETCg1QtAiA21bEGxxBMoJ4yqm0Pgl0oHrcz6P4sQvLsYmqCohaU1CqXBAja%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNKOZ%2BoPAInO22%2F5vKusDRhz3ynkePV9iMqn%2BKVfAINPsoPYYoMlWFZ5gtO8Hr3wHg3vALdqlVMq0UXO2AaHmVok8hPJ%2Bmbz08yz617fS7b8zXcQDfeBWNaBEzpdemX3G631VHxxPSXLOKk8X3xc%2BFrXwSnPjslutMZOgmDc%2BGwgDyWkP7BDTtS7CzQGdzkyV2PWP3T8VBMmSOjGuucnm3pA67kj1Mz5ZoO2ZC1oOIODMPCuJW3gXGyfuUa5iqe4kooz0%2BXSmDCuWqJYT3jv6uZpSz9mo47fHtv9jo3eezwPKioojyytHwWpKDNO22hPrFtLBAwvPAh%2FIM5JKTuj%2FCu7SnrwlQVPUxXExKqKKLCT0JBjPQhEMuV3bRRvxhWXejAgprtddxHSJzhVsg97MP9rd3KraXCNoaGfYcOyA9RDI8OPGI3yAUkPNZzyyl6yypyJ2yV1gI%2Bvdz%2FGs9t9AnEB5i7vkoFOF1OBHGRV6jiHJ8eCGTtFa895b5SBWGF5%2BdT2AOHaGhIzfmp%2BuCHwV2vyjSf96dUk%2BvPEPMXEeoE9k0O5qeH%2BBBRzV4lEaeKSMg%2Fjn5eRkvoXlz7SR85wn2hyq4UHwb9345xyjFXyiPbBgsn9PCLTENkJxazxxT7uZ%2BQpxLJS6F3PsugBmOhEWNzUz%2Fi3xLjxnOZQw3L%2BX2QY6lwHzKBgIYKIkMJ%2BV3Q1qOJuUSemFwJVLLjhFZZ0ym8W1erOTeTqjbemY10f64pNYovRoAd0XwCRs4QFMSlmCt1kdwUCSsRI87C7%2BVobjGh1vMe5hlBll9QBDNl1LUREYsauQOxtdlMnHwXQwZwvAIq%2FaRthkhh86oMmA2yVAhNb1Eh8bJSQ5kQ%2BvsVB6kqWWWuVL57ZmuVwf&X-Amz-Signature=72ea25ece003faedb2abdbc3f75ac094be9e56e5d658bf5dad144d2048264073&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=47ac0e4e85a3fee6&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WDUGQIO5%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T030320Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBIaCXVzLXdlc3QtMiJGMEQCIHyXGgVEkJD%2B41f6K6I7e09NN8VcLj4VdBAuMETCg1QtAiA21bEGxxBMoJ4yqm0Pgl0oHrcz6P4sQvLsYmqCohaU1CqXBAja%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNKOZ%2BoPAInO22%2F5vKusDRhz3ynkePV9iMqn%2BKVfAINPsoPYYoMlWFZ5gtO8Hr3wHg3vALdqlVMq0UXO2AaHmVok8hPJ%2Bmbz08yz617fS7b8zXcQDfeBWNaBEzpdemX3G631VHxxPSXLOKk8X3xc%2BFrXwSnPjslutMZOgmDc%2BGwgDyWkP7BDTtS7CzQGdzkyV2PWP3T8VBMmSOjGuucnm3pA67kj1Mz5ZoO2ZC1oOIODMPCuJW3gXGyfuUa5iqe4kooz0%2BXSmDCuWqJYT3jv6uZpSz9mo47fHtv9jo3eezwPKioojyytHwWpKDNO22hPrFtLBAwvPAh%2FIM5JKTuj%2FCu7SnrwlQVPUxXExKqKKLCT0JBjPQhEMuV3bRRvxhWXejAgprtddxHSJzhVsg97MP9rd3KraXCNoaGfYcOyA9RDI8OPGI3yAUkPNZzyyl6yypyJ2yV1gI%2Bvdz%2FGs9t9AnEB5i7vkoFOF1OBHGRV6jiHJ8eCGTtFa895b5SBWGF5%2BdT2AOHaGhIzfmp%2BuCHwV2vyjSf96dUk%2BvPEPMXEeoE9k0O5qeH%2BBBRzV4lEaeKSMg%2Fjn5eRkvoXlz7SR85wn2hyq4UHwb9345xyjFXyiPbBgsn9PCLTENkJxazxxT7uZ%2BQpxLJS6F3PsugBmOhEWNzUz%2Fi3xLjxnOZQw3L%2BX2QY6lwHzKBgIYKIkMJ%2BV3Q1qOJuUSemFwJVLLjhFZZ0ym8W1erOTeTqjbemY10f64pNYovRoAd0XwCRs4QFMSlmCt1kdwUCSsRI87C7%2BVobjGh1vMe5hlBll9QBDNl1LUREYsauQOxtdlMnHwXQwZwvAIq%2FaRthkhh86oMmA2yVAhNb1Eh8bJSQ5kQ%2BvsVB6kqWWWuVL57ZmuVwf&X-Amz-Signature=0402b3a086214b50a23c581a066429622d0d653928a89e8ed4683f7d38e3f2f4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1eb3e1f006da521f&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WDUGQIO5%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T030320Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBIaCXVzLXdlc3QtMiJGMEQCIHyXGgVEkJD%2B41f6K6I7e09NN8VcLj4VdBAuMETCg1QtAiA21bEGxxBMoJ4yqm0Pgl0oHrcz6P4sQvLsYmqCohaU1CqXBAja%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNKOZ%2BoPAInO22%2F5vKusDRhz3ynkePV9iMqn%2BKVfAINPsoPYYoMlWFZ5gtO8Hr3wHg3vALdqlVMq0UXO2AaHmVok8hPJ%2Bmbz08yz617fS7b8zXcQDfeBWNaBEzpdemX3G631VHxxPSXLOKk8X3xc%2BFrXwSnPjslutMZOgmDc%2BGwgDyWkP7BDTtS7CzQGdzkyV2PWP3T8VBMmSOjGuucnm3pA67kj1Mz5ZoO2ZC1oOIODMPCuJW3gXGyfuUa5iqe4kooz0%2BXSmDCuWqJYT3jv6uZpSz9mo47fHtv9jo3eezwPKioojyytHwWpKDNO22hPrFtLBAwvPAh%2FIM5JKTuj%2FCu7SnrwlQVPUxXExKqKKLCT0JBjPQhEMuV3bRRvxhWXejAgprtddxHSJzhVsg97MP9rd3KraXCNoaGfYcOyA9RDI8OPGI3yAUkPNZzyyl6yypyJ2yV1gI%2Bvdz%2FGs9t9AnEB5i7vkoFOF1OBHGRV6jiHJ8eCGTtFa895b5SBWGF5%2BdT2AOHaGhIzfmp%2BuCHwV2vyjSf96dUk%2BvPEPMXEeoE9k0O5qeH%2BBBRzV4lEaeKSMg%2Fjn5eRkvoXlz7SR85wn2hyq4UHwb9345xyjFXyiPbBgsn9PCLTENkJxazxxT7uZ%2BQpxLJS6F3PsugBmOhEWNzUz%2Fi3xLjxnOZQw3L%2BX2QY6lwHzKBgIYKIkMJ%2BV3Q1qOJuUSemFwJVLLjhFZZ0ym8W1erOTeTqjbemY10f64pNYovRoAd0XwCRs4QFMSlmCt1kdwUCSsRI87C7%2BVobjGh1vMe5hlBll9QBDNl1LUREYsauQOxtdlMnHwXQwZwvAIq%2FaRthkhh86oMmA2yVAhNb1Eh8bJSQ5kQ%2BvsVB6kqWWWuVL57ZmuVwf&X-Amz-Signature=b00c2d8149cd649f0e7e687ed82adc294704b985f7c4bd66156a9d710d1a73fd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a853a76f171428d8&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WDUGQIO5%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T030320Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBIaCXVzLXdlc3QtMiJGMEQCIHyXGgVEkJD%2B41f6K6I7e09NN8VcLj4VdBAuMETCg1QtAiA21bEGxxBMoJ4yqm0Pgl0oHrcz6P4sQvLsYmqCohaU1CqXBAja%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNKOZ%2BoPAInO22%2F5vKusDRhz3ynkePV9iMqn%2BKVfAINPsoPYYoMlWFZ5gtO8Hr3wHg3vALdqlVMq0UXO2AaHmVok8hPJ%2Bmbz08yz617fS7b8zXcQDfeBWNaBEzpdemX3G631VHxxPSXLOKk8X3xc%2BFrXwSnPjslutMZOgmDc%2BGwgDyWkP7BDTtS7CzQGdzkyV2PWP3T8VBMmSOjGuucnm3pA67kj1Mz5ZoO2ZC1oOIODMPCuJW3gXGyfuUa5iqe4kooz0%2BXSmDCuWqJYT3jv6uZpSz9mo47fHtv9jo3eezwPKioojyytHwWpKDNO22hPrFtLBAwvPAh%2FIM5JKTuj%2FCu7SnrwlQVPUxXExKqKKLCT0JBjPQhEMuV3bRRvxhWXejAgprtddxHSJzhVsg97MP9rd3KraXCNoaGfYcOyA9RDI8OPGI3yAUkPNZzyyl6yypyJ2yV1gI%2Bvdz%2FGs9t9AnEB5i7vkoFOF1OBHGRV6jiHJ8eCGTtFa895b5SBWGF5%2BdT2AOHaGhIzfmp%2BuCHwV2vyjSf96dUk%2BvPEPMXEeoE9k0O5qeH%2BBBRzV4lEaeKSMg%2Fjn5eRkvoXlz7SR85wn2hyq4UHwb9345xyjFXyiPbBgsn9PCLTENkJxazxxT7uZ%2BQpxLJS6F3PsugBmOhEWNzUz%2Fi3xLjxnOZQw3L%2BX2QY6lwHzKBgIYKIkMJ%2BV3Q1qOJuUSemFwJVLLjhFZZ0ym8W1erOTeTqjbemY10f64pNYovRoAd0XwCRs4QFMSlmCt1kdwUCSsRI87C7%2BVobjGh1vMe5hlBll9QBDNl1LUREYsauQOxtdlMnHwXQwZwvAIq%2FaRthkhh86oMmA2yVAhNb1Eh8bJSQ5kQ%2BvsVB6kqWWWuVL57ZmuVwf&X-Amz-Signature=780a51fd6b427e1c3a268e377e27290ad6f3effe8327f81a616dac06c1e99644&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5bb9e07a2498f09e&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WDUGQIO5%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T030320Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBIaCXVzLXdlc3QtMiJGMEQCIHyXGgVEkJD%2B41f6K6I7e09NN8VcLj4VdBAuMETCg1QtAiA21bEGxxBMoJ4yqm0Pgl0oHrcz6P4sQvLsYmqCohaU1CqXBAja%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNKOZ%2BoPAInO22%2F5vKusDRhz3ynkePV9iMqn%2BKVfAINPsoPYYoMlWFZ5gtO8Hr3wHg3vALdqlVMq0UXO2AaHmVok8hPJ%2Bmbz08yz617fS7b8zXcQDfeBWNaBEzpdemX3G631VHxxPSXLOKk8X3xc%2BFrXwSnPjslutMZOgmDc%2BGwgDyWkP7BDTtS7CzQGdzkyV2PWP3T8VBMmSOjGuucnm3pA67kj1Mz5ZoO2ZC1oOIODMPCuJW3gXGyfuUa5iqe4kooz0%2BXSmDCuWqJYT3jv6uZpSz9mo47fHtv9jo3eezwPKioojyytHwWpKDNO22hPrFtLBAwvPAh%2FIM5JKTuj%2FCu7SnrwlQVPUxXExKqKKLCT0JBjPQhEMuV3bRRvxhWXejAgprtddxHSJzhVsg97MP9rd3KraXCNoaGfYcOyA9RDI8OPGI3yAUkPNZzyyl6yypyJ2yV1gI%2Bvdz%2FGs9t9AnEB5i7vkoFOF1OBHGRV6jiHJ8eCGTtFa895b5SBWGF5%2BdT2AOHaGhIzfmp%2BuCHwV2vyjSf96dUk%2BvPEPMXEeoE9k0O5qeH%2BBBRzV4lEaeKSMg%2Fjn5eRkvoXlz7SR85wn2hyq4UHwb9345xyjFXyiPbBgsn9PCLTENkJxazxxT7uZ%2BQpxLJS6F3PsugBmOhEWNzUz%2Fi3xLjxnOZQw3L%2BX2QY6lwHzKBgIYKIkMJ%2BV3Q1qOJuUSemFwJVLLjhFZZ0ym8W1erOTeTqjbemY10f64pNYovRoAd0XwCRs4QFMSlmCt1kdwUCSsRI87C7%2BVobjGh1vMe5hlBll9QBDNl1LUREYsauQOxtdlMnHwXQwZwvAIq%2FaRthkhh86oMmA2yVAhNb1Eh8bJSQ5kQ%2BvsVB6kqWWWuVL57ZmuVwf&X-Amz-Signature=06b2cf352888c7286c4c94bc1ed7b42dae3ead0b7bfb777785f054669854b3ea&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4f43391ef8abd850&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WDUGQIO5%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T030320Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBIaCXVzLXdlc3QtMiJGMEQCIHyXGgVEkJD%2B41f6K6I7e09NN8VcLj4VdBAuMETCg1QtAiA21bEGxxBMoJ4yqm0Pgl0oHrcz6P4sQvLsYmqCohaU1CqXBAja%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNKOZ%2BoPAInO22%2F5vKusDRhz3ynkePV9iMqn%2BKVfAINPsoPYYoMlWFZ5gtO8Hr3wHg3vALdqlVMq0UXO2AaHmVok8hPJ%2Bmbz08yz617fS7b8zXcQDfeBWNaBEzpdemX3G631VHxxPSXLOKk8X3xc%2BFrXwSnPjslutMZOgmDc%2BGwgDyWkP7BDTtS7CzQGdzkyV2PWP3T8VBMmSOjGuucnm3pA67kj1Mz5ZoO2ZC1oOIODMPCuJW3gXGyfuUa5iqe4kooz0%2BXSmDCuWqJYT3jv6uZpSz9mo47fHtv9jo3eezwPKioojyytHwWpKDNO22hPrFtLBAwvPAh%2FIM5JKTuj%2FCu7SnrwlQVPUxXExKqKKLCT0JBjPQhEMuV3bRRvxhWXejAgprtddxHSJzhVsg97MP9rd3KraXCNoaGfYcOyA9RDI8OPGI3yAUkPNZzyyl6yypyJ2yV1gI%2Bvdz%2FGs9t9AnEB5i7vkoFOF1OBHGRV6jiHJ8eCGTtFa895b5SBWGF5%2BdT2AOHaGhIzfmp%2BuCHwV2vyjSf96dUk%2BvPEPMXEeoE9k0O5qeH%2BBBRzV4lEaeKSMg%2Fjn5eRkvoXlz7SR85wn2hyq4UHwb9345xyjFXyiPbBgsn9PCLTENkJxazxxT7uZ%2BQpxLJS6F3PsugBmOhEWNzUz%2Fi3xLjxnOZQw3L%2BX2QY6lwHzKBgIYKIkMJ%2BV3Q1qOJuUSemFwJVLLjhFZZ0ym8W1erOTeTqjbemY10f64pNYovRoAd0XwCRs4QFMSlmCt1kdwUCSsRI87C7%2BVobjGh1vMe5hlBll9QBDNl1LUREYsauQOxtdlMnHwXQwZwvAIq%2FaRthkhh86oMmA2yVAhNb1Eh8bJSQ5kQ%2BvsVB6kqWWWuVL57ZmuVwf&X-Amz-Signature=7954b0a4101678c0a94a8d674bfb916e79d72e48868e16b018db239efccc4cf7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=98654df8b8dc0a9d&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WDUGQIO5%2F20261219%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261219T030320Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBIaCXVzLXdlc3QtMiJGMEQCIHyXGgVEkJD%2B41f6K6I7e09NN8VcLj4VdBAuMETCg1QtAiA21bEGxxBMoJ4yqm0Pgl0oHrcz6P4sQvLsYmqCohaU1CqXBAja%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMNKOZ%2BoPAInO22%2F5vKusDRhz3ynkePV9iMqn%2BKVfAINPsoPYYoMlWFZ5gtO8Hr3wHg3vALdqlVMq0UXO2AaHmVok8hPJ%2Bmbz08yz617fS7b8zXcQDfeBWNaBEzpdemX3G631VHxxPSXLOKk8X3xc%2BFrXwSnPjslutMZOgmDc%2BGwgDyWkP7BDTtS7CzQGdzkyV2PWP3T8VBMmSOjGuucnm3pA67kj1Mz5ZoO2ZC1oOIODMPCuJW3gXGyfuUa5iqe4kooz0%2BXSmDCuWqJYT3jv6uZpSz9mo47fHtv9jo3eezwPKioojyytHwWpKDNO22hPrFtLBAwvPAh%2FIM5JKTuj%2FCu7SnrwlQVPUxXExKqKKLCT0JBjPQhEMuV3bRRvxhWXejAgprtddxHSJzhVsg97MP9rd3KraXCNoaGfYcOyA9RDI8OPGI3yAUkPNZzyyl6yypyJ2yV1gI%2Bvdz%2FGs9t9AnEB5i7vkoFOF1OBHGRV6jiHJ8eCGTtFa895b5SBWGF5%2BdT2AOHaGhIzfmp%2BuCHwV2vyjSf96dUk%2BvPEPMXEeoE9k0O5qeH%2BBBRzV4lEaeKSMg%2Fjn5eRkvoXlz7SR85wn2hyq4UHwb9345xyjFXyiPbBgsn9PCLTENkJxazxxT7uZ%2BQpxLJS6F3PsugBmOhEWNzUz%2Fi3xLjxnOZQw3L%2BX2QY6lwHzKBgIYKIkMJ%2BV3Q1qOJuUSemFwJVLLjhFZZ0ym8W1erOTeTqjbemY10f64pNYovRoAd0XwCRs4QFMSlmCt1kdwUCSsRI87C7%2BVobjGh1vMe5hlBll9QBDNl1LUREYsauQOxtdlMnHwXQwZwvAIq%2FaRthkhh86oMmA2yVAhNb1Eh8bJSQ5kQ%2BvsVB6kqWWWuVL57ZmuVwf&X-Amz-Signature=c4e5aded888ea0fff09f3f1d400b9cc443b85cf7a107e22eb74444fe309d637f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=aa07fcc309862359&x-notion-source=api)
