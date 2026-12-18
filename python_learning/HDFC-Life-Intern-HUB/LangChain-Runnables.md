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
fetched_at: '2026-12-18T03:10:29.519Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q5GVLZ2E%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T031024Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDDr2QWzpPfQKpFtpjvlB5QCptI6hqwo%2Fi0fe9NjLmB2AiA2C%2BUgjQRb8NasW9e5MTsccl2ECqcvi1bF9uFyJzMqniqIBAjD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMoxlKSYaVu3zbsu9YKtwDSHr%2F769k%2BEQhDM0WUfSeo8W2K3kX2Ozx09Qx3iQQA7ivNn4yWwZa0t%2BeLPgCp9BTkWO%2Bek3lFVhN%2F%2FIA5b8SRWfg9aR4VnpHLucPjyhz6ma8nbVPmvoIiCbsC4EaQk%2BY3BGOcv5CNH5N6O648OlgbhaMBE6lQ2LpNLZofQKMXOneqJpvI9hKU%2FcxbuEfTetL1BAV6rRYmNnsV%2F1L7%2FDULSYliAxIVlX9DUG%2B8TChUDgXjSf2zj4BzPZJqgf16VYA6bLuxd8sg%2BW%2BDruGHeMYebjb58OstpiyFP7aZSt5Q%2BH%2BYmXzAqqLy%2BTqjFy%2Bnfz1UaeS9Y0TTrp%2By5ZZ1%2FqOsLCNBkHOwN0bCuK8vP1UJZYrQTVIyD7xdUVMCtsx2HW8y%2B6eDgtM0hvG0Di6SJJi5MkwyUgZeFJxHPeHi6PCOwTINdqTDxvz%2Bq1FTApV5yWDiSZOp%2B46U5O%2FB8eHmM2zpl1ClnIeb3xUt86GiHUQneBD8ytpYYM3sUHHFcB1BCJSpNgtyM8BUy7pSQYV3qoQnMryE0BdtJqUU7tG5ixiAYrTIAETr854Z52tod7f9HiiuwRF8W%2Fj3yl25UYfkwsLHQ6MWP7vfXE1u0Es1de3z3%2FJA%2FjmBvQDhtpEcnkwrrWS2QY6pgGG0LRLbkIHdsiaDiLrLaIMzJiHvWoD5BtdTAeYwo5yKAAiuqWDBhEnIPtOPcfkqs1dLj6b%2BFdiyBI8fthXUBaySAyE%2BO09DxstWjPc0mJ7SBPHLtfZbwJAeAC68KY9mZPNJ7hg%2Bmx07VU%2BNr4lQXmNiZEmJrcEpdfPczNuRuVQCwTVSr4h6VkacDUzwl%2FKbEafcbQ2YsUDjdGPiIPqJulCIxSK7cfE&X-Amz-Signature=4fa7aafc8f8656c1ab0856092cb1ccc7a3621683e0e4512dcfdcdbfd6aadab2a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=925bf2ad0d064689&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q5GVLZ2E%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T031024Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDDr2QWzpPfQKpFtpjvlB5QCptI6hqwo%2Fi0fe9NjLmB2AiA2C%2BUgjQRb8NasW9e5MTsccl2ECqcvi1bF9uFyJzMqniqIBAjD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMoxlKSYaVu3zbsu9YKtwDSHr%2F769k%2BEQhDM0WUfSeo8W2K3kX2Ozx09Qx3iQQA7ivNn4yWwZa0t%2BeLPgCp9BTkWO%2Bek3lFVhN%2F%2FIA5b8SRWfg9aR4VnpHLucPjyhz6ma8nbVPmvoIiCbsC4EaQk%2BY3BGOcv5CNH5N6O648OlgbhaMBE6lQ2LpNLZofQKMXOneqJpvI9hKU%2FcxbuEfTetL1BAV6rRYmNnsV%2F1L7%2FDULSYliAxIVlX9DUG%2B8TChUDgXjSf2zj4BzPZJqgf16VYA6bLuxd8sg%2BW%2BDruGHeMYebjb58OstpiyFP7aZSt5Q%2BH%2BYmXzAqqLy%2BTqjFy%2Bnfz1UaeS9Y0TTrp%2By5ZZ1%2FqOsLCNBkHOwN0bCuK8vP1UJZYrQTVIyD7xdUVMCtsx2HW8y%2B6eDgtM0hvG0Di6SJJi5MkwyUgZeFJxHPeHi6PCOwTINdqTDxvz%2Bq1FTApV5yWDiSZOp%2B46U5O%2FB8eHmM2zpl1ClnIeb3xUt86GiHUQneBD8ytpYYM3sUHHFcB1BCJSpNgtyM8BUy7pSQYV3qoQnMryE0BdtJqUU7tG5ixiAYrTIAETr854Z52tod7f9HiiuwRF8W%2Fj3yl25UYfkwsLHQ6MWP7vfXE1u0Es1de3z3%2FJA%2FjmBvQDhtpEcnkwrrWS2QY6pgGG0LRLbkIHdsiaDiLrLaIMzJiHvWoD5BtdTAeYwo5yKAAiuqWDBhEnIPtOPcfkqs1dLj6b%2BFdiyBI8fthXUBaySAyE%2BO09DxstWjPc0mJ7SBPHLtfZbwJAeAC68KY9mZPNJ7hg%2Bmx07VU%2BNr4lQXmNiZEmJrcEpdfPczNuRuVQCwTVSr4h6VkacDUzwl%2FKbEafcbQ2YsUDjdGPiIPqJulCIxSK7cfE&X-Amz-Signature=58ada80c511cbd5ebabd1713debcb1f65c3d8e72c687e07de341bf8b401846ae&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4c732a17a9e23f36&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q5GVLZ2E%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T031024Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDDr2QWzpPfQKpFtpjvlB5QCptI6hqwo%2Fi0fe9NjLmB2AiA2C%2BUgjQRb8NasW9e5MTsccl2ECqcvi1bF9uFyJzMqniqIBAjD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMoxlKSYaVu3zbsu9YKtwDSHr%2F769k%2BEQhDM0WUfSeo8W2K3kX2Ozx09Qx3iQQA7ivNn4yWwZa0t%2BeLPgCp9BTkWO%2Bek3lFVhN%2F%2FIA5b8SRWfg9aR4VnpHLucPjyhz6ma8nbVPmvoIiCbsC4EaQk%2BY3BGOcv5CNH5N6O648OlgbhaMBE6lQ2LpNLZofQKMXOneqJpvI9hKU%2FcxbuEfTetL1BAV6rRYmNnsV%2F1L7%2FDULSYliAxIVlX9DUG%2B8TChUDgXjSf2zj4BzPZJqgf16VYA6bLuxd8sg%2BW%2BDruGHeMYebjb58OstpiyFP7aZSt5Q%2BH%2BYmXzAqqLy%2BTqjFy%2Bnfz1UaeS9Y0TTrp%2By5ZZ1%2FqOsLCNBkHOwN0bCuK8vP1UJZYrQTVIyD7xdUVMCtsx2HW8y%2B6eDgtM0hvG0Di6SJJi5MkwyUgZeFJxHPeHi6PCOwTINdqTDxvz%2Bq1FTApV5yWDiSZOp%2B46U5O%2FB8eHmM2zpl1ClnIeb3xUt86GiHUQneBD8ytpYYM3sUHHFcB1BCJSpNgtyM8BUy7pSQYV3qoQnMryE0BdtJqUU7tG5ixiAYrTIAETr854Z52tod7f9HiiuwRF8W%2Fj3yl25UYfkwsLHQ6MWP7vfXE1u0Es1de3z3%2FJA%2FjmBvQDhtpEcnkwrrWS2QY6pgGG0LRLbkIHdsiaDiLrLaIMzJiHvWoD5BtdTAeYwo5yKAAiuqWDBhEnIPtOPcfkqs1dLj6b%2BFdiyBI8fthXUBaySAyE%2BO09DxstWjPc0mJ7SBPHLtfZbwJAeAC68KY9mZPNJ7hg%2Bmx07VU%2BNr4lQXmNiZEmJrcEpdfPczNuRuVQCwTVSr4h6VkacDUzwl%2FKbEafcbQ2YsUDjdGPiIPqJulCIxSK7cfE&X-Amz-Signature=f2508252e59ef595c41ddee064a2d88a9aec157d38ead027e41bc8e14ab1c774&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=24b9a83c3a927b49&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q5GVLZ2E%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T031024Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDDr2QWzpPfQKpFtpjvlB5QCptI6hqwo%2Fi0fe9NjLmB2AiA2C%2BUgjQRb8NasW9e5MTsccl2ECqcvi1bF9uFyJzMqniqIBAjD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMoxlKSYaVu3zbsu9YKtwDSHr%2F769k%2BEQhDM0WUfSeo8W2K3kX2Ozx09Qx3iQQA7ivNn4yWwZa0t%2BeLPgCp9BTkWO%2Bek3lFVhN%2F%2FIA5b8SRWfg9aR4VnpHLucPjyhz6ma8nbVPmvoIiCbsC4EaQk%2BY3BGOcv5CNH5N6O648OlgbhaMBE6lQ2LpNLZofQKMXOneqJpvI9hKU%2FcxbuEfTetL1BAV6rRYmNnsV%2F1L7%2FDULSYliAxIVlX9DUG%2B8TChUDgXjSf2zj4BzPZJqgf16VYA6bLuxd8sg%2BW%2BDruGHeMYebjb58OstpiyFP7aZSt5Q%2BH%2BYmXzAqqLy%2BTqjFy%2Bnfz1UaeS9Y0TTrp%2By5ZZ1%2FqOsLCNBkHOwN0bCuK8vP1UJZYrQTVIyD7xdUVMCtsx2HW8y%2B6eDgtM0hvG0Di6SJJi5MkwyUgZeFJxHPeHi6PCOwTINdqTDxvz%2Bq1FTApV5yWDiSZOp%2B46U5O%2FB8eHmM2zpl1ClnIeb3xUt86GiHUQneBD8ytpYYM3sUHHFcB1BCJSpNgtyM8BUy7pSQYV3qoQnMryE0BdtJqUU7tG5ixiAYrTIAETr854Z52tod7f9HiiuwRF8W%2Fj3yl25UYfkwsLHQ6MWP7vfXE1u0Es1de3z3%2FJA%2FjmBvQDhtpEcnkwrrWS2QY6pgGG0LRLbkIHdsiaDiLrLaIMzJiHvWoD5BtdTAeYwo5yKAAiuqWDBhEnIPtOPcfkqs1dLj6b%2BFdiyBI8fthXUBaySAyE%2BO09DxstWjPc0mJ7SBPHLtfZbwJAeAC68KY9mZPNJ7hg%2Bmx07VU%2BNr4lQXmNiZEmJrcEpdfPczNuRuVQCwTVSr4h6VkacDUzwl%2FKbEafcbQ2YsUDjdGPiIPqJulCIxSK7cfE&X-Amz-Signature=0a294b9c8b5b1884541d0d3dfe7204670663b1dd72d87c48b932eacbbd9fa049&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5a70b2495afef88c&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q5GVLZ2E%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T031024Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDDr2QWzpPfQKpFtpjvlB5QCptI6hqwo%2Fi0fe9NjLmB2AiA2C%2BUgjQRb8NasW9e5MTsccl2ECqcvi1bF9uFyJzMqniqIBAjD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMoxlKSYaVu3zbsu9YKtwDSHr%2F769k%2BEQhDM0WUfSeo8W2K3kX2Ozx09Qx3iQQA7ivNn4yWwZa0t%2BeLPgCp9BTkWO%2Bek3lFVhN%2F%2FIA5b8SRWfg9aR4VnpHLucPjyhz6ma8nbVPmvoIiCbsC4EaQk%2BY3BGOcv5CNH5N6O648OlgbhaMBE6lQ2LpNLZofQKMXOneqJpvI9hKU%2FcxbuEfTetL1BAV6rRYmNnsV%2F1L7%2FDULSYliAxIVlX9DUG%2B8TChUDgXjSf2zj4BzPZJqgf16VYA6bLuxd8sg%2BW%2BDruGHeMYebjb58OstpiyFP7aZSt5Q%2BH%2BYmXzAqqLy%2BTqjFy%2Bnfz1UaeS9Y0TTrp%2By5ZZ1%2FqOsLCNBkHOwN0bCuK8vP1UJZYrQTVIyD7xdUVMCtsx2HW8y%2B6eDgtM0hvG0Di6SJJi5MkwyUgZeFJxHPeHi6PCOwTINdqTDxvz%2Bq1FTApV5yWDiSZOp%2B46U5O%2FB8eHmM2zpl1ClnIeb3xUt86GiHUQneBD8ytpYYM3sUHHFcB1BCJSpNgtyM8BUy7pSQYV3qoQnMryE0BdtJqUU7tG5ixiAYrTIAETr854Z52tod7f9HiiuwRF8W%2Fj3yl25UYfkwsLHQ6MWP7vfXE1u0Es1de3z3%2FJA%2FjmBvQDhtpEcnkwrrWS2QY6pgGG0LRLbkIHdsiaDiLrLaIMzJiHvWoD5BtdTAeYwo5yKAAiuqWDBhEnIPtOPcfkqs1dLj6b%2BFdiyBI8fthXUBaySAyE%2BO09DxstWjPc0mJ7SBPHLtfZbwJAeAC68KY9mZPNJ7hg%2Bmx07VU%2BNr4lQXmNiZEmJrcEpdfPczNuRuVQCwTVSr4h6VkacDUzwl%2FKbEafcbQ2YsUDjdGPiIPqJulCIxSK7cfE&X-Amz-Signature=37ca06e3e9378710a414da7f425520299b232b461837fae9aeae890940ce817c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=94d28d676f554db1&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q5GVLZ2E%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T031024Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDDr2QWzpPfQKpFtpjvlB5QCptI6hqwo%2Fi0fe9NjLmB2AiA2C%2BUgjQRb8NasW9e5MTsccl2ECqcvi1bF9uFyJzMqniqIBAjD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMoxlKSYaVu3zbsu9YKtwDSHr%2F769k%2BEQhDM0WUfSeo8W2K3kX2Ozx09Qx3iQQA7ivNn4yWwZa0t%2BeLPgCp9BTkWO%2Bek3lFVhN%2F%2FIA5b8SRWfg9aR4VnpHLucPjyhz6ma8nbVPmvoIiCbsC4EaQk%2BY3BGOcv5CNH5N6O648OlgbhaMBE6lQ2LpNLZofQKMXOneqJpvI9hKU%2FcxbuEfTetL1BAV6rRYmNnsV%2F1L7%2FDULSYliAxIVlX9DUG%2B8TChUDgXjSf2zj4BzPZJqgf16VYA6bLuxd8sg%2BW%2BDruGHeMYebjb58OstpiyFP7aZSt5Q%2BH%2BYmXzAqqLy%2BTqjFy%2Bnfz1UaeS9Y0TTrp%2By5ZZ1%2FqOsLCNBkHOwN0bCuK8vP1UJZYrQTVIyD7xdUVMCtsx2HW8y%2B6eDgtM0hvG0Di6SJJi5MkwyUgZeFJxHPeHi6PCOwTINdqTDxvz%2Bq1FTApV5yWDiSZOp%2B46U5O%2FB8eHmM2zpl1ClnIeb3xUt86GiHUQneBD8ytpYYM3sUHHFcB1BCJSpNgtyM8BUy7pSQYV3qoQnMryE0BdtJqUU7tG5ixiAYrTIAETr854Z52tod7f9HiiuwRF8W%2Fj3yl25UYfkwsLHQ6MWP7vfXE1u0Es1de3z3%2FJA%2FjmBvQDhtpEcnkwrrWS2QY6pgGG0LRLbkIHdsiaDiLrLaIMzJiHvWoD5BtdTAeYwo5yKAAiuqWDBhEnIPtOPcfkqs1dLj6b%2BFdiyBI8fthXUBaySAyE%2BO09DxstWjPc0mJ7SBPHLtfZbwJAeAC68KY9mZPNJ7hg%2Bmx07VU%2BNr4lQXmNiZEmJrcEpdfPczNuRuVQCwTVSr4h6VkacDUzwl%2FKbEafcbQ2YsUDjdGPiIPqJulCIxSK7cfE&X-Amz-Signature=d28a17a8fae3a07f2ffebeea7e40179c16881c508ed06d5148914a6ba3ac54f4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ac6433353b8b00de&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q5GVLZ2E%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T031024Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDDr2QWzpPfQKpFtpjvlB5QCptI6hqwo%2Fi0fe9NjLmB2AiA2C%2BUgjQRb8NasW9e5MTsccl2ECqcvi1bF9uFyJzMqniqIBAjD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMoxlKSYaVu3zbsu9YKtwDSHr%2F769k%2BEQhDM0WUfSeo8W2K3kX2Ozx09Qx3iQQA7ivNn4yWwZa0t%2BeLPgCp9BTkWO%2Bek3lFVhN%2F%2FIA5b8SRWfg9aR4VnpHLucPjyhz6ma8nbVPmvoIiCbsC4EaQk%2BY3BGOcv5CNH5N6O648OlgbhaMBE6lQ2LpNLZofQKMXOneqJpvI9hKU%2FcxbuEfTetL1BAV6rRYmNnsV%2F1L7%2FDULSYliAxIVlX9DUG%2B8TChUDgXjSf2zj4BzPZJqgf16VYA6bLuxd8sg%2BW%2BDruGHeMYebjb58OstpiyFP7aZSt5Q%2BH%2BYmXzAqqLy%2BTqjFy%2Bnfz1UaeS9Y0TTrp%2By5ZZ1%2FqOsLCNBkHOwN0bCuK8vP1UJZYrQTVIyD7xdUVMCtsx2HW8y%2B6eDgtM0hvG0Di6SJJi5MkwyUgZeFJxHPeHi6PCOwTINdqTDxvz%2Bq1FTApV5yWDiSZOp%2B46U5O%2FB8eHmM2zpl1ClnIeb3xUt86GiHUQneBD8ytpYYM3sUHHFcB1BCJSpNgtyM8BUy7pSQYV3qoQnMryE0BdtJqUU7tG5ixiAYrTIAETr854Z52tod7f9HiiuwRF8W%2Fj3yl25UYfkwsLHQ6MWP7vfXE1u0Es1de3z3%2FJA%2FjmBvQDhtpEcnkwrrWS2QY6pgGG0LRLbkIHdsiaDiLrLaIMzJiHvWoD5BtdTAeYwo5yKAAiuqWDBhEnIPtOPcfkqs1dLj6b%2BFdiyBI8fthXUBaySAyE%2BO09DxstWjPc0mJ7SBPHLtfZbwJAeAC68KY9mZPNJ7hg%2Bmx07VU%2BNr4lQXmNiZEmJrcEpdfPczNuRuVQCwTVSr4h6VkacDUzwl%2FKbEafcbQ2YsUDjdGPiIPqJulCIxSK7cfE&X-Amz-Signature=48eb457d18eb2a7c6565f200fb1fa42fd57b4d526fdf8630b0ad947b5513f942&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=630445d2c2f5f96a&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q5GVLZ2E%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T031024Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDDr2QWzpPfQKpFtpjvlB5QCptI6hqwo%2Fi0fe9NjLmB2AiA2C%2BUgjQRb8NasW9e5MTsccl2ECqcvi1bF9uFyJzMqniqIBAjD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMoxlKSYaVu3zbsu9YKtwDSHr%2F769k%2BEQhDM0WUfSeo8W2K3kX2Ozx09Qx3iQQA7ivNn4yWwZa0t%2BeLPgCp9BTkWO%2Bek3lFVhN%2F%2FIA5b8SRWfg9aR4VnpHLucPjyhz6ma8nbVPmvoIiCbsC4EaQk%2BY3BGOcv5CNH5N6O648OlgbhaMBE6lQ2LpNLZofQKMXOneqJpvI9hKU%2FcxbuEfTetL1BAV6rRYmNnsV%2F1L7%2FDULSYliAxIVlX9DUG%2B8TChUDgXjSf2zj4BzPZJqgf16VYA6bLuxd8sg%2BW%2BDruGHeMYebjb58OstpiyFP7aZSt5Q%2BH%2BYmXzAqqLy%2BTqjFy%2Bnfz1UaeS9Y0TTrp%2By5ZZ1%2FqOsLCNBkHOwN0bCuK8vP1UJZYrQTVIyD7xdUVMCtsx2HW8y%2B6eDgtM0hvG0Di6SJJi5MkwyUgZeFJxHPeHi6PCOwTINdqTDxvz%2Bq1FTApV5yWDiSZOp%2B46U5O%2FB8eHmM2zpl1ClnIeb3xUt86GiHUQneBD8ytpYYM3sUHHFcB1BCJSpNgtyM8BUy7pSQYV3qoQnMryE0BdtJqUU7tG5ixiAYrTIAETr854Z52tod7f9HiiuwRF8W%2Fj3yl25UYfkwsLHQ6MWP7vfXE1u0Es1de3z3%2FJA%2FjmBvQDhtpEcnkwrrWS2QY6pgGG0LRLbkIHdsiaDiLrLaIMzJiHvWoD5BtdTAeYwo5yKAAiuqWDBhEnIPtOPcfkqs1dLj6b%2BFdiyBI8fthXUBaySAyE%2BO09DxstWjPc0mJ7SBPHLtfZbwJAeAC68KY9mZPNJ7hg%2Bmx07VU%2BNr4lQXmNiZEmJrcEpdfPczNuRuVQCwTVSr4h6VkacDUzwl%2FKbEafcbQ2YsUDjdGPiIPqJulCIxSK7cfE&X-Amz-Signature=2dfa758a8fa8447cf6065c5d6886353246b55f0b6630443b92ed60a91a7fbb5a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fad5ebdf3a305395&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Q5GVLZ2E%2F20261218%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261218T031024Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEPv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIDDr2QWzpPfQKpFtpjvlB5QCptI6hqwo%2Fi0fe9NjLmB2AiA2C%2BUgjQRb8NasW9e5MTsccl2ECqcvi1bF9uFyJzMqniqIBAjD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMoxlKSYaVu3zbsu9YKtwDSHr%2F769k%2BEQhDM0WUfSeo8W2K3kX2Ozx09Qx3iQQA7ivNn4yWwZa0t%2BeLPgCp9BTkWO%2Bek3lFVhN%2F%2FIA5b8SRWfg9aR4VnpHLucPjyhz6ma8nbVPmvoIiCbsC4EaQk%2BY3BGOcv5CNH5N6O648OlgbhaMBE6lQ2LpNLZofQKMXOneqJpvI9hKU%2FcxbuEfTetL1BAV6rRYmNnsV%2F1L7%2FDULSYliAxIVlX9DUG%2B8TChUDgXjSf2zj4BzPZJqgf16VYA6bLuxd8sg%2BW%2BDruGHeMYebjb58OstpiyFP7aZSt5Q%2BH%2BYmXzAqqLy%2BTqjFy%2Bnfz1UaeS9Y0TTrp%2By5ZZ1%2FqOsLCNBkHOwN0bCuK8vP1UJZYrQTVIyD7xdUVMCtsx2HW8y%2B6eDgtM0hvG0Di6SJJi5MkwyUgZeFJxHPeHi6PCOwTINdqTDxvz%2Bq1FTApV5yWDiSZOp%2B46U5O%2FB8eHmM2zpl1ClnIeb3xUt86GiHUQneBD8ytpYYM3sUHHFcB1BCJSpNgtyM8BUy7pSQYV3qoQnMryE0BdtJqUU7tG5ixiAYrTIAETr854Z52tod7f9HiiuwRF8W%2Fj3yl25UYfkwsLHQ6MWP7vfXE1u0Es1de3z3%2FJA%2FjmBvQDhtpEcnkwrrWS2QY6pgGG0LRLbkIHdsiaDiLrLaIMzJiHvWoD5BtdTAeYwo5yKAAiuqWDBhEnIPtOPcfkqs1dLj6b%2BFdiyBI8fthXUBaySAyE%2BO09DxstWjPc0mJ7SBPHLtfZbwJAeAC68KY9mZPNJ7hg%2Bmx07VU%2BNr4lQXmNiZEmJrcEpdfPczNuRuVQCwTVSr4h6VkacDUzwl%2FKbEafcbQ2YsUDjdGPiIPqJulCIxSK7cfE&X-Amz-Signature=fef0ff169ab1ca13622af869de48e3358814a1a755762360e514a86c7d88feaf&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=207b75131904f3a0&x-notion-source=api)
