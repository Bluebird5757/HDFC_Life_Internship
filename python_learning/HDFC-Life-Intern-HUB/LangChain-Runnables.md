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
fetched_at: '2026-12-31T04:18:21.024Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZMUQ7455%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041815Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQC5NEuYPZHoZp2NkZ7KkcfDZwmcoPCwDiN68LjJjBj2YgIgCLF0Jytv%2B44nJhoymVQBYrnUf%2BcPczLRC73PXeQ6oYcqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNxQ5LDiA7LQ58SnqirrA4t5SLcz3OOkQdJltzOfha%2BeM5iqWuw5saMJ2T9WIQzrAdixfZxEte%2BalNWnbBKUy9nl52VOgD2rZQQBRDbV%2BE6BT1L5F9kXRsoLTemdqETIjPhW2jg7qXsfzNVygvbsmv%2BwX8y%2BPuUX8yt77HmL0RqjA32wPDhvZhNZhyKzDJ%2BF5kdfcjwC1y1drCJz4dP1mwLiRPFlUMZxfeTIuyASgwOG8WkpKpvBMDnz2s%2Ba74Rx3hsTi8I7UajEddylTA%2FSwPOrWR2ZPiBwpXbv5BpPjrDLJQ0n1E9xoGDwRPqJeuV4pvDTVu8q14PhUOCETPFyBxd6rKWUdoxKjNufdcwpRZpuNGkwpfAkh%2B8tOs8%2FBSnf8FDimu2rtdRBgyrFitdbjMDdCxdcrRme%2FANBIId%2BsP9zD7WwGgy1QbRXN%2FyfpBCGyf%2BloLN%2BtGA5z%2BXzWwROpQv9wZSC2kO0AIkFXOVVtDniXQ%2FHTeeTsIQdN9Ysxy6vs%2BQCmk%2BWLDvzC1dyH7GfhP8uUPqlb975TsdqaFF0VgFIjGIDBJXpjktwJtX141QUFwrL3vEDhwdE0gnG2vlHN5H%2F9MRv76tKEgFHdM2WBowwZEib3u51Tm97cxSuciopyj3wBdm2hT0TOMnokEcBvKoGhasngJc7DdyZMOKd1tkGOpYBHE69K89p%2BwVgWyHZVCTwvkwvr2cUy3g8FEqO8yQABmxMjKJbUUwWFeAMviT%2FshEA6FJKbeyA9FBiW0gcCzL75oQbxufJ%2FRO1izYVXJ3UXD8cdJeVdDKOJnGbUyHA%2BX%2F0YL91hswJOBBxa%2FAUm6MDFQFyi6fNK17S8C63BRcDX7CrmLV%2BDYlLg41uYqUKWYCiMIjRc7ee&X-Amz-Signature=2a5fdfd46371e316041d1bcfd9a0689ef9d27002f91336ba6fd4d41ddacd1190&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=bd67a88a428bccc8&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZMUQ7455%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041815Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQC5NEuYPZHoZp2NkZ7KkcfDZwmcoPCwDiN68LjJjBj2YgIgCLF0Jytv%2B44nJhoymVQBYrnUf%2BcPczLRC73PXeQ6oYcqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNxQ5LDiA7LQ58SnqirrA4t5SLcz3OOkQdJltzOfha%2BeM5iqWuw5saMJ2T9WIQzrAdixfZxEte%2BalNWnbBKUy9nl52VOgD2rZQQBRDbV%2BE6BT1L5F9kXRsoLTemdqETIjPhW2jg7qXsfzNVygvbsmv%2BwX8y%2BPuUX8yt77HmL0RqjA32wPDhvZhNZhyKzDJ%2BF5kdfcjwC1y1drCJz4dP1mwLiRPFlUMZxfeTIuyASgwOG8WkpKpvBMDnz2s%2Ba74Rx3hsTi8I7UajEddylTA%2FSwPOrWR2ZPiBwpXbv5BpPjrDLJQ0n1E9xoGDwRPqJeuV4pvDTVu8q14PhUOCETPFyBxd6rKWUdoxKjNufdcwpRZpuNGkwpfAkh%2B8tOs8%2FBSnf8FDimu2rtdRBgyrFitdbjMDdCxdcrRme%2FANBIId%2BsP9zD7WwGgy1QbRXN%2FyfpBCGyf%2BloLN%2BtGA5z%2BXzWwROpQv9wZSC2kO0AIkFXOVVtDniXQ%2FHTeeTsIQdN9Ysxy6vs%2BQCmk%2BWLDvzC1dyH7GfhP8uUPqlb975TsdqaFF0VgFIjGIDBJXpjktwJtX141QUFwrL3vEDhwdE0gnG2vlHN5H%2F9MRv76tKEgFHdM2WBowwZEib3u51Tm97cxSuciopyj3wBdm2hT0TOMnokEcBvKoGhasngJc7DdyZMOKd1tkGOpYBHE69K89p%2BwVgWyHZVCTwvkwvr2cUy3g8FEqO8yQABmxMjKJbUUwWFeAMviT%2FshEA6FJKbeyA9FBiW0gcCzL75oQbxufJ%2FRO1izYVXJ3UXD8cdJeVdDKOJnGbUyHA%2BX%2F0YL91hswJOBBxa%2FAUm6MDFQFyi6fNK17S8C63BRcDX7CrmLV%2BDYlLg41uYqUKWYCiMIjRc7ee&X-Amz-Signature=f237ab082797129f4abdb3d29e023fa880e4b06e7ef77b5f9867eb8ea7780b8a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7385a5eefe81d480&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZMUQ7455%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041815Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQC5NEuYPZHoZp2NkZ7KkcfDZwmcoPCwDiN68LjJjBj2YgIgCLF0Jytv%2B44nJhoymVQBYrnUf%2BcPczLRC73PXeQ6oYcqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNxQ5LDiA7LQ58SnqirrA4t5SLcz3OOkQdJltzOfha%2BeM5iqWuw5saMJ2T9WIQzrAdixfZxEte%2BalNWnbBKUy9nl52VOgD2rZQQBRDbV%2BE6BT1L5F9kXRsoLTemdqETIjPhW2jg7qXsfzNVygvbsmv%2BwX8y%2BPuUX8yt77HmL0RqjA32wPDhvZhNZhyKzDJ%2BF5kdfcjwC1y1drCJz4dP1mwLiRPFlUMZxfeTIuyASgwOG8WkpKpvBMDnz2s%2Ba74Rx3hsTi8I7UajEddylTA%2FSwPOrWR2ZPiBwpXbv5BpPjrDLJQ0n1E9xoGDwRPqJeuV4pvDTVu8q14PhUOCETPFyBxd6rKWUdoxKjNufdcwpRZpuNGkwpfAkh%2B8tOs8%2FBSnf8FDimu2rtdRBgyrFitdbjMDdCxdcrRme%2FANBIId%2BsP9zD7WwGgy1QbRXN%2FyfpBCGyf%2BloLN%2BtGA5z%2BXzWwROpQv9wZSC2kO0AIkFXOVVtDniXQ%2FHTeeTsIQdN9Ysxy6vs%2BQCmk%2BWLDvzC1dyH7GfhP8uUPqlb975TsdqaFF0VgFIjGIDBJXpjktwJtX141QUFwrL3vEDhwdE0gnG2vlHN5H%2F9MRv76tKEgFHdM2WBowwZEib3u51Tm97cxSuciopyj3wBdm2hT0TOMnokEcBvKoGhasngJc7DdyZMOKd1tkGOpYBHE69K89p%2BwVgWyHZVCTwvkwvr2cUy3g8FEqO8yQABmxMjKJbUUwWFeAMviT%2FshEA6FJKbeyA9FBiW0gcCzL75oQbxufJ%2FRO1izYVXJ3UXD8cdJeVdDKOJnGbUyHA%2BX%2F0YL91hswJOBBxa%2FAUm6MDFQFyi6fNK17S8C63BRcDX7CrmLV%2BDYlLg41uYqUKWYCiMIjRc7ee&X-Amz-Signature=38161115ecfaee48576c73640005533d97472a126dcec3ebd4bce00e1759467c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5b798977e0b50ac7&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZMUQ7455%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041815Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQC5NEuYPZHoZp2NkZ7KkcfDZwmcoPCwDiN68LjJjBj2YgIgCLF0Jytv%2B44nJhoymVQBYrnUf%2BcPczLRC73PXeQ6oYcqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNxQ5LDiA7LQ58SnqirrA4t5SLcz3OOkQdJltzOfha%2BeM5iqWuw5saMJ2T9WIQzrAdixfZxEte%2BalNWnbBKUy9nl52VOgD2rZQQBRDbV%2BE6BT1L5F9kXRsoLTemdqETIjPhW2jg7qXsfzNVygvbsmv%2BwX8y%2BPuUX8yt77HmL0RqjA32wPDhvZhNZhyKzDJ%2BF5kdfcjwC1y1drCJz4dP1mwLiRPFlUMZxfeTIuyASgwOG8WkpKpvBMDnz2s%2Ba74Rx3hsTi8I7UajEddylTA%2FSwPOrWR2ZPiBwpXbv5BpPjrDLJQ0n1E9xoGDwRPqJeuV4pvDTVu8q14PhUOCETPFyBxd6rKWUdoxKjNufdcwpRZpuNGkwpfAkh%2B8tOs8%2FBSnf8FDimu2rtdRBgyrFitdbjMDdCxdcrRme%2FANBIId%2BsP9zD7WwGgy1QbRXN%2FyfpBCGyf%2BloLN%2BtGA5z%2BXzWwROpQv9wZSC2kO0AIkFXOVVtDniXQ%2FHTeeTsIQdN9Ysxy6vs%2BQCmk%2BWLDvzC1dyH7GfhP8uUPqlb975TsdqaFF0VgFIjGIDBJXpjktwJtX141QUFwrL3vEDhwdE0gnG2vlHN5H%2F9MRv76tKEgFHdM2WBowwZEib3u51Tm97cxSuciopyj3wBdm2hT0TOMnokEcBvKoGhasngJc7DdyZMOKd1tkGOpYBHE69K89p%2BwVgWyHZVCTwvkwvr2cUy3g8FEqO8yQABmxMjKJbUUwWFeAMviT%2FshEA6FJKbeyA9FBiW0gcCzL75oQbxufJ%2FRO1izYVXJ3UXD8cdJeVdDKOJnGbUyHA%2BX%2F0YL91hswJOBBxa%2FAUm6MDFQFyi6fNK17S8C63BRcDX7CrmLV%2BDYlLg41uYqUKWYCiMIjRc7ee&X-Amz-Signature=dbc6c03146f45731794a4c51e9e3def66a3a42c6290fba39fd108662bbaccee3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5ee711d858d62d0f&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZMUQ7455%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041815Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQC5NEuYPZHoZp2NkZ7KkcfDZwmcoPCwDiN68LjJjBj2YgIgCLF0Jytv%2B44nJhoymVQBYrnUf%2BcPczLRC73PXeQ6oYcqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNxQ5LDiA7LQ58SnqirrA4t5SLcz3OOkQdJltzOfha%2BeM5iqWuw5saMJ2T9WIQzrAdixfZxEte%2BalNWnbBKUy9nl52VOgD2rZQQBRDbV%2BE6BT1L5F9kXRsoLTemdqETIjPhW2jg7qXsfzNVygvbsmv%2BwX8y%2BPuUX8yt77HmL0RqjA32wPDhvZhNZhyKzDJ%2BF5kdfcjwC1y1drCJz4dP1mwLiRPFlUMZxfeTIuyASgwOG8WkpKpvBMDnz2s%2Ba74Rx3hsTi8I7UajEddylTA%2FSwPOrWR2ZPiBwpXbv5BpPjrDLJQ0n1E9xoGDwRPqJeuV4pvDTVu8q14PhUOCETPFyBxd6rKWUdoxKjNufdcwpRZpuNGkwpfAkh%2B8tOs8%2FBSnf8FDimu2rtdRBgyrFitdbjMDdCxdcrRme%2FANBIId%2BsP9zD7WwGgy1QbRXN%2FyfpBCGyf%2BloLN%2BtGA5z%2BXzWwROpQv9wZSC2kO0AIkFXOVVtDniXQ%2FHTeeTsIQdN9Ysxy6vs%2BQCmk%2BWLDvzC1dyH7GfhP8uUPqlb975TsdqaFF0VgFIjGIDBJXpjktwJtX141QUFwrL3vEDhwdE0gnG2vlHN5H%2F9MRv76tKEgFHdM2WBowwZEib3u51Tm97cxSuciopyj3wBdm2hT0TOMnokEcBvKoGhasngJc7DdyZMOKd1tkGOpYBHE69K89p%2BwVgWyHZVCTwvkwvr2cUy3g8FEqO8yQABmxMjKJbUUwWFeAMviT%2FshEA6FJKbeyA9FBiW0gcCzL75oQbxufJ%2FRO1izYVXJ3UXD8cdJeVdDKOJnGbUyHA%2BX%2F0YL91hswJOBBxa%2FAUm6MDFQFyi6fNK17S8C63BRcDX7CrmLV%2BDYlLg41uYqUKWYCiMIjRc7ee&X-Amz-Signature=a384f9d049958351c85d4a965d341f5454dc1aac2aadf4d4862b1cfaef3b50e3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a66650b666066374&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZMUQ7455%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041815Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQC5NEuYPZHoZp2NkZ7KkcfDZwmcoPCwDiN68LjJjBj2YgIgCLF0Jytv%2B44nJhoymVQBYrnUf%2BcPczLRC73PXeQ6oYcqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNxQ5LDiA7LQ58SnqirrA4t5SLcz3OOkQdJltzOfha%2BeM5iqWuw5saMJ2T9WIQzrAdixfZxEte%2BalNWnbBKUy9nl52VOgD2rZQQBRDbV%2BE6BT1L5F9kXRsoLTemdqETIjPhW2jg7qXsfzNVygvbsmv%2BwX8y%2BPuUX8yt77HmL0RqjA32wPDhvZhNZhyKzDJ%2BF5kdfcjwC1y1drCJz4dP1mwLiRPFlUMZxfeTIuyASgwOG8WkpKpvBMDnz2s%2Ba74Rx3hsTi8I7UajEddylTA%2FSwPOrWR2ZPiBwpXbv5BpPjrDLJQ0n1E9xoGDwRPqJeuV4pvDTVu8q14PhUOCETPFyBxd6rKWUdoxKjNufdcwpRZpuNGkwpfAkh%2B8tOs8%2FBSnf8FDimu2rtdRBgyrFitdbjMDdCxdcrRme%2FANBIId%2BsP9zD7WwGgy1QbRXN%2FyfpBCGyf%2BloLN%2BtGA5z%2BXzWwROpQv9wZSC2kO0AIkFXOVVtDniXQ%2FHTeeTsIQdN9Ysxy6vs%2BQCmk%2BWLDvzC1dyH7GfhP8uUPqlb975TsdqaFF0VgFIjGIDBJXpjktwJtX141QUFwrL3vEDhwdE0gnG2vlHN5H%2F9MRv76tKEgFHdM2WBowwZEib3u51Tm97cxSuciopyj3wBdm2hT0TOMnokEcBvKoGhasngJc7DdyZMOKd1tkGOpYBHE69K89p%2BwVgWyHZVCTwvkwvr2cUy3g8FEqO8yQABmxMjKJbUUwWFeAMviT%2FshEA6FJKbeyA9FBiW0gcCzL75oQbxufJ%2FRO1izYVXJ3UXD8cdJeVdDKOJnGbUyHA%2BX%2F0YL91hswJOBBxa%2FAUm6MDFQFyi6fNK17S8C63BRcDX7CrmLV%2BDYlLg41uYqUKWYCiMIjRc7ee&X-Amz-Signature=ac02c1b6107dd722ca57c7fc1396d09e52cdb7d432b75c572c3f6664838adfa6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=93369dcaedd66eb7&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZMUQ7455%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041815Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQC5NEuYPZHoZp2NkZ7KkcfDZwmcoPCwDiN68LjJjBj2YgIgCLF0Jytv%2B44nJhoymVQBYrnUf%2BcPczLRC73PXeQ6oYcqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNxQ5LDiA7LQ58SnqirrA4t5SLcz3OOkQdJltzOfha%2BeM5iqWuw5saMJ2T9WIQzrAdixfZxEte%2BalNWnbBKUy9nl52VOgD2rZQQBRDbV%2BE6BT1L5F9kXRsoLTemdqETIjPhW2jg7qXsfzNVygvbsmv%2BwX8y%2BPuUX8yt77HmL0RqjA32wPDhvZhNZhyKzDJ%2BF5kdfcjwC1y1drCJz4dP1mwLiRPFlUMZxfeTIuyASgwOG8WkpKpvBMDnz2s%2Ba74Rx3hsTi8I7UajEddylTA%2FSwPOrWR2ZPiBwpXbv5BpPjrDLJQ0n1E9xoGDwRPqJeuV4pvDTVu8q14PhUOCETPFyBxd6rKWUdoxKjNufdcwpRZpuNGkwpfAkh%2B8tOs8%2FBSnf8FDimu2rtdRBgyrFitdbjMDdCxdcrRme%2FANBIId%2BsP9zD7WwGgy1QbRXN%2FyfpBCGyf%2BloLN%2BtGA5z%2BXzWwROpQv9wZSC2kO0AIkFXOVVtDniXQ%2FHTeeTsIQdN9Ysxy6vs%2BQCmk%2BWLDvzC1dyH7GfhP8uUPqlb975TsdqaFF0VgFIjGIDBJXpjktwJtX141QUFwrL3vEDhwdE0gnG2vlHN5H%2F9MRv76tKEgFHdM2WBowwZEib3u51Tm97cxSuciopyj3wBdm2hT0TOMnokEcBvKoGhasngJc7DdyZMOKd1tkGOpYBHE69K89p%2BwVgWyHZVCTwvkwvr2cUy3g8FEqO8yQABmxMjKJbUUwWFeAMviT%2FshEA6FJKbeyA9FBiW0gcCzL75oQbxufJ%2FRO1izYVXJ3UXD8cdJeVdDKOJnGbUyHA%2BX%2F0YL91hswJOBBxa%2FAUm6MDFQFyi6fNK17S8C63BRcDX7CrmLV%2BDYlLg41uYqUKWYCiMIjRc7ee&X-Amz-Signature=ab0c3b4e83bc4b241f725e16dfe30c006851d0a943be5f040dcb09fdc51f4b6a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=cb92ad552c642d8a&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZMUQ7455%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041815Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQC5NEuYPZHoZp2NkZ7KkcfDZwmcoPCwDiN68LjJjBj2YgIgCLF0Jytv%2B44nJhoymVQBYrnUf%2BcPczLRC73PXeQ6oYcqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNxQ5LDiA7LQ58SnqirrA4t5SLcz3OOkQdJltzOfha%2BeM5iqWuw5saMJ2T9WIQzrAdixfZxEte%2BalNWnbBKUy9nl52VOgD2rZQQBRDbV%2BE6BT1L5F9kXRsoLTemdqETIjPhW2jg7qXsfzNVygvbsmv%2BwX8y%2BPuUX8yt77HmL0RqjA32wPDhvZhNZhyKzDJ%2BF5kdfcjwC1y1drCJz4dP1mwLiRPFlUMZxfeTIuyASgwOG8WkpKpvBMDnz2s%2Ba74Rx3hsTi8I7UajEddylTA%2FSwPOrWR2ZPiBwpXbv5BpPjrDLJQ0n1E9xoGDwRPqJeuV4pvDTVu8q14PhUOCETPFyBxd6rKWUdoxKjNufdcwpRZpuNGkwpfAkh%2B8tOs8%2FBSnf8FDimu2rtdRBgyrFitdbjMDdCxdcrRme%2FANBIId%2BsP9zD7WwGgy1QbRXN%2FyfpBCGyf%2BloLN%2BtGA5z%2BXzWwROpQv9wZSC2kO0AIkFXOVVtDniXQ%2FHTeeTsIQdN9Ysxy6vs%2BQCmk%2BWLDvzC1dyH7GfhP8uUPqlb975TsdqaFF0VgFIjGIDBJXpjktwJtX141QUFwrL3vEDhwdE0gnG2vlHN5H%2F9MRv76tKEgFHdM2WBowwZEib3u51Tm97cxSuciopyj3wBdm2hT0TOMnokEcBvKoGhasngJc7DdyZMOKd1tkGOpYBHE69K89p%2BwVgWyHZVCTwvkwvr2cUy3g8FEqO8yQABmxMjKJbUUwWFeAMviT%2FshEA6FJKbeyA9FBiW0gcCzL75oQbxufJ%2FRO1izYVXJ3UXD8cdJeVdDKOJnGbUyHA%2BX%2F0YL91hswJOBBxa%2FAUm6MDFQFyi6fNK17S8C63BRcDX7CrmLV%2BDYlLg41uYqUKWYCiMIjRc7ee&X-Amz-Signature=12dac67ec4e97fb3032d8355f4c51ac209033c9780480704c3d5653d4974152c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=817caabe4d182ba5&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ZMUQ7455%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T041815Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQC5NEuYPZHoZp2NkZ7KkcfDZwmcoPCwDiN68LjJjBj2YgIgCLF0Jytv%2B44nJhoymVQBYrnUf%2BcPczLRC73PXeQ6oYcqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDNxQ5LDiA7LQ58SnqirrA4t5SLcz3OOkQdJltzOfha%2BeM5iqWuw5saMJ2T9WIQzrAdixfZxEte%2BalNWnbBKUy9nl52VOgD2rZQQBRDbV%2BE6BT1L5F9kXRsoLTemdqETIjPhW2jg7qXsfzNVygvbsmv%2BwX8y%2BPuUX8yt77HmL0RqjA32wPDhvZhNZhyKzDJ%2BF5kdfcjwC1y1drCJz4dP1mwLiRPFlUMZxfeTIuyASgwOG8WkpKpvBMDnz2s%2Ba74Rx3hsTi8I7UajEddylTA%2FSwPOrWR2ZPiBwpXbv5BpPjrDLJQ0n1E9xoGDwRPqJeuV4pvDTVu8q14PhUOCETPFyBxd6rKWUdoxKjNufdcwpRZpuNGkwpfAkh%2B8tOs8%2FBSnf8FDimu2rtdRBgyrFitdbjMDdCxdcrRme%2FANBIId%2BsP9zD7WwGgy1QbRXN%2FyfpBCGyf%2BloLN%2BtGA5z%2BXzWwROpQv9wZSC2kO0AIkFXOVVtDniXQ%2FHTeeTsIQdN9Ysxy6vs%2BQCmk%2BWLDvzC1dyH7GfhP8uUPqlb975TsdqaFF0VgFIjGIDBJXpjktwJtX141QUFwrL3vEDhwdE0gnG2vlHN5H%2F9MRv76tKEgFHdM2WBowwZEib3u51Tm97cxSuciopyj3wBdm2hT0TOMnokEcBvKoGhasngJc7DdyZMOKd1tkGOpYBHE69K89p%2BwVgWyHZVCTwvkwvr2cUy3g8FEqO8yQABmxMjKJbUUwWFeAMviT%2FshEA6FJKbeyA9FBiW0gcCzL75oQbxufJ%2FRO1izYVXJ3UXD8cdJeVdDKOJnGbUyHA%2BX%2F0YL91hswJOBBxa%2FAUm6MDFQFyi6fNK17S8C63BRcDX7CrmLV%2BDYlLg41uYqUKWYCiMIjRc7ee&X-Amz-Signature=cb2e22d745dc386cbf96262e089fce705ed7d8cbbd9b54146ff7b489af3e8370&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a989a7b48d2bc5f9&x-notion-source=api)
