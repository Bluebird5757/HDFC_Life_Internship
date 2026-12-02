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
fetched_at: '2026-12-02T19:07:54.108Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VR7BBZXW%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T190747Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD82zlzl%2BjmgIZIMqswicGZoic8NvLLG3Ob42LEEIrSBgIhAMOHoOZCQf82QGkz55GiRDVtnDTIC6L2sp%2BMPQxjpqjJKv8DCFMQABoMNjM3NDIzMTgzODA1IgwpUp36J7diyC7U6AAq3ANDOVRVfd%2F9LWpSXToE5e8tY%2FjZpzgdOGiejcARdDFM%2BU9TWpGTauuSFHsgrCzICTsDh%2BabJnX6MTSIFF5Zr0cYU6bGAuuxiOst1j%2B%2F%2FndqbUE95Hn7Fr3%2FqJIfIH%2BxxX0Va8OezBXTrPzhrIHJ3cgANJBw9xWrmj9DaN62bW20uuQFr5T3vffMFVpz1d14XwBXZ6wA6%2BszN48b2gWmNCILivrrN%2F68uv2BcRb6YdC2mZcw520DvfqOMag47ggx4N25z5m0fK1l2AZzbA6eSVufLZMp7ovuxyI2bMT73j81PeORjWp0nqFNifO9qkDtjhR6%2FITyk5918QNxWOOzcNtO%2BHk454kLhs1HfL4e%2Btys%2FA6wa617WYrha%2FHWbNb7l6HTLFlgBdx5lTPXdkIeJzgIPnKtTNbw06nuH2rg1VMQ3ILTAlNC6jDWXqAjKuXy8nBo2nXypxdyIf6m%2BMCPXmMW07u6AWhciMTA3TBd2CiZwfoI8VtIZQbOWsiQxGjhlCFF%2BVskkXKy9K5wbMHTYRuvKwbvTOFIp3Q3V8d3PZ9ec63c3nrWCO3vMdoxTQPIPcyhjd%2BMKIem%2FsJLVNiW05RqLyyORWq3Q%2FtxgJFG5zCNbzGzy71H%2BcWNO1R6czDvz8HYBjqkAW2LUXsvlvPcjFGE6y7NgV05dlS2Bjbt4b3j%2BH9AKN90thXMEQTVaZe7UmQN%2Fm7kYu0yOB%2B5R7PJtGFAwE8DQ6LkJY05cMhLFlZE7tuQcl%2BuoWvkqviKAVcAtEGRquNk7H9J85YRW8p5SVrNVU4ro4BjH1xXXX2cWJU7PSacQD57w1nMKTsySHLeV4E5uXCe90eC9G7kJH0JTZ1khrH6XCVbg%2Brc&X-Amz-Signature=b20611e548ff2b50e596d298e21f7a7c424c51c7529fecd6d4cfd35b30862ebd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VR7BBZXW%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T190747Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD82zlzl%2BjmgIZIMqswicGZoic8NvLLG3Ob42LEEIrSBgIhAMOHoOZCQf82QGkz55GiRDVtnDTIC6L2sp%2BMPQxjpqjJKv8DCFMQABoMNjM3NDIzMTgzODA1IgwpUp36J7diyC7U6AAq3ANDOVRVfd%2F9LWpSXToE5e8tY%2FjZpzgdOGiejcARdDFM%2BU9TWpGTauuSFHsgrCzICTsDh%2BabJnX6MTSIFF5Zr0cYU6bGAuuxiOst1j%2B%2F%2FndqbUE95Hn7Fr3%2FqJIfIH%2BxxX0Va8OezBXTrPzhrIHJ3cgANJBw9xWrmj9DaN62bW20uuQFr5T3vffMFVpz1d14XwBXZ6wA6%2BszN48b2gWmNCILivrrN%2F68uv2BcRb6YdC2mZcw520DvfqOMag47ggx4N25z5m0fK1l2AZzbA6eSVufLZMp7ovuxyI2bMT73j81PeORjWp0nqFNifO9qkDtjhR6%2FITyk5918QNxWOOzcNtO%2BHk454kLhs1HfL4e%2Btys%2FA6wa617WYrha%2FHWbNb7l6HTLFlgBdx5lTPXdkIeJzgIPnKtTNbw06nuH2rg1VMQ3ILTAlNC6jDWXqAjKuXy8nBo2nXypxdyIf6m%2BMCPXmMW07u6AWhciMTA3TBd2CiZwfoI8VtIZQbOWsiQxGjhlCFF%2BVskkXKy9K5wbMHTYRuvKwbvTOFIp3Q3V8d3PZ9ec63c3nrWCO3vMdoxTQPIPcyhjd%2BMKIem%2FsJLVNiW05RqLyyORWq3Q%2FtxgJFG5zCNbzGzy71H%2BcWNO1R6czDvz8HYBjqkAW2LUXsvlvPcjFGE6y7NgV05dlS2Bjbt4b3j%2BH9AKN90thXMEQTVaZe7UmQN%2Fm7kYu0yOB%2B5R7PJtGFAwE8DQ6LkJY05cMhLFlZE7tuQcl%2BuoWvkqviKAVcAtEGRquNk7H9J85YRW8p5SVrNVU4ro4BjH1xXXX2cWJU7PSacQD57w1nMKTsySHLeV4E5uXCe90eC9G7kJH0JTZ1khrH6XCVbg%2Brc&X-Amz-Signature=27e8efbadf7083d1281b64770a46732c5aa97075489d0794a5a0bfdf07348f43&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VR7BBZXW%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T190747Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD82zlzl%2BjmgIZIMqswicGZoic8NvLLG3Ob42LEEIrSBgIhAMOHoOZCQf82QGkz55GiRDVtnDTIC6L2sp%2BMPQxjpqjJKv8DCFMQABoMNjM3NDIzMTgzODA1IgwpUp36J7diyC7U6AAq3ANDOVRVfd%2F9LWpSXToE5e8tY%2FjZpzgdOGiejcARdDFM%2BU9TWpGTauuSFHsgrCzICTsDh%2BabJnX6MTSIFF5Zr0cYU6bGAuuxiOst1j%2B%2F%2FndqbUE95Hn7Fr3%2FqJIfIH%2BxxX0Va8OezBXTrPzhrIHJ3cgANJBw9xWrmj9DaN62bW20uuQFr5T3vffMFVpz1d14XwBXZ6wA6%2BszN48b2gWmNCILivrrN%2F68uv2BcRb6YdC2mZcw520DvfqOMag47ggx4N25z5m0fK1l2AZzbA6eSVufLZMp7ovuxyI2bMT73j81PeORjWp0nqFNifO9qkDtjhR6%2FITyk5918QNxWOOzcNtO%2BHk454kLhs1HfL4e%2Btys%2FA6wa617WYrha%2FHWbNb7l6HTLFlgBdx5lTPXdkIeJzgIPnKtTNbw06nuH2rg1VMQ3ILTAlNC6jDWXqAjKuXy8nBo2nXypxdyIf6m%2BMCPXmMW07u6AWhciMTA3TBd2CiZwfoI8VtIZQbOWsiQxGjhlCFF%2BVskkXKy9K5wbMHTYRuvKwbvTOFIp3Q3V8d3PZ9ec63c3nrWCO3vMdoxTQPIPcyhjd%2BMKIem%2FsJLVNiW05RqLyyORWq3Q%2FtxgJFG5zCNbzGzy71H%2BcWNO1R6czDvz8HYBjqkAW2LUXsvlvPcjFGE6y7NgV05dlS2Bjbt4b3j%2BH9AKN90thXMEQTVaZe7UmQN%2Fm7kYu0yOB%2B5R7PJtGFAwE8DQ6LkJY05cMhLFlZE7tuQcl%2BuoWvkqviKAVcAtEGRquNk7H9J85YRW8p5SVrNVU4ro4BjH1xXXX2cWJU7PSacQD57w1nMKTsySHLeV4E5uXCe90eC9G7kJH0JTZ1khrH6XCVbg%2Brc&X-Amz-Signature=e7bbd4646dd231b4ed242bd8e313ff215d6da6cb68dbfb8867c6b278f6e5b112&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VR7BBZXW%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T190747Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD82zlzl%2BjmgIZIMqswicGZoic8NvLLG3Ob42LEEIrSBgIhAMOHoOZCQf82QGkz55GiRDVtnDTIC6L2sp%2BMPQxjpqjJKv8DCFMQABoMNjM3NDIzMTgzODA1IgwpUp36J7diyC7U6AAq3ANDOVRVfd%2F9LWpSXToE5e8tY%2FjZpzgdOGiejcARdDFM%2BU9TWpGTauuSFHsgrCzICTsDh%2BabJnX6MTSIFF5Zr0cYU6bGAuuxiOst1j%2B%2F%2FndqbUE95Hn7Fr3%2FqJIfIH%2BxxX0Va8OezBXTrPzhrIHJ3cgANJBw9xWrmj9DaN62bW20uuQFr5T3vffMFVpz1d14XwBXZ6wA6%2BszN48b2gWmNCILivrrN%2F68uv2BcRb6YdC2mZcw520DvfqOMag47ggx4N25z5m0fK1l2AZzbA6eSVufLZMp7ovuxyI2bMT73j81PeORjWp0nqFNifO9qkDtjhR6%2FITyk5918QNxWOOzcNtO%2BHk454kLhs1HfL4e%2Btys%2FA6wa617WYrha%2FHWbNb7l6HTLFlgBdx5lTPXdkIeJzgIPnKtTNbw06nuH2rg1VMQ3ILTAlNC6jDWXqAjKuXy8nBo2nXypxdyIf6m%2BMCPXmMW07u6AWhciMTA3TBd2CiZwfoI8VtIZQbOWsiQxGjhlCFF%2BVskkXKy9K5wbMHTYRuvKwbvTOFIp3Q3V8d3PZ9ec63c3nrWCO3vMdoxTQPIPcyhjd%2BMKIem%2FsJLVNiW05RqLyyORWq3Q%2FtxgJFG5zCNbzGzy71H%2BcWNO1R6czDvz8HYBjqkAW2LUXsvlvPcjFGE6y7NgV05dlS2Bjbt4b3j%2BH9AKN90thXMEQTVaZe7UmQN%2Fm7kYu0yOB%2B5R7PJtGFAwE8DQ6LkJY05cMhLFlZE7tuQcl%2BuoWvkqviKAVcAtEGRquNk7H9J85YRW8p5SVrNVU4ro4BjH1xXXX2cWJU7PSacQD57w1nMKTsySHLeV4E5uXCe90eC9G7kJH0JTZ1khrH6XCVbg%2Brc&X-Amz-Signature=770033cc80116751436c213b19efa4a8e1e977dc4312be5d85e1beedd22e5504&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VR7BBZXW%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T190747Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD82zlzl%2BjmgIZIMqswicGZoic8NvLLG3Ob42LEEIrSBgIhAMOHoOZCQf82QGkz55GiRDVtnDTIC6L2sp%2BMPQxjpqjJKv8DCFMQABoMNjM3NDIzMTgzODA1IgwpUp36J7diyC7U6AAq3ANDOVRVfd%2F9LWpSXToE5e8tY%2FjZpzgdOGiejcARdDFM%2BU9TWpGTauuSFHsgrCzICTsDh%2BabJnX6MTSIFF5Zr0cYU6bGAuuxiOst1j%2B%2F%2FndqbUE95Hn7Fr3%2FqJIfIH%2BxxX0Va8OezBXTrPzhrIHJ3cgANJBw9xWrmj9DaN62bW20uuQFr5T3vffMFVpz1d14XwBXZ6wA6%2BszN48b2gWmNCILivrrN%2F68uv2BcRb6YdC2mZcw520DvfqOMag47ggx4N25z5m0fK1l2AZzbA6eSVufLZMp7ovuxyI2bMT73j81PeORjWp0nqFNifO9qkDtjhR6%2FITyk5918QNxWOOzcNtO%2BHk454kLhs1HfL4e%2Btys%2FA6wa617WYrha%2FHWbNb7l6HTLFlgBdx5lTPXdkIeJzgIPnKtTNbw06nuH2rg1VMQ3ILTAlNC6jDWXqAjKuXy8nBo2nXypxdyIf6m%2BMCPXmMW07u6AWhciMTA3TBd2CiZwfoI8VtIZQbOWsiQxGjhlCFF%2BVskkXKy9K5wbMHTYRuvKwbvTOFIp3Q3V8d3PZ9ec63c3nrWCO3vMdoxTQPIPcyhjd%2BMKIem%2FsJLVNiW05RqLyyORWq3Q%2FtxgJFG5zCNbzGzy71H%2BcWNO1R6czDvz8HYBjqkAW2LUXsvlvPcjFGE6y7NgV05dlS2Bjbt4b3j%2BH9AKN90thXMEQTVaZe7UmQN%2Fm7kYu0yOB%2B5R7PJtGFAwE8DQ6LkJY05cMhLFlZE7tuQcl%2BuoWvkqviKAVcAtEGRquNk7H9J85YRW8p5SVrNVU4ro4BjH1xXXX2cWJU7PSacQD57w1nMKTsySHLeV4E5uXCe90eC9G7kJH0JTZ1khrH6XCVbg%2Brc&X-Amz-Signature=8d7dbf677af65c33b1899837b53a4aa48eebe31772e42c500f44fa1ee8468013&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VR7BBZXW%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T190747Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD82zlzl%2BjmgIZIMqswicGZoic8NvLLG3Ob42LEEIrSBgIhAMOHoOZCQf82QGkz55GiRDVtnDTIC6L2sp%2BMPQxjpqjJKv8DCFMQABoMNjM3NDIzMTgzODA1IgwpUp36J7diyC7U6AAq3ANDOVRVfd%2F9LWpSXToE5e8tY%2FjZpzgdOGiejcARdDFM%2BU9TWpGTauuSFHsgrCzICTsDh%2BabJnX6MTSIFF5Zr0cYU6bGAuuxiOst1j%2B%2F%2FndqbUE95Hn7Fr3%2FqJIfIH%2BxxX0Va8OezBXTrPzhrIHJ3cgANJBw9xWrmj9DaN62bW20uuQFr5T3vffMFVpz1d14XwBXZ6wA6%2BszN48b2gWmNCILivrrN%2F68uv2BcRb6YdC2mZcw520DvfqOMag47ggx4N25z5m0fK1l2AZzbA6eSVufLZMp7ovuxyI2bMT73j81PeORjWp0nqFNifO9qkDtjhR6%2FITyk5918QNxWOOzcNtO%2BHk454kLhs1HfL4e%2Btys%2FA6wa617WYrha%2FHWbNb7l6HTLFlgBdx5lTPXdkIeJzgIPnKtTNbw06nuH2rg1VMQ3ILTAlNC6jDWXqAjKuXy8nBo2nXypxdyIf6m%2BMCPXmMW07u6AWhciMTA3TBd2CiZwfoI8VtIZQbOWsiQxGjhlCFF%2BVskkXKy9K5wbMHTYRuvKwbvTOFIp3Q3V8d3PZ9ec63c3nrWCO3vMdoxTQPIPcyhjd%2BMKIem%2FsJLVNiW05RqLyyORWq3Q%2FtxgJFG5zCNbzGzy71H%2BcWNO1R6czDvz8HYBjqkAW2LUXsvlvPcjFGE6y7NgV05dlS2Bjbt4b3j%2BH9AKN90thXMEQTVaZe7UmQN%2Fm7kYu0yOB%2B5R7PJtGFAwE8DQ6LkJY05cMhLFlZE7tuQcl%2BuoWvkqviKAVcAtEGRquNk7H9J85YRW8p5SVrNVU4ro4BjH1xXXX2cWJU7PSacQD57w1nMKTsySHLeV4E5uXCe90eC9G7kJH0JTZ1khrH6XCVbg%2Brc&X-Amz-Signature=c2ca1a85a033fac916fd074d8fee953c9e05716ff580d7b039d6e37cffcfd8ff&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VR7BBZXW%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T190747Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD82zlzl%2BjmgIZIMqswicGZoic8NvLLG3Ob42LEEIrSBgIhAMOHoOZCQf82QGkz55GiRDVtnDTIC6L2sp%2BMPQxjpqjJKv8DCFMQABoMNjM3NDIzMTgzODA1IgwpUp36J7diyC7U6AAq3ANDOVRVfd%2F9LWpSXToE5e8tY%2FjZpzgdOGiejcARdDFM%2BU9TWpGTauuSFHsgrCzICTsDh%2BabJnX6MTSIFF5Zr0cYU6bGAuuxiOst1j%2B%2F%2FndqbUE95Hn7Fr3%2FqJIfIH%2BxxX0Va8OezBXTrPzhrIHJ3cgANJBw9xWrmj9DaN62bW20uuQFr5T3vffMFVpz1d14XwBXZ6wA6%2BszN48b2gWmNCILivrrN%2F68uv2BcRb6YdC2mZcw520DvfqOMag47ggx4N25z5m0fK1l2AZzbA6eSVufLZMp7ovuxyI2bMT73j81PeORjWp0nqFNifO9qkDtjhR6%2FITyk5918QNxWOOzcNtO%2BHk454kLhs1HfL4e%2Btys%2FA6wa617WYrha%2FHWbNb7l6HTLFlgBdx5lTPXdkIeJzgIPnKtTNbw06nuH2rg1VMQ3ILTAlNC6jDWXqAjKuXy8nBo2nXypxdyIf6m%2BMCPXmMW07u6AWhciMTA3TBd2CiZwfoI8VtIZQbOWsiQxGjhlCFF%2BVskkXKy9K5wbMHTYRuvKwbvTOFIp3Q3V8d3PZ9ec63c3nrWCO3vMdoxTQPIPcyhjd%2BMKIem%2FsJLVNiW05RqLyyORWq3Q%2FtxgJFG5zCNbzGzy71H%2BcWNO1R6czDvz8HYBjqkAW2LUXsvlvPcjFGE6y7NgV05dlS2Bjbt4b3j%2BH9AKN90thXMEQTVaZe7UmQN%2Fm7kYu0yOB%2B5R7PJtGFAwE8DQ6LkJY05cMhLFlZE7tuQcl%2BuoWvkqviKAVcAtEGRquNk7H9J85YRW8p5SVrNVU4ro4BjH1xXXX2cWJU7PSacQD57w1nMKTsySHLeV4E5uXCe90eC9G7kJH0JTZ1khrH6XCVbg%2Brc&X-Amz-Signature=e925bd2264fc43ec97ee5f1a22bd8d022868a115ef9d99b211cb599586f464c2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VR7BBZXW%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T190747Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD82zlzl%2BjmgIZIMqswicGZoic8NvLLG3Ob42LEEIrSBgIhAMOHoOZCQf82QGkz55GiRDVtnDTIC6L2sp%2BMPQxjpqjJKv8DCFMQABoMNjM3NDIzMTgzODA1IgwpUp36J7diyC7U6AAq3ANDOVRVfd%2F9LWpSXToE5e8tY%2FjZpzgdOGiejcARdDFM%2BU9TWpGTauuSFHsgrCzICTsDh%2BabJnX6MTSIFF5Zr0cYU6bGAuuxiOst1j%2B%2F%2FndqbUE95Hn7Fr3%2FqJIfIH%2BxxX0Va8OezBXTrPzhrIHJ3cgANJBw9xWrmj9DaN62bW20uuQFr5T3vffMFVpz1d14XwBXZ6wA6%2BszN48b2gWmNCILivrrN%2F68uv2BcRb6YdC2mZcw520DvfqOMag47ggx4N25z5m0fK1l2AZzbA6eSVufLZMp7ovuxyI2bMT73j81PeORjWp0nqFNifO9qkDtjhR6%2FITyk5918QNxWOOzcNtO%2BHk454kLhs1HfL4e%2Btys%2FA6wa617WYrha%2FHWbNb7l6HTLFlgBdx5lTPXdkIeJzgIPnKtTNbw06nuH2rg1VMQ3ILTAlNC6jDWXqAjKuXy8nBo2nXypxdyIf6m%2BMCPXmMW07u6AWhciMTA3TBd2CiZwfoI8VtIZQbOWsiQxGjhlCFF%2BVskkXKy9K5wbMHTYRuvKwbvTOFIp3Q3V8d3PZ9ec63c3nrWCO3vMdoxTQPIPcyhjd%2BMKIem%2FsJLVNiW05RqLyyORWq3Q%2FtxgJFG5zCNbzGzy71H%2BcWNO1R6czDvz8HYBjqkAW2LUXsvlvPcjFGE6y7NgV05dlS2Bjbt4b3j%2BH9AKN90thXMEQTVaZe7UmQN%2Fm7kYu0yOB%2B5R7PJtGFAwE8DQ6LkJY05cMhLFlZE7tuQcl%2BuoWvkqviKAVcAtEGRquNk7H9J85YRW8p5SVrNVU4ro4BjH1xXXX2cWJU7PSacQD57w1nMKTsySHLeV4E5uXCe90eC9G7kJH0JTZ1khrH6XCVbg%2Brc&X-Amz-Signature=911fcefa0d948d996905260c1ba0af45737d121c22bf0bc8a0c0aec14b475ffa&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VR7BBZXW%2F20261202%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261202T190747Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQD82zlzl%2BjmgIZIMqswicGZoic8NvLLG3Ob42LEEIrSBgIhAMOHoOZCQf82QGkz55GiRDVtnDTIC6L2sp%2BMPQxjpqjJKv8DCFMQABoMNjM3NDIzMTgzODA1IgwpUp36J7diyC7U6AAq3ANDOVRVfd%2F9LWpSXToE5e8tY%2FjZpzgdOGiejcARdDFM%2BU9TWpGTauuSFHsgrCzICTsDh%2BabJnX6MTSIFF5Zr0cYU6bGAuuxiOst1j%2B%2F%2FndqbUE95Hn7Fr3%2FqJIfIH%2BxxX0Va8OezBXTrPzhrIHJ3cgANJBw9xWrmj9DaN62bW20uuQFr5T3vffMFVpz1d14XwBXZ6wA6%2BszN48b2gWmNCILivrrN%2F68uv2BcRb6YdC2mZcw520DvfqOMag47ggx4N25z5m0fK1l2AZzbA6eSVufLZMp7ovuxyI2bMT73j81PeORjWp0nqFNifO9qkDtjhR6%2FITyk5918QNxWOOzcNtO%2BHk454kLhs1HfL4e%2Btys%2FA6wa617WYrha%2FHWbNb7l6HTLFlgBdx5lTPXdkIeJzgIPnKtTNbw06nuH2rg1VMQ3ILTAlNC6jDWXqAjKuXy8nBo2nXypxdyIf6m%2BMCPXmMW07u6AWhciMTA3TBd2CiZwfoI8VtIZQbOWsiQxGjhlCFF%2BVskkXKy9K5wbMHTYRuvKwbvTOFIp3Q3V8d3PZ9ec63c3nrWCO3vMdoxTQPIPcyhjd%2BMKIem%2FsJLVNiW05RqLyyORWq3Q%2FtxgJFG5zCNbzGzy71H%2BcWNO1R6czDvz8HYBjqkAW2LUXsvlvPcjFGE6y7NgV05dlS2Bjbt4b3j%2BH9AKN90thXMEQTVaZe7UmQN%2Fm7kYu0yOB%2B5R7PJtGFAwE8DQ6LkJY05cMhLFlZE7tuQcl%2BuoWvkqviKAVcAtEGRquNk7H9J85YRW8p5SVrNVU4ro4BjH1xXXX2cWJU7PSacQD57w1nMKTsySHLeV4E5uXCe90eC9G7kJH0JTZ1khrH6XCVbg%2Brc&X-Amz-Signature=0b3c1cb00b57c8cc21f86624f739b4af714391d2f720eaaac2adb7720a62f7f6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
