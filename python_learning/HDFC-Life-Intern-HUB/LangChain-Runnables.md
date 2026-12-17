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
fetched_at: '2026-12-17T03:53:28.244Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XSTVXKUB%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035323Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIG6jB69vMN3KGj5lKB%2BuS6SF1RVQprp3PR2ucDzpxWNaAiAWDZda1Mp28StLBQPnG5JnkubGvi%2FxDQRlGyCYK4tmbSqIBAis%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMyfhABlbxceEp32lnKtwD3%2FODJ6jmZgo0ac3A6irfe55R9r0d6mJThixz9QBDijjs1%2BzX0T6lSI%2BdGdG7d2HPBtc4fuH7pq3m4VSmCORusCTK4gPR8IQjH5D7BH%2BK9GwH21e0aCyYnHjh5SFRx9f7z0pu28o4iegYZ0QvYdY6kNcFZqs4xIyJ0EBN1akAwEbeLVIpOhfhje3JjdDaQBlaRM%2BysRIbYz0SJ7dVRXZRw9LifFH4Lp4cEVh8fXQcKBQOiSM5H4pN8Gd56ZWtm1G%2BaIIF8nStJOCwJJtQ7pdRojYfHEyut13vN0yp0nJ4O0m9o1Mz2H0YJByAhy9VBUOmXDkmYL0BGr93B1PDjLh%2FbeCt1VAhwpH3unP2T%2BKYL6ALDL0txjfLTOqTIkheYXR%2FgbOZrzyaazwI9HVR0KMEmCYO0cqLHNJnmuQnsvXtKgncaFe%2FFZHC4AynUtf3u2aZPVaeY0VSIA0QFhClW71FizYMwYz%2BtVkyIhFtnGSt2sRnaHNrdNLC5Wn9dpMfeiVrvX%2BFmQ8WqxEQiHnfttZCg%2BHtB9nYuSjE7jkimsiRe4IvhgHYpVa46G7Xsscu3GFeJkncUwCaiQGZ%2BEzAwQLl5wGW1cgn2cbWqF8xP9Xrr%2BlhDyZTaLFA1Kpc5v4w%2B5%2BN2QY6pgFFfcLl25wb5V9oPM1Gb4bdsQ4sjEWoZMW6j%2FH6TPVJieidMKku6ce4CjzY%2FUIs6WiMqiv%2FYL5%2BUknCb3OS0BYGqin4z50ErXSj%2BNEDgIHBbFvpuk0TuB1Apc9o7MwRH3F%2BEOY1d4pYFPceCn6lbqV6nd%2FN%2FcfhfnSxA4ALS9WqjxOsFg9EergJtaiCXFVmwfRd5trsbxCgywv9%2FohmdXobI0dAZBK9&X-Amz-Signature=b9ca366d8d725c9d8bd5b0ec501504f19b4dd9849fe595382a40df24363076fd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=345d40f3f686ccff&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XSTVXKUB%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035323Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIG6jB69vMN3KGj5lKB%2BuS6SF1RVQprp3PR2ucDzpxWNaAiAWDZda1Mp28StLBQPnG5JnkubGvi%2FxDQRlGyCYK4tmbSqIBAis%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMyfhABlbxceEp32lnKtwD3%2FODJ6jmZgo0ac3A6irfe55R9r0d6mJThixz9QBDijjs1%2BzX0T6lSI%2BdGdG7d2HPBtc4fuH7pq3m4VSmCORusCTK4gPR8IQjH5D7BH%2BK9GwH21e0aCyYnHjh5SFRx9f7z0pu28o4iegYZ0QvYdY6kNcFZqs4xIyJ0EBN1akAwEbeLVIpOhfhje3JjdDaQBlaRM%2BysRIbYz0SJ7dVRXZRw9LifFH4Lp4cEVh8fXQcKBQOiSM5H4pN8Gd56ZWtm1G%2BaIIF8nStJOCwJJtQ7pdRojYfHEyut13vN0yp0nJ4O0m9o1Mz2H0YJByAhy9VBUOmXDkmYL0BGr93B1PDjLh%2FbeCt1VAhwpH3unP2T%2BKYL6ALDL0txjfLTOqTIkheYXR%2FgbOZrzyaazwI9HVR0KMEmCYO0cqLHNJnmuQnsvXtKgncaFe%2FFZHC4AynUtf3u2aZPVaeY0VSIA0QFhClW71FizYMwYz%2BtVkyIhFtnGSt2sRnaHNrdNLC5Wn9dpMfeiVrvX%2BFmQ8WqxEQiHnfttZCg%2BHtB9nYuSjE7jkimsiRe4IvhgHYpVa46G7Xsscu3GFeJkncUwCaiQGZ%2BEzAwQLl5wGW1cgn2cbWqF8xP9Xrr%2BlhDyZTaLFA1Kpc5v4w%2B5%2BN2QY6pgFFfcLl25wb5V9oPM1Gb4bdsQ4sjEWoZMW6j%2FH6TPVJieidMKku6ce4CjzY%2FUIs6WiMqiv%2FYL5%2BUknCb3OS0BYGqin4z50ErXSj%2BNEDgIHBbFvpuk0TuB1Apc9o7MwRH3F%2BEOY1d4pYFPceCn6lbqV6nd%2FN%2FcfhfnSxA4ALS9WqjxOsFg9EergJtaiCXFVmwfRd5trsbxCgywv9%2FohmdXobI0dAZBK9&X-Amz-Signature=ae52e5aa268a5d256b895565111cd7c0d54cc9af98b1510592f21a6f43d19308&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=cae9fefe93e11777&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XSTVXKUB%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035323Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIG6jB69vMN3KGj5lKB%2BuS6SF1RVQprp3PR2ucDzpxWNaAiAWDZda1Mp28StLBQPnG5JnkubGvi%2FxDQRlGyCYK4tmbSqIBAis%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMyfhABlbxceEp32lnKtwD3%2FODJ6jmZgo0ac3A6irfe55R9r0d6mJThixz9QBDijjs1%2BzX0T6lSI%2BdGdG7d2HPBtc4fuH7pq3m4VSmCORusCTK4gPR8IQjH5D7BH%2BK9GwH21e0aCyYnHjh5SFRx9f7z0pu28o4iegYZ0QvYdY6kNcFZqs4xIyJ0EBN1akAwEbeLVIpOhfhje3JjdDaQBlaRM%2BysRIbYz0SJ7dVRXZRw9LifFH4Lp4cEVh8fXQcKBQOiSM5H4pN8Gd56ZWtm1G%2BaIIF8nStJOCwJJtQ7pdRojYfHEyut13vN0yp0nJ4O0m9o1Mz2H0YJByAhy9VBUOmXDkmYL0BGr93B1PDjLh%2FbeCt1VAhwpH3unP2T%2BKYL6ALDL0txjfLTOqTIkheYXR%2FgbOZrzyaazwI9HVR0KMEmCYO0cqLHNJnmuQnsvXtKgncaFe%2FFZHC4AynUtf3u2aZPVaeY0VSIA0QFhClW71FizYMwYz%2BtVkyIhFtnGSt2sRnaHNrdNLC5Wn9dpMfeiVrvX%2BFmQ8WqxEQiHnfttZCg%2BHtB9nYuSjE7jkimsiRe4IvhgHYpVa46G7Xsscu3GFeJkncUwCaiQGZ%2BEzAwQLl5wGW1cgn2cbWqF8xP9Xrr%2BlhDyZTaLFA1Kpc5v4w%2B5%2BN2QY6pgFFfcLl25wb5V9oPM1Gb4bdsQ4sjEWoZMW6j%2FH6TPVJieidMKku6ce4CjzY%2FUIs6WiMqiv%2FYL5%2BUknCb3OS0BYGqin4z50ErXSj%2BNEDgIHBbFvpuk0TuB1Apc9o7MwRH3F%2BEOY1d4pYFPceCn6lbqV6nd%2FN%2FcfhfnSxA4ALS9WqjxOsFg9EergJtaiCXFVmwfRd5trsbxCgywv9%2FohmdXobI0dAZBK9&X-Amz-Signature=78484caa8e2b9eb494982f7fa1093fdfabd52965b936e18d8d1cc3b37e7c8541&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=69339f3cc991cf4e&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XSTVXKUB%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035323Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIG6jB69vMN3KGj5lKB%2BuS6SF1RVQprp3PR2ucDzpxWNaAiAWDZda1Mp28StLBQPnG5JnkubGvi%2FxDQRlGyCYK4tmbSqIBAis%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMyfhABlbxceEp32lnKtwD3%2FODJ6jmZgo0ac3A6irfe55R9r0d6mJThixz9QBDijjs1%2BzX0T6lSI%2BdGdG7d2HPBtc4fuH7pq3m4VSmCORusCTK4gPR8IQjH5D7BH%2BK9GwH21e0aCyYnHjh5SFRx9f7z0pu28o4iegYZ0QvYdY6kNcFZqs4xIyJ0EBN1akAwEbeLVIpOhfhje3JjdDaQBlaRM%2BysRIbYz0SJ7dVRXZRw9LifFH4Lp4cEVh8fXQcKBQOiSM5H4pN8Gd56ZWtm1G%2BaIIF8nStJOCwJJtQ7pdRojYfHEyut13vN0yp0nJ4O0m9o1Mz2H0YJByAhy9VBUOmXDkmYL0BGr93B1PDjLh%2FbeCt1VAhwpH3unP2T%2BKYL6ALDL0txjfLTOqTIkheYXR%2FgbOZrzyaazwI9HVR0KMEmCYO0cqLHNJnmuQnsvXtKgncaFe%2FFZHC4AynUtf3u2aZPVaeY0VSIA0QFhClW71FizYMwYz%2BtVkyIhFtnGSt2sRnaHNrdNLC5Wn9dpMfeiVrvX%2BFmQ8WqxEQiHnfttZCg%2BHtB9nYuSjE7jkimsiRe4IvhgHYpVa46G7Xsscu3GFeJkncUwCaiQGZ%2BEzAwQLl5wGW1cgn2cbWqF8xP9Xrr%2BlhDyZTaLFA1Kpc5v4w%2B5%2BN2QY6pgFFfcLl25wb5V9oPM1Gb4bdsQ4sjEWoZMW6j%2FH6TPVJieidMKku6ce4CjzY%2FUIs6WiMqiv%2FYL5%2BUknCb3OS0BYGqin4z50ErXSj%2BNEDgIHBbFvpuk0TuB1Apc9o7MwRH3F%2BEOY1d4pYFPceCn6lbqV6nd%2FN%2FcfhfnSxA4ALS9WqjxOsFg9EergJtaiCXFVmwfRd5trsbxCgywv9%2FohmdXobI0dAZBK9&X-Amz-Signature=809f4158c38a2ac9a8cb3fada84a7364ae1a12fcd0fa1ea2f5995469d71d3911&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=438ef72e3dff51e8&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XSTVXKUB%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035323Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIG6jB69vMN3KGj5lKB%2BuS6SF1RVQprp3PR2ucDzpxWNaAiAWDZda1Mp28StLBQPnG5JnkubGvi%2FxDQRlGyCYK4tmbSqIBAis%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMyfhABlbxceEp32lnKtwD3%2FODJ6jmZgo0ac3A6irfe55R9r0d6mJThixz9QBDijjs1%2BzX0T6lSI%2BdGdG7d2HPBtc4fuH7pq3m4VSmCORusCTK4gPR8IQjH5D7BH%2BK9GwH21e0aCyYnHjh5SFRx9f7z0pu28o4iegYZ0QvYdY6kNcFZqs4xIyJ0EBN1akAwEbeLVIpOhfhje3JjdDaQBlaRM%2BysRIbYz0SJ7dVRXZRw9LifFH4Lp4cEVh8fXQcKBQOiSM5H4pN8Gd56ZWtm1G%2BaIIF8nStJOCwJJtQ7pdRojYfHEyut13vN0yp0nJ4O0m9o1Mz2H0YJByAhy9VBUOmXDkmYL0BGr93B1PDjLh%2FbeCt1VAhwpH3unP2T%2BKYL6ALDL0txjfLTOqTIkheYXR%2FgbOZrzyaazwI9HVR0KMEmCYO0cqLHNJnmuQnsvXtKgncaFe%2FFZHC4AynUtf3u2aZPVaeY0VSIA0QFhClW71FizYMwYz%2BtVkyIhFtnGSt2sRnaHNrdNLC5Wn9dpMfeiVrvX%2BFmQ8WqxEQiHnfttZCg%2BHtB9nYuSjE7jkimsiRe4IvhgHYpVa46G7Xsscu3GFeJkncUwCaiQGZ%2BEzAwQLl5wGW1cgn2cbWqF8xP9Xrr%2BlhDyZTaLFA1Kpc5v4w%2B5%2BN2QY6pgFFfcLl25wb5V9oPM1Gb4bdsQ4sjEWoZMW6j%2FH6TPVJieidMKku6ce4CjzY%2FUIs6WiMqiv%2FYL5%2BUknCb3OS0BYGqin4z50ErXSj%2BNEDgIHBbFvpuk0TuB1Apc9o7MwRH3F%2BEOY1d4pYFPceCn6lbqV6nd%2FN%2FcfhfnSxA4ALS9WqjxOsFg9EergJtaiCXFVmwfRd5trsbxCgywv9%2FohmdXobI0dAZBK9&X-Amz-Signature=d226b4c69cdb8c03a915944b732d141c9cbe2ec03121f403c6a7d06b217225c3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=543ac22996bbc289&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XSTVXKUB%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035323Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIG6jB69vMN3KGj5lKB%2BuS6SF1RVQprp3PR2ucDzpxWNaAiAWDZda1Mp28StLBQPnG5JnkubGvi%2FxDQRlGyCYK4tmbSqIBAis%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMyfhABlbxceEp32lnKtwD3%2FODJ6jmZgo0ac3A6irfe55R9r0d6mJThixz9QBDijjs1%2BzX0T6lSI%2BdGdG7d2HPBtc4fuH7pq3m4VSmCORusCTK4gPR8IQjH5D7BH%2BK9GwH21e0aCyYnHjh5SFRx9f7z0pu28o4iegYZ0QvYdY6kNcFZqs4xIyJ0EBN1akAwEbeLVIpOhfhje3JjdDaQBlaRM%2BysRIbYz0SJ7dVRXZRw9LifFH4Lp4cEVh8fXQcKBQOiSM5H4pN8Gd56ZWtm1G%2BaIIF8nStJOCwJJtQ7pdRojYfHEyut13vN0yp0nJ4O0m9o1Mz2H0YJByAhy9VBUOmXDkmYL0BGr93B1PDjLh%2FbeCt1VAhwpH3unP2T%2BKYL6ALDL0txjfLTOqTIkheYXR%2FgbOZrzyaazwI9HVR0KMEmCYO0cqLHNJnmuQnsvXtKgncaFe%2FFZHC4AynUtf3u2aZPVaeY0VSIA0QFhClW71FizYMwYz%2BtVkyIhFtnGSt2sRnaHNrdNLC5Wn9dpMfeiVrvX%2BFmQ8WqxEQiHnfttZCg%2BHtB9nYuSjE7jkimsiRe4IvhgHYpVa46G7Xsscu3GFeJkncUwCaiQGZ%2BEzAwQLl5wGW1cgn2cbWqF8xP9Xrr%2BlhDyZTaLFA1Kpc5v4w%2B5%2BN2QY6pgFFfcLl25wb5V9oPM1Gb4bdsQ4sjEWoZMW6j%2FH6TPVJieidMKku6ce4CjzY%2FUIs6WiMqiv%2FYL5%2BUknCb3OS0BYGqin4z50ErXSj%2BNEDgIHBbFvpuk0TuB1Apc9o7MwRH3F%2BEOY1d4pYFPceCn6lbqV6nd%2FN%2FcfhfnSxA4ALS9WqjxOsFg9EergJtaiCXFVmwfRd5trsbxCgywv9%2FohmdXobI0dAZBK9&X-Amz-Signature=3a880b98f53687f922beee3ec9f1a8a9ed2da540659e3e6c2bc688da80546563&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ce12db6ba435aa06&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XSTVXKUB%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035323Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIG6jB69vMN3KGj5lKB%2BuS6SF1RVQprp3PR2ucDzpxWNaAiAWDZda1Mp28StLBQPnG5JnkubGvi%2FxDQRlGyCYK4tmbSqIBAis%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMyfhABlbxceEp32lnKtwD3%2FODJ6jmZgo0ac3A6irfe55R9r0d6mJThixz9QBDijjs1%2BzX0T6lSI%2BdGdG7d2HPBtc4fuH7pq3m4VSmCORusCTK4gPR8IQjH5D7BH%2BK9GwH21e0aCyYnHjh5SFRx9f7z0pu28o4iegYZ0QvYdY6kNcFZqs4xIyJ0EBN1akAwEbeLVIpOhfhje3JjdDaQBlaRM%2BysRIbYz0SJ7dVRXZRw9LifFH4Lp4cEVh8fXQcKBQOiSM5H4pN8Gd56ZWtm1G%2BaIIF8nStJOCwJJtQ7pdRojYfHEyut13vN0yp0nJ4O0m9o1Mz2H0YJByAhy9VBUOmXDkmYL0BGr93B1PDjLh%2FbeCt1VAhwpH3unP2T%2BKYL6ALDL0txjfLTOqTIkheYXR%2FgbOZrzyaazwI9HVR0KMEmCYO0cqLHNJnmuQnsvXtKgncaFe%2FFZHC4AynUtf3u2aZPVaeY0VSIA0QFhClW71FizYMwYz%2BtVkyIhFtnGSt2sRnaHNrdNLC5Wn9dpMfeiVrvX%2BFmQ8WqxEQiHnfttZCg%2BHtB9nYuSjE7jkimsiRe4IvhgHYpVa46G7Xsscu3GFeJkncUwCaiQGZ%2BEzAwQLl5wGW1cgn2cbWqF8xP9Xrr%2BlhDyZTaLFA1Kpc5v4w%2B5%2BN2QY6pgFFfcLl25wb5V9oPM1Gb4bdsQ4sjEWoZMW6j%2FH6TPVJieidMKku6ce4CjzY%2FUIs6WiMqiv%2FYL5%2BUknCb3OS0BYGqin4z50ErXSj%2BNEDgIHBbFvpuk0TuB1Apc9o7MwRH3F%2BEOY1d4pYFPceCn6lbqV6nd%2FN%2FcfhfnSxA4ALS9WqjxOsFg9EergJtaiCXFVmwfRd5trsbxCgywv9%2FohmdXobI0dAZBK9&X-Amz-Signature=e6f564e37b2be15399cbe28b093b61d8048cbc1d7307f19d66b0d9e7aafb78f9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c2467a879f2e7c85&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XSTVXKUB%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035323Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIG6jB69vMN3KGj5lKB%2BuS6SF1RVQprp3PR2ucDzpxWNaAiAWDZda1Mp28StLBQPnG5JnkubGvi%2FxDQRlGyCYK4tmbSqIBAis%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMyfhABlbxceEp32lnKtwD3%2FODJ6jmZgo0ac3A6irfe55R9r0d6mJThixz9QBDijjs1%2BzX0T6lSI%2BdGdG7d2HPBtc4fuH7pq3m4VSmCORusCTK4gPR8IQjH5D7BH%2BK9GwH21e0aCyYnHjh5SFRx9f7z0pu28o4iegYZ0QvYdY6kNcFZqs4xIyJ0EBN1akAwEbeLVIpOhfhje3JjdDaQBlaRM%2BysRIbYz0SJ7dVRXZRw9LifFH4Lp4cEVh8fXQcKBQOiSM5H4pN8Gd56ZWtm1G%2BaIIF8nStJOCwJJtQ7pdRojYfHEyut13vN0yp0nJ4O0m9o1Mz2H0YJByAhy9VBUOmXDkmYL0BGr93B1PDjLh%2FbeCt1VAhwpH3unP2T%2BKYL6ALDL0txjfLTOqTIkheYXR%2FgbOZrzyaazwI9HVR0KMEmCYO0cqLHNJnmuQnsvXtKgncaFe%2FFZHC4AynUtf3u2aZPVaeY0VSIA0QFhClW71FizYMwYz%2BtVkyIhFtnGSt2sRnaHNrdNLC5Wn9dpMfeiVrvX%2BFmQ8WqxEQiHnfttZCg%2BHtB9nYuSjE7jkimsiRe4IvhgHYpVa46G7Xsscu3GFeJkncUwCaiQGZ%2BEzAwQLl5wGW1cgn2cbWqF8xP9Xrr%2BlhDyZTaLFA1Kpc5v4w%2B5%2BN2QY6pgFFfcLl25wb5V9oPM1Gb4bdsQ4sjEWoZMW6j%2FH6TPVJieidMKku6ce4CjzY%2FUIs6WiMqiv%2FYL5%2BUknCb3OS0BYGqin4z50ErXSj%2BNEDgIHBbFvpuk0TuB1Apc9o7MwRH3F%2BEOY1d4pYFPceCn6lbqV6nd%2FN%2FcfhfnSxA4ALS9WqjxOsFg9EergJtaiCXFVmwfRd5trsbxCgywv9%2FohmdXobI0dAZBK9&X-Amz-Signature=be257106513ab34df0f1dcabd953267e20d4085c87230e93e2ce5ee6f250dbfc&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4aa6c1416c698f61&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466XSTVXKUB%2F20261217%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261217T035323Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIG6jB69vMN3KGj5lKB%2BuS6SF1RVQprp3PR2ucDzpxWNaAiAWDZda1Mp28StLBQPnG5JnkubGvi%2FxDQRlGyCYK4tmbSqIBAis%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMyfhABlbxceEp32lnKtwD3%2FODJ6jmZgo0ac3A6irfe55R9r0d6mJThixz9QBDijjs1%2BzX0T6lSI%2BdGdG7d2HPBtc4fuH7pq3m4VSmCORusCTK4gPR8IQjH5D7BH%2BK9GwH21e0aCyYnHjh5SFRx9f7z0pu28o4iegYZ0QvYdY6kNcFZqs4xIyJ0EBN1akAwEbeLVIpOhfhje3JjdDaQBlaRM%2BysRIbYz0SJ7dVRXZRw9LifFH4Lp4cEVh8fXQcKBQOiSM5H4pN8Gd56ZWtm1G%2BaIIF8nStJOCwJJtQ7pdRojYfHEyut13vN0yp0nJ4O0m9o1Mz2H0YJByAhy9VBUOmXDkmYL0BGr93B1PDjLh%2FbeCt1VAhwpH3unP2T%2BKYL6ALDL0txjfLTOqTIkheYXR%2FgbOZrzyaazwI9HVR0KMEmCYO0cqLHNJnmuQnsvXtKgncaFe%2FFZHC4AynUtf3u2aZPVaeY0VSIA0QFhClW71FizYMwYz%2BtVkyIhFtnGSt2sRnaHNrdNLC5Wn9dpMfeiVrvX%2BFmQ8WqxEQiHnfttZCg%2BHtB9nYuSjE7jkimsiRe4IvhgHYpVa46G7Xsscu3GFeJkncUwCaiQGZ%2BEzAwQLl5wGW1cgn2cbWqF8xP9Xrr%2BlhDyZTaLFA1Kpc5v4w%2B5%2BN2QY6pgFFfcLl25wb5V9oPM1Gb4bdsQ4sjEWoZMW6j%2FH6TPVJieidMKku6ce4CjzY%2FUIs6WiMqiv%2FYL5%2BUknCb3OS0BYGqin4z50ErXSj%2BNEDgIHBbFvpuk0TuB1Apc9o7MwRH3F%2BEOY1d4pYFPceCn6lbqV6nd%2FN%2FcfhfnSxA4ALS9WqjxOsFg9EergJtaiCXFVmwfRd5trsbxCgywv9%2FohmdXobI0dAZBK9&X-Amz-Signature=28e6f29219081c10ddf0194c15edcae208ed9623bb39b1e07e4e325d9013d90f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d577e2e75f36d08d&x-notion-source=api)
