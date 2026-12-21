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
fetched_at: '2026-12-21T03:05:10.794Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667WADF625%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T030505Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEEaCXVzLXdlc3QtMiJGMEQCHyuZu1CZbXGeruzo5Oyp9Mf3NeT3FKPnX7FoFiI45nsCIQDRZnmk3QB2VdAMN%2BO8J928UzIPoG8v1wJGbgQdl9YPfCqOBAgJEAAaDDYzNzQyMzE4MzgwNSIM40hWJzxOhRX4TBgvKusD19mPDEqW%2BPGjzA1CtJTbZ5iPKymeICaoMSrBbZAw8iuD5SE0lVJ%2BKMEKEW8sBzN0QhM7XdmfXXwljoCtuf3vm7CYxz5dgqPKM4Ggz4Q06UbbgB73zKQz4Ac%2B0tC7LNB7kqj%2FEL6oun3Pw8RZ4htWWVxkc8NE%2F%2FwU7cba%2BwPNzbJg%2FYgQ9bpgNEYQuRIBlsX%2FlmGmeElDS5zv%2FJ1t16U4C1yTUTyNxM4gHIBUUiAap62lxHDjB4uIb7d%2BVboSmyvt50S7nOxdRYOlUNXAUyRlVFc1qHcjzK0THc0rfTzxhMaocQMvVDZir2lGK1ztJ%2FscIIGOesqZjzN2W4ctM5Z%2BCrQoJ70%2FZA%2BHbVhnqGmBgX73vYQbx9FabhYH%2FsMFAn%2FiYYyNXB5T0BTscR5iDBf65LQTZ0X4NYIpznGGPTt8HxXeLKVzLXvKOcNOlCnbmfq2fdy4WtMwJ2rqavemJeIi64FPv0qbgp4IATpO2J215sujEQxl1UtXXuTVTzuLrROB%2B2ymy42RbdkYq6VY%2BheOpTEpJbmAWwDNqc0ujNBCm97UDUR84ffojCjwxCRAzN%2Bjyh%2Fk8C1TgUWFMJua5ooFRXZFYtpIN%2BoVYfk55cVLVFArb2ilPDnyVdB8Nf9H9gkUap4IiW7io3YGBJgwreah2QY6lwFtDqr5WTBHpQp9nJKCfOdVC%2BtkLiMLQlEClGFVj6nsMDwuyD8wFMl7cp9RuI0dWsdVWrGgXSa%2BNmtUbfh9EjFMb6drGxh0%2FlIz8WbuHAf3CyXcj1aA51ItSsf8UyXIwSizDTocSQnrORs6Uxe1niaaLbhk9FL9jj8f%2BaFuPX0qRQop1dsug7oKOO73XUCGJtrrC27j317o&X-Amz-Signature=5ac66af952e154fbe3ce2b4bb748ed3696a3bb9865bbbb838697f36dc91b5f02&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=eca393fcd3cb860f&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667WADF625%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T030505Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEEaCXVzLXdlc3QtMiJGMEQCHyuZu1CZbXGeruzo5Oyp9Mf3NeT3FKPnX7FoFiI45nsCIQDRZnmk3QB2VdAMN%2BO8J928UzIPoG8v1wJGbgQdl9YPfCqOBAgJEAAaDDYzNzQyMzE4MzgwNSIM40hWJzxOhRX4TBgvKusD19mPDEqW%2BPGjzA1CtJTbZ5iPKymeICaoMSrBbZAw8iuD5SE0lVJ%2BKMEKEW8sBzN0QhM7XdmfXXwljoCtuf3vm7CYxz5dgqPKM4Ggz4Q06UbbgB73zKQz4Ac%2B0tC7LNB7kqj%2FEL6oun3Pw8RZ4htWWVxkc8NE%2F%2FwU7cba%2BwPNzbJg%2FYgQ9bpgNEYQuRIBlsX%2FlmGmeElDS5zv%2FJ1t16U4C1yTUTyNxM4gHIBUUiAap62lxHDjB4uIb7d%2BVboSmyvt50S7nOxdRYOlUNXAUyRlVFc1qHcjzK0THc0rfTzxhMaocQMvVDZir2lGK1ztJ%2FscIIGOesqZjzN2W4ctM5Z%2BCrQoJ70%2FZA%2BHbVhnqGmBgX73vYQbx9FabhYH%2FsMFAn%2FiYYyNXB5T0BTscR5iDBf65LQTZ0X4NYIpznGGPTt8HxXeLKVzLXvKOcNOlCnbmfq2fdy4WtMwJ2rqavemJeIi64FPv0qbgp4IATpO2J215sujEQxl1UtXXuTVTzuLrROB%2B2ymy42RbdkYq6VY%2BheOpTEpJbmAWwDNqc0ujNBCm97UDUR84ffojCjwxCRAzN%2Bjyh%2Fk8C1TgUWFMJua5ooFRXZFYtpIN%2BoVYfk55cVLVFArb2ilPDnyVdB8Nf9H9gkUap4IiW7io3YGBJgwreah2QY6lwFtDqr5WTBHpQp9nJKCfOdVC%2BtkLiMLQlEClGFVj6nsMDwuyD8wFMl7cp9RuI0dWsdVWrGgXSa%2BNmtUbfh9EjFMb6drGxh0%2FlIz8WbuHAf3CyXcj1aA51ItSsf8UyXIwSizDTocSQnrORs6Uxe1niaaLbhk9FL9jj8f%2BaFuPX0qRQop1dsug7oKOO73XUCGJtrrC27j317o&X-Amz-Signature=d192b6916caaf7d5e2f490a6a84b8887d06d87d94cde93c06f58562487cd72f5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6d282db2e86d6098&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667WADF625%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T030505Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEEaCXVzLXdlc3QtMiJGMEQCHyuZu1CZbXGeruzo5Oyp9Mf3NeT3FKPnX7FoFiI45nsCIQDRZnmk3QB2VdAMN%2BO8J928UzIPoG8v1wJGbgQdl9YPfCqOBAgJEAAaDDYzNzQyMzE4MzgwNSIM40hWJzxOhRX4TBgvKusD19mPDEqW%2BPGjzA1CtJTbZ5iPKymeICaoMSrBbZAw8iuD5SE0lVJ%2BKMEKEW8sBzN0QhM7XdmfXXwljoCtuf3vm7CYxz5dgqPKM4Ggz4Q06UbbgB73zKQz4Ac%2B0tC7LNB7kqj%2FEL6oun3Pw8RZ4htWWVxkc8NE%2F%2FwU7cba%2BwPNzbJg%2FYgQ9bpgNEYQuRIBlsX%2FlmGmeElDS5zv%2FJ1t16U4C1yTUTyNxM4gHIBUUiAap62lxHDjB4uIb7d%2BVboSmyvt50S7nOxdRYOlUNXAUyRlVFc1qHcjzK0THc0rfTzxhMaocQMvVDZir2lGK1ztJ%2FscIIGOesqZjzN2W4ctM5Z%2BCrQoJ70%2FZA%2BHbVhnqGmBgX73vYQbx9FabhYH%2FsMFAn%2FiYYyNXB5T0BTscR5iDBf65LQTZ0X4NYIpznGGPTt8HxXeLKVzLXvKOcNOlCnbmfq2fdy4WtMwJ2rqavemJeIi64FPv0qbgp4IATpO2J215sujEQxl1UtXXuTVTzuLrROB%2B2ymy42RbdkYq6VY%2BheOpTEpJbmAWwDNqc0ujNBCm97UDUR84ffojCjwxCRAzN%2Bjyh%2Fk8C1TgUWFMJua5ooFRXZFYtpIN%2BoVYfk55cVLVFArb2ilPDnyVdB8Nf9H9gkUap4IiW7io3YGBJgwreah2QY6lwFtDqr5WTBHpQp9nJKCfOdVC%2BtkLiMLQlEClGFVj6nsMDwuyD8wFMl7cp9RuI0dWsdVWrGgXSa%2BNmtUbfh9EjFMb6drGxh0%2FlIz8WbuHAf3CyXcj1aA51ItSsf8UyXIwSizDTocSQnrORs6Uxe1niaaLbhk9FL9jj8f%2BaFuPX0qRQop1dsug7oKOO73XUCGJtrrC27j317o&X-Amz-Signature=bde4c0481191a16bbb98a2bca67321b35942ed4a769c1a799afa569b59f960c3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7b38072c07aa7ddf&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667WADF625%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T030505Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEEaCXVzLXdlc3QtMiJGMEQCHyuZu1CZbXGeruzo5Oyp9Mf3NeT3FKPnX7FoFiI45nsCIQDRZnmk3QB2VdAMN%2BO8J928UzIPoG8v1wJGbgQdl9YPfCqOBAgJEAAaDDYzNzQyMzE4MzgwNSIM40hWJzxOhRX4TBgvKusD19mPDEqW%2BPGjzA1CtJTbZ5iPKymeICaoMSrBbZAw8iuD5SE0lVJ%2BKMEKEW8sBzN0QhM7XdmfXXwljoCtuf3vm7CYxz5dgqPKM4Ggz4Q06UbbgB73zKQz4Ac%2B0tC7LNB7kqj%2FEL6oun3Pw8RZ4htWWVxkc8NE%2F%2FwU7cba%2BwPNzbJg%2FYgQ9bpgNEYQuRIBlsX%2FlmGmeElDS5zv%2FJ1t16U4C1yTUTyNxM4gHIBUUiAap62lxHDjB4uIb7d%2BVboSmyvt50S7nOxdRYOlUNXAUyRlVFc1qHcjzK0THc0rfTzxhMaocQMvVDZir2lGK1ztJ%2FscIIGOesqZjzN2W4ctM5Z%2BCrQoJ70%2FZA%2BHbVhnqGmBgX73vYQbx9FabhYH%2FsMFAn%2FiYYyNXB5T0BTscR5iDBf65LQTZ0X4NYIpznGGPTt8HxXeLKVzLXvKOcNOlCnbmfq2fdy4WtMwJ2rqavemJeIi64FPv0qbgp4IATpO2J215sujEQxl1UtXXuTVTzuLrROB%2B2ymy42RbdkYq6VY%2BheOpTEpJbmAWwDNqc0ujNBCm97UDUR84ffojCjwxCRAzN%2Bjyh%2Fk8C1TgUWFMJua5ooFRXZFYtpIN%2BoVYfk55cVLVFArb2ilPDnyVdB8Nf9H9gkUap4IiW7io3YGBJgwreah2QY6lwFtDqr5WTBHpQp9nJKCfOdVC%2BtkLiMLQlEClGFVj6nsMDwuyD8wFMl7cp9RuI0dWsdVWrGgXSa%2BNmtUbfh9EjFMb6drGxh0%2FlIz8WbuHAf3CyXcj1aA51ItSsf8UyXIwSizDTocSQnrORs6Uxe1niaaLbhk9FL9jj8f%2BaFuPX0qRQop1dsug7oKOO73XUCGJtrrC27j317o&X-Amz-Signature=94426c69740df71a0504833cd09c66ec387ad9a71d71fd00ec81d0eacce58a25&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b78b61feb8ee155d&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667WADF625%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T030505Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEEaCXVzLXdlc3QtMiJGMEQCHyuZu1CZbXGeruzo5Oyp9Mf3NeT3FKPnX7FoFiI45nsCIQDRZnmk3QB2VdAMN%2BO8J928UzIPoG8v1wJGbgQdl9YPfCqOBAgJEAAaDDYzNzQyMzE4MzgwNSIM40hWJzxOhRX4TBgvKusD19mPDEqW%2BPGjzA1CtJTbZ5iPKymeICaoMSrBbZAw8iuD5SE0lVJ%2BKMEKEW8sBzN0QhM7XdmfXXwljoCtuf3vm7CYxz5dgqPKM4Ggz4Q06UbbgB73zKQz4Ac%2B0tC7LNB7kqj%2FEL6oun3Pw8RZ4htWWVxkc8NE%2F%2FwU7cba%2BwPNzbJg%2FYgQ9bpgNEYQuRIBlsX%2FlmGmeElDS5zv%2FJ1t16U4C1yTUTyNxM4gHIBUUiAap62lxHDjB4uIb7d%2BVboSmyvt50S7nOxdRYOlUNXAUyRlVFc1qHcjzK0THc0rfTzxhMaocQMvVDZir2lGK1ztJ%2FscIIGOesqZjzN2W4ctM5Z%2BCrQoJ70%2FZA%2BHbVhnqGmBgX73vYQbx9FabhYH%2FsMFAn%2FiYYyNXB5T0BTscR5iDBf65LQTZ0X4NYIpznGGPTt8HxXeLKVzLXvKOcNOlCnbmfq2fdy4WtMwJ2rqavemJeIi64FPv0qbgp4IATpO2J215sujEQxl1UtXXuTVTzuLrROB%2B2ymy42RbdkYq6VY%2BheOpTEpJbmAWwDNqc0ujNBCm97UDUR84ffojCjwxCRAzN%2Bjyh%2Fk8C1TgUWFMJua5ooFRXZFYtpIN%2BoVYfk55cVLVFArb2ilPDnyVdB8Nf9H9gkUap4IiW7io3YGBJgwreah2QY6lwFtDqr5WTBHpQp9nJKCfOdVC%2BtkLiMLQlEClGFVj6nsMDwuyD8wFMl7cp9RuI0dWsdVWrGgXSa%2BNmtUbfh9EjFMb6drGxh0%2FlIz8WbuHAf3CyXcj1aA51ItSsf8UyXIwSizDTocSQnrORs6Uxe1niaaLbhk9FL9jj8f%2BaFuPX0qRQop1dsug7oKOO73XUCGJtrrC27j317o&X-Amz-Signature=de0b4ab0a6d19251ae67909464e255df484b52463cae95e6b4d613ee977d3d9f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=678acc9a5f878c97&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667WADF625%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T030505Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEEaCXVzLXdlc3QtMiJGMEQCHyuZu1CZbXGeruzo5Oyp9Mf3NeT3FKPnX7FoFiI45nsCIQDRZnmk3QB2VdAMN%2BO8J928UzIPoG8v1wJGbgQdl9YPfCqOBAgJEAAaDDYzNzQyMzE4MzgwNSIM40hWJzxOhRX4TBgvKusD19mPDEqW%2BPGjzA1CtJTbZ5iPKymeICaoMSrBbZAw8iuD5SE0lVJ%2BKMEKEW8sBzN0QhM7XdmfXXwljoCtuf3vm7CYxz5dgqPKM4Ggz4Q06UbbgB73zKQz4Ac%2B0tC7LNB7kqj%2FEL6oun3Pw8RZ4htWWVxkc8NE%2F%2FwU7cba%2BwPNzbJg%2FYgQ9bpgNEYQuRIBlsX%2FlmGmeElDS5zv%2FJ1t16U4C1yTUTyNxM4gHIBUUiAap62lxHDjB4uIb7d%2BVboSmyvt50S7nOxdRYOlUNXAUyRlVFc1qHcjzK0THc0rfTzxhMaocQMvVDZir2lGK1ztJ%2FscIIGOesqZjzN2W4ctM5Z%2BCrQoJ70%2FZA%2BHbVhnqGmBgX73vYQbx9FabhYH%2FsMFAn%2FiYYyNXB5T0BTscR5iDBf65LQTZ0X4NYIpznGGPTt8HxXeLKVzLXvKOcNOlCnbmfq2fdy4WtMwJ2rqavemJeIi64FPv0qbgp4IATpO2J215sujEQxl1UtXXuTVTzuLrROB%2B2ymy42RbdkYq6VY%2BheOpTEpJbmAWwDNqc0ujNBCm97UDUR84ffojCjwxCRAzN%2Bjyh%2Fk8C1TgUWFMJua5ooFRXZFYtpIN%2BoVYfk55cVLVFArb2ilPDnyVdB8Nf9H9gkUap4IiW7io3YGBJgwreah2QY6lwFtDqr5WTBHpQp9nJKCfOdVC%2BtkLiMLQlEClGFVj6nsMDwuyD8wFMl7cp9RuI0dWsdVWrGgXSa%2BNmtUbfh9EjFMb6drGxh0%2FlIz8WbuHAf3CyXcj1aA51ItSsf8UyXIwSizDTocSQnrORs6Uxe1niaaLbhk9FL9jj8f%2BaFuPX0qRQop1dsug7oKOO73XUCGJtrrC27j317o&X-Amz-Signature=a83b6370fe185a0c7c6fd91d3a49f1cd7b412a17a4d5538b970a81c688143b34&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0d404e8d1d2c2362&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667WADF625%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T030505Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEEaCXVzLXdlc3QtMiJGMEQCHyuZu1CZbXGeruzo5Oyp9Mf3NeT3FKPnX7FoFiI45nsCIQDRZnmk3QB2VdAMN%2BO8J928UzIPoG8v1wJGbgQdl9YPfCqOBAgJEAAaDDYzNzQyMzE4MzgwNSIM40hWJzxOhRX4TBgvKusD19mPDEqW%2BPGjzA1CtJTbZ5iPKymeICaoMSrBbZAw8iuD5SE0lVJ%2BKMEKEW8sBzN0QhM7XdmfXXwljoCtuf3vm7CYxz5dgqPKM4Ggz4Q06UbbgB73zKQz4Ac%2B0tC7LNB7kqj%2FEL6oun3Pw8RZ4htWWVxkc8NE%2F%2FwU7cba%2BwPNzbJg%2FYgQ9bpgNEYQuRIBlsX%2FlmGmeElDS5zv%2FJ1t16U4C1yTUTyNxM4gHIBUUiAap62lxHDjB4uIb7d%2BVboSmyvt50S7nOxdRYOlUNXAUyRlVFc1qHcjzK0THc0rfTzxhMaocQMvVDZir2lGK1ztJ%2FscIIGOesqZjzN2W4ctM5Z%2BCrQoJ70%2FZA%2BHbVhnqGmBgX73vYQbx9FabhYH%2FsMFAn%2FiYYyNXB5T0BTscR5iDBf65LQTZ0X4NYIpznGGPTt8HxXeLKVzLXvKOcNOlCnbmfq2fdy4WtMwJ2rqavemJeIi64FPv0qbgp4IATpO2J215sujEQxl1UtXXuTVTzuLrROB%2B2ymy42RbdkYq6VY%2BheOpTEpJbmAWwDNqc0ujNBCm97UDUR84ffojCjwxCRAzN%2Bjyh%2Fk8C1TgUWFMJua5ooFRXZFYtpIN%2BoVYfk55cVLVFArb2ilPDnyVdB8Nf9H9gkUap4IiW7io3YGBJgwreah2QY6lwFtDqr5WTBHpQp9nJKCfOdVC%2BtkLiMLQlEClGFVj6nsMDwuyD8wFMl7cp9RuI0dWsdVWrGgXSa%2BNmtUbfh9EjFMb6drGxh0%2FlIz8WbuHAf3CyXcj1aA51ItSsf8UyXIwSizDTocSQnrORs6Uxe1niaaLbhk9FL9jj8f%2BaFuPX0qRQop1dsug7oKOO73XUCGJtrrC27j317o&X-Amz-Signature=b8d356aa25f75a584a11bd3da6a1593430f8503f921bc38f647232bb3c84f36c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=aec42b6edcbbf387&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667WADF625%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T030505Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEEaCXVzLXdlc3QtMiJGMEQCHyuZu1CZbXGeruzo5Oyp9Mf3NeT3FKPnX7FoFiI45nsCIQDRZnmk3QB2VdAMN%2BO8J928UzIPoG8v1wJGbgQdl9YPfCqOBAgJEAAaDDYzNzQyMzE4MzgwNSIM40hWJzxOhRX4TBgvKusD19mPDEqW%2BPGjzA1CtJTbZ5iPKymeICaoMSrBbZAw8iuD5SE0lVJ%2BKMEKEW8sBzN0QhM7XdmfXXwljoCtuf3vm7CYxz5dgqPKM4Ggz4Q06UbbgB73zKQz4Ac%2B0tC7LNB7kqj%2FEL6oun3Pw8RZ4htWWVxkc8NE%2F%2FwU7cba%2BwPNzbJg%2FYgQ9bpgNEYQuRIBlsX%2FlmGmeElDS5zv%2FJ1t16U4C1yTUTyNxM4gHIBUUiAap62lxHDjB4uIb7d%2BVboSmyvt50S7nOxdRYOlUNXAUyRlVFc1qHcjzK0THc0rfTzxhMaocQMvVDZir2lGK1ztJ%2FscIIGOesqZjzN2W4ctM5Z%2BCrQoJ70%2FZA%2BHbVhnqGmBgX73vYQbx9FabhYH%2FsMFAn%2FiYYyNXB5T0BTscR5iDBf65LQTZ0X4NYIpznGGPTt8HxXeLKVzLXvKOcNOlCnbmfq2fdy4WtMwJ2rqavemJeIi64FPv0qbgp4IATpO2J215sujEQxl1UtXXuTVTzuLrROB%2B2ymy42RbdkYq6VY%2BheOpTEpJbmAWwDNqc0ujNBCm97UDUR84ffojCjwxCRAzN%2Bjyh%2Fk8C1TgUWFMJua5ooFRXZFYtpIN%2BoVYfk55cVLVFArb2ilPDnyVdB8Nf9H9gkUap4IiW7io3YGBJgwreah2QY6lwFtDqr5WTBHpQp9nJKCfOdVC%2BtkLiMLQlEClGFVj6nsMDwuyD8wFMl7cp9RuI0dWsdVWrGgXSa%2BNmtUbfh9EjFMb6drGxh0%2FlIz8WbuHAf3CyXcj1aA51ItSsf8UyXIwSizDTocSQnrORs6Uxe1niaaLbhk9FL9jj8f%2BaFuPX0qRQop1dsug7oKOO73XUCGJtrrC27j317o&X-Amz-Signature=08e4c653c6597e024f857929ec0118878db3f53437dc74e764d215e22755a240&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=28ce817eccdad940&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667WADF625%2F20261221%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261221T030505Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEEaCXVzLXdlc3QtMiJGMEQCHyuZu1CZbXGeruzo5Oyp9Mf3NeT3FKPnX7FoFiI45nsCIQDRZnmk3QB2VdAMN%2BO8J928UzIPoG8v1wJGbgQdl9YPfCqOBAgJEAAaDDYzNzQyMzE4MzgwNSIM40hWJzxOhRX4TBgvKusD19mPDEqW%2BPGjzA1CtJTbZ5iPKymeICaoMSrBbZAw8iuD5SE0lVJ%2BKMEKEW8sBzN0QhM7XdmfXXwljoCtuf3vm7CYxz5dgqPKM4Ggz4Q06UbbgB73zKQz4Ac%2B0tC7LNB7kqj%2FEL6oun3Pw8RZ4htWWVxkc8NE%2F%2FwU7cba%2BwPNzbJg%2FYgQ9bpgNEYQuRIBlsX%2FlmGmeElDS5zv%2FJ1t16U4C1yTUTyNxM4gHIBUUiAap62lxHDjB4uIb7d%2BVboSmyvt50S7nOxdRYOlUNXAUyRlVFc1qHcjzK0THc0rfTzxhMaocQMvVDZir2lGK1ztJ%2FscIIGOesqZjzN2W4ctM5Z%2BCrQoJ70%2FZA%2BHbVhnqGmBgX73vYQbx9FabhYH%2FsMFAn%2FiYYyNXB5T0BTscR5iDBf65LQTZ0X4NYIpznGGPTt8HxXeLKVzLXvKOcNOlCnbmfq2fdy4WtMwJ2rqavemJeIi64FPv0qbgp4IATpO2J215sujEQxl1UtXXuTVTzuLrROB%2B2ymy42RbdkYq6VY%2BheOpTEpJbmAWwDNqc0ujNBCm97UDUR84ffojCjwxCRAzN%2Bjyh%2Fk8C1TgUWFMJua5ooFRXZFYtpIN%2BoVYfk55cVLVFArb2ilPDnyVdB8Nf9H9gkUap4IiW7io3YGBJgwreah2QY6lwFtDqr5WTBHpQp9nJKCfOdVC%2BtkLiMLQlEClGFVj6nsMDwuyD8wFMl7cp9RuI0dWsdVWrGgXSa%2BNmtUbfh9EjFMb6drGxh0%2FlIz8WbuHAf3CyXcj1aA51ItSsf8UyXIwSizDTocSQnrORs6Uxe1niaaLbhk9FL9jj8f%2BaFuPX0qRQop1dsug7oKOO73XUCGJtrrC27j317o&X-Amz-Signature=5e13007e63a01db509ac6d569286340d949677fb6b0c207787ecac6dd8533387&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8bbf61ea50a3ceb5&x-notion-source=api)
