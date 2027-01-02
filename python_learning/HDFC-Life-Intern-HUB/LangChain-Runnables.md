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
fetched_at: '2027-01-02T04:01:23.322Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WWIPFTUL%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T040118Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJGMEQCIF%2FkUNyOQTQxkjbOuKrJZjFEnVvIar94N9%2FQSov7XNFhAiBopf1u8sLX4ObzFIgghxIEuCYvhv5L1xtfuohLxtiGMSqOBAgrEAAaDDYzNzQyMzE4MzgwNSIMmc%2FQUD0GTOai9P%2FFKusDxng85SrlEOvZnhIgLTksoPSzpQ5J3OIISj%2Fr0VmP6C6K0pHAnDdjwFjqltjwIV50oEiKrLufQeFCI6FgEM9SWgmtrlko0cfqZCP9BsDOvb7a4I4Ntg8DNIWFgA9MmSAt4aOV11HtXmnR%2Bxm%2F8wtpEiKocL1qvp4tmHcdLnfp6PavzBWMCssNdV80OpF5YAoJaBT%2BRdsA7B82ZgIeOaG7i9r1BmWkRiaGnYVwwAFlck8aLsKtOVIWj6RcmrXCu1glOFVNZNZxQgKPeBKvIP0VuBmDYBwxZhAsKxsNAEGn5PznwMWy5%2Bx21vniQhmmlrbYhcpnnz4H5g1AwKZ6TKjbDJE3IONMuYA%2BctyGJ9v06YMpRWNlfWb3DuJKIXbDn4r%2F5IAVSdmxTFG1rWWMay48OOTpYnSAhXacodhiSfPSoCFBHw61TYTg7BIPhgokl8p2MSWPuNpQBOualWZSINzjoOhDYzTfN2jV%2FuNqLuMDow3ZCacRjprVtf6SsLLoq0czl5ysLXaaP6AK%2FdFL3KrQx6inahE%2FK8zT26MZyYevaCyk1oInWIo%2Bj17x6jkeaivM%2BXdzLI3boNUEmfzRqSCqb0xblFfZHoDBLhP5A%2Ffpa%2Bm7IY1bh7CXfH0sCuNUKMYa7q%2FTX%2BLhQBVxeNUw%2Fsnh2QY6lwG4ZVzvqa21o8f%2FAMsHEKxnPlYIEmw7pnBu%2BPGs%2FuF388Y4AWuUfpLsuymKD%2BQfCDMRES3tQQUnLH%2Bgr6TPTNOR52NbbkVLQsj6a8Ie2i1kwjWZUft98b1MkcmeRHptVdBLleyKveRP6QfU1VtmVqQ1o21vDvVKThaEj43btoUPTiQer0PiK5z4uQT1gUC%2F6dGkYYkxf2JX&X-Amz-Signature=d1c54404b403707eb01604fb8c68402ccbcbec184fa5aa9c2cfec7f4e3d16898&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3b13da8040e88b4f&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WWIPFTUL%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T040118Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJGMEQCIF%2FkUNyOQTQxkjbOuKrJZjFEnVvIar94N9%2FQSov7XNFhAiBopf1u8sLX4ObzFIgghxIEuCYvhv5L1xtfuohLxtiGMSqOBAgrEAAaDDYzNzQyMzE4MzgwNSIMmc%2FQUD0GTOai9P%2FFKusDxng85SrlEOvZnhIgLTksoPSzpQ5J3OIISj%2Fr0VmP6C6K0pHAnDdjwFjqltjwIV50oEiKrLufQeFCI6FgEM9SWgmtrlko0cfqZCP9BsDOvb7a4I4Ntg8DNIWFgA9MmSAt4aOV11HtXmnR%2Bxm%2F8wtpEiKocL1qvp4tmHcdLnfp6PavzBWMCssNdV80OpF5YAoJaBT%2BRdsA7B82ZgIeOaG7i9r1BmWkRiaGnYVwwAFlck8aLsKtOVIWj6RcmrXCu1glOFVNZNZxQgKPeBKvIP0VuBmDYBwxZhAsKxsNAEGn5PznwMWy5%2Bx21vniQhmmlrbYhcpnnz4H5g1AwKZ6TKjbDJE3IONMuYA%2BctyGJ9v06YMpRWNlfWb3DuJKIXbDn4r%2F5IAVSdmxTFG1rWWMay48OOTpYnSAhXacodhiSfPSoCFBHw61TYTg7BIPhgokl8p2MSWPuNpQBOualWZSINzjoOhDYzTfN2jV%2FuNqLuMDow3ZCacRjprVtf6SsLLoq0czl5ysLXaaP6AK%2FdFL3KrQx6inahE%2FK8zT26MZyYevaCyk1oInWIo%2Bj17x6jkeaivM%2BXdzLI3boNUEmfzRqSCqb0xblFfZHoDBLhP5A%2Ffpa%2Bm7IY1bh7CXfH0sCuNUKMYa7q%2FTX%2BLhQBVxeNUw%2Fsnh2QY6lwG4ZVzvqa21o8f%2FAMsHEKxnPlYIEmw7pnBu%2BPGs%2FuF388Y4AWuUfpLsuymKD%2BQfCDMRES3tQQUnLH%2Bgr6TPTNOR52NbbkVLQsj6a8Ie2i1kwjWZUft98b1MkcmeRHptVdBLleyKveRP6QfU1VtmVqQ1o21vDvVKThaEj43btoUPTiQer0PiK5z4uQT1gUC%2F6dGkYYkxf2JX&X-Amz-Signature=baa75df9f46ae613d021acab7b484fc44790c2581736f3393de8ae837998379b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a2a0812b4ca4b263&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WWIPFTUL%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T040118Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJGMEQCIF%2FkUNyOQTQxkjbOuKrJZjFEnVvIar94N9%2FQSov7XNFhAiBopf1u8sLX4ObzFIgghxIEuCYvhv5L1xtfuohLxtiGMSqOBAgrEAAaDDYzNzQyMzE4MzgwNSIMmc%2FQUD0GTOai9P%2FFKusDxng85SrlEOvZnhIgLTksoPSzpQ5J3OIISj%2Fr0VmP6C6K0pHAnDdjwFjqltjwIV50oEiKrLufQeFCI6FgEM9SWgmtrlko0cfqZCP9BsDOvb7a4I4Ntg8DNIWFgA9MmSAt4aOV11HtXmnR%2Bxm%2F8wtpEiKocL1qvp4tmHcdLnfp6PavzBWMCssNdV80OpF5YAoJaBT%2BRdsA7B82ZgIeOaG7i9r1BmWkRiaGnYVwwAFlck8aLsKtOVIWj6RcmrXCu1glOFVNZNZxQgKPeBKvIP0VuBmDYBwxZhAsKxsNAEGn5PznwMWy5%2Bx21vniQhmmlrbYhcpnnz4H5g1AwKZ6TKjbDJE3IONMuYA%2BctyGJ9v06YMpRWNlfWb3DuJKIXbDn4r%2F5IAVSdmxTFG1rWWMay48OOTpYnSAhXacodhiSfPSoCFBHw61TYTg7BIPhgokl8p2MSWPuNpQBOualWZSINzjoOhDYzTfN2jV%2FuNqLuMDow3ZCacRjprVtf6SsLLoq0czl5ysLXaaP6AK%2FdFL3KrQx6inahE%2FK8zT26MZyYevaCyk1oInWIo%2Bj17x6jkeaivM%2BXdzLI3boNUEmfzRqSCqb0xblFfZHoDBLhP5A%2Ffpa%2Bm7IY1bh7CXfH0sCuNUKMYa7q%2FTX%2BLhQBVxeNUw%2Fsnh2QY6lwG4ZVzvqa21o8f%2FAMsHEKxnPlYIEmw7pnBu%2BPGs%2FuF388Y4AWuUfpLsuymKD%2BQfCDMRES3tQQUnLH%2Bgr6TPTNOR52NbbkVLQsj6a8Ie2i1kwjWZUft98b1MkcmeRHptVdBLleyKveRP6QfU1VtmVqQ1o21vDvVKThaEj43btoUPTiQer0PiK5z4uQT1gUC%2F6dGkYYkxf2JX&X-Amz-Signature=40f69625e4a9e33acdef860bd0635d3cb505834e6d58cb0e53c76559ee447d63&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8f887d7536d116e5&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WWIPFTUL%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T040118Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJGMEQCIF%2FkUNyOQTQxkjbOuKrJZjFEnVvIar94N9%2FQSov7XNFhAiBopf1u8sLX4ObzFIgghxIEuCYvhv5L1xtfuohLxtiGMSqOBAgrEAAaDDYzNzQyMzE4MzgwNSIMmc%2FQUD0GTOai9P%2FFKusDxng85SrlEOvZnhIgLTksoPSzpQ5J3OIISj%2Fr0VmP6C6K0pHAnDdjwFjqltjwIV50oEiKrLufQeFCI6FgEM9SWgmtrlko0cfqZCP9BsDOvb7a4I4Ntg8DNIWFgA9MmSAt4aOV11HtXmnR%2Bxm%2F8wtpEiKocL1qvp4tmHcdLnfp6PavzBWMCssNdV80OpF5YAoJaBT%2BRdsA7B82ZgIeOaG7i9r1BmWkRiaGnYVwwAFlck8aLsKtOVIWj6RcmrXCu1glOFVNZNZxQgKPeBKvIP0VuBmDYBwxZhAsKxsNAEGn5PznwMWy5%2Bx21vniQhmmlrbYhcpnnz4H5g1AwKZ6TKjbDJE3IONMuYA%2BctyGJ9v06YMpRWNlfWb3DuJKIXbDn4r%2F5IAVSdmxTFG1rWWMay48OOTpYnSAhXacodhiSfPSoCFBHw61TYTg7BIPhgokl8p2MSWPuNpQBOualWZSINzjoOhDYzTfN2jV%2FuNqLuMDow3ZCacRjprVtf6SsLLoq0czl5ysLXaaP6AK%2FdFL3KrQx6inahE%2FK8zT26MZyYevaCyk1oInWIo%2Bj17x6jkeaivM%2BXdzLI3boNUEmfzRqSCqb0xblFfZHoDBLhP5A%2Ffpa%2Bm7IY1bh7CXfH0sCuNUKMYa7q%2FTX%2BLhQBVxeNUw%2Fsnh2QY6lwG4ZVzvqa21o8f%2FAMsHEKxnPlYIEmw7pnBu%2BPGs%2FuF388Y4AWuUfpLsuymKD%2BQfCDMRES3tQQUnLH%2Bgr6TPTNOR52NbbkVLQsj6a8Ie2i1kwjWZUft98b1MkcmeRHptVdBLleyKveRP6QfU1VtmVqQ1o21vDvVKThaEj43btoUPTiQer0PiK5z4uQT1gUC%2F6dGkYYkxf2JX&X-Amz-Signature=774f3d9e884cd5bbd4654f4014cb977b1c71172d40217394c03bc6161bda6584&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0153a55371c5d6c3&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WWIPFTUL%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T040118Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJGMEQCIF%2FkUNyOQTQxkjbOuKrJZjFEnVvIar94N9%2FQSov7XNFhAiBopf1u8sLX4ObzFIgghxIEuCYvhv5L1xtfuohLxtiGMSqOBAgrEAAaDDYzNzQyMzE4MzgwNSIMmc%2FQUD0GTOai9P%2FFKusDxng85SrlEOvZnhIgLTksoPSzpQ5J3OIISj%2Fr0VmP6C6K0pHAnDdjwFjqltjwIV50oEiKrLufQeFCI6FgEM9SWgmtrlko0cfqZCP9BsDOvb7a4I4Ntg8DNIWFgA9MmSAt4aOV11HtXmnR%2Bxm%2F8wtpEiKocL1qvp4tmHcdLnfp6PavzBWMCssNdV80OpF5YAoJaBT%2BRdsA7B82ZgIeOaG7i9r1BmWkRiaGnYVwwAFlck8aLsKtOVIWj6RcmrXCu1glOFVNZNZxQgKPeBKvIP0VuBmDYBwxZhAsKxsNAEGn5PznwMWy5%2Bx21vniQhmmlrbYhcpnnz4H5g1AwKZ6TKjbDJE3IONMuYA%2BctyGJ9v06YMpRWNlfWb3DuJKIXbDn4r%2F5IAVSdmxTFG1rWWMay48OOTpYnSAhXacodhiSfPSoCFBHw61TYTg7BIPhgokl8p2MSWPuNpQBOualWZSINzjoOhDYzTfN2jV%2FuNqLuMDow3ZCacRjprVtf6SsLLoq0czl5ysLXaaP6AK%2FdFL3KrQx6inahE%2FK8zT26MZyYevaCyk1oInWIo%2Bj17x6jkeaivM%2BXdzLI3boNUEmfzRqSCqb0xblFfZHoDBLhP5A%2Ffpa%2Bm7IY1bh7CXfH0sCuNUKMYa7q%2FTX%2BLhQBVxeNUw%2Fsnh2QY6lwG4ZVzvqa21o8f%2FAMsHEKxnPlYIEmw7pnBu%2BPGs%2FuF388Y4AWuUfpLsuymKD%2BQfCDMRES3tQQUnLH%2Bgr6TPTNOR52NbbkVLQsj6a8Ie2i1kwjWZUft98b1MkcmeRHptVdBLleyKveRP6QfU1VtmVqQ1o21vDvVKThaEj43btoUPTiQer0PiK5z4uQT1gUC%2F6dGkYYkxf2JX&X-Amz-Signature=5fe08e9cbf717bc4b4048e306e638f1c3b95f6c367cc5b022a1b67f6347ee460&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4e8343c23c485d8b&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WWIPFTUL%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T040118Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJGMEQCIF%2FkUNyOQTQxkjbOuKrJZjFEnVvIar94N9%2FQSov7XNFhAiBopf1u8sLX4ObzFIgghxIEuCYvhv5L1xtfuohLxtiGMSqOBAgrEAAaDDYzNzQyMzE4MzgwNSIMmc%2FQUD0GTOai9P%2FFKusDxng85SrlEOvZnhIgLTksoPSzpQ5J3OIISj%2Fr0VmP6C6K0pHAnDdjwFjqltjwIV50oEiKrLufQeFCI6FgEM9SWgmtrlko0cfqZCP9BsDOvb7a4I4Ntg8DNIWFgA9MmSAt4aOV11HtXmnR%2Bxm%2F8wtpEiKocL1qvp4tmHcdLnfp6PavzBWMCssNdV80OpF5YAoJaBT%2BRdsA7B82ZgIeOaG7i9r1BmWkRiaGnYVwwAFlck8aLsKtOVIWj6RcmrXCu1glOFVNZNZxQgKPeBKvIP0VuBmDYBwxZhAsKxsNAEGn5PznwMWy5%2Bx21vniQhmmlrbYhcpnnz4H5g1AwKZ6TKjbDJE3IONMuYA%2BctyGJ9v06YMpRWNlfWb3DuJKIXbDn4r%2F5IAVSdmxTFG1rWWMay48OOTpYnSAhXacodhiSfPSoCFBHw61TYTg7BIPhgokl8p2MSWPuNpQBOualWZSINzjoOhDYzTfN2jV%2FuNqLuMDow3ZCacRjprVtf6SsLLoq0czl5ysLXaaP6AK%2FdFL3KrQx6inahE%2FK8zT26MZyYevaCyk1oInWIo%2Bj17x6jkeaivM%2BXdzLI3boNUEmfzRqSCqb0xblFfZHoDBLhP5A%2Ffpa%2Bm7IY1bh7CXfH0sCuNUKMYa7q%2FTX%2BLhQBVxeNUw%2Fsnh2QY6lwG4ZVzvqa21o8f%2FAMsHEKxnPlYIEmw7pnBu%2BPGs%2FuF388Y4AWuUfpLsuymKD%2BQfCDMRES3tQQUnLH%2Bgr6TPTNOR52NbbkVLQsj6a8Ie2i1kwjWZUft98b1MkcmeRHptVdBLleyKveRP6QfU1VtmVqQ1o21vDvVKThaEj43btoUPTiQer0PiK5z4uQT1gUC%2F6dGkYYkxf2JX&X-Amz-Signature=2c1f3a60f84f8fe46e19c3e9d9ae158815aab5fc82d4bf261ece978ab0cd382e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=71e7256d1be67797&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WWIPFTUL%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T040118Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJGMEQCIF%2FkUNyOQTQxkjbOuKrJZjFEnVvIar94N9%2FQSov7XNFhAiBopf1u8sLX4ObzFIgghxIEuCYvhv5L1xtfuohLxtiGMSqOBAgrEAAaDDYzNzQyMzE4MzgwNSIMmc%2FQUD0GTOai9P%2FFKusDxng85SrlEOvZnhIgLTksoPSzpQ5J3OIISj%2Fr0VmP6C6K0pHAnDdjwFjqltjwIV50oEiKrLufQeFCI6FgEM9SWgmtrlko0cfqZCP9BsDOvb7a4I4Ntg8DNIWFgA9MmSAt4aOV11HtXmnR%2Bxm%2F8wtpEiKocL1qvp4tmHcdLnfp6PavzBWMCssNdV80OpF5YAoJaBT%2BRdsA7B82ZgIeOaG7i9r1BmWkRiaGnYVwwAFlck8aLsKtOVIWj6RcmrXCu1glOFVNZNZxQgKPeBKvIP0VuBmDYBwxZhAsKxsNAEGn5PznwMWy5%2Bx21vniQhmmlrbYhcpnnz4H5g1AwKZ6TKjbDJE3IONMuYA%2BctyGJ9v06YMpRWNlfWb3DuJKIXbDn4r%2F5IAVSdmxTFG1rWWMay48OOTpYnSAhXacodhiSfPSoCFBHw61TYTg7BIPhgokl8p2MSWPuNpQBOualWZSINzjoOhDYzTfN2jV%2FuNqLuMDow3ZCacRjprVtf6SsLLoq0czl5ysLXaaP6AK%2FdFL3KrQx6inahE%2FK8zT26MZyYevaCyk1oInWIo%2Bj17x6jkeaivM%2BXdzLI3boNUEmfzRqSCqb0xblFfZHoDBLhP5A%2Ffpa%2Bm7IY1bh7CXfH0sCuNUKMYa7q%2FTX%2BLhQBVxeNUw%2Fsnh2QY6lwG4ZVzvqa21o8f%2FAMsHEKxnPlYIEmw7pnBu%2BPGs%2FuF388Y4AWuUfpLsuymKD%2BQfCDMRES3tQQUnLH%2Bgr6TPTNOR52NbbkVLQsj6a8Ie2i1kwjWZUft98b1MkcmeRHptVdBLleyKveRP6QfU1VtmVqQ1o21vDvVKThaEj43btoUPTiQer0PiK5z4uQT1gUC%2F6dGkYYkxf2JX&X-Amz-Signature=a36faa8cb65cbae0f7d21973048a8bf5be16a1ff3c30f1b38cd6b7602813b521&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=eb67417f645ed3b5&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WWIPFTUL%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T040118Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJGMEQCIF%2FkUNyOQTQxkjbOuKrJZjFEnVvIar94N9%2FQSov7XNFhAiBopf1u8sLX4ObzFIgghxIEuCYvhv5L1xtfuohLxtiGMSqOBAgrEAAaDDYzNzQyMzE4MzgwNSIMmc%2FQUD0GTOai9P%2FFKusDxng85SrlEOvZnhIgLTksoPSzpQ5J3OIISj%2Fr0VmP6C6K0pHAnDdjwFjqltjwIV50oEiKrLufQeFCI6FgEM9SWgmtrlko0cfqZCP9BsDOvb7a4I4Ntg8DNIWFgA9MmSAt4aOV11HtXmnR%2Bxm%2F8wtpEiKocL1qvp4tmHcdLnfp6PavzBWMCssNdV80OpF5YAoJaBT%2BRdsA7B82ZgIeOaG7i9r1BmWkRiaGnYVwwAFlck8aLsKtOVIWj6RcmrXCu1glOFVNZNZxQgKPeBKvIP0VuBmDYBwxZhAsKxsNAEGn5PznwMWy5%2Bx21vniQhmmlrbYhcpnnz4H5g1AwKZ6TKjbDJE3IONMuYA%2BctyGJ9v06YMpRWNlfWb3DuJKIXbDn4r%2F5IAVSdmxTFG1rWWMay48OOTpYnSAhXacodhiSfPSoCFBHw61TYTg7BIPhgokl8p2MSWPuNpQBOualWZSINzjoOhDYzTfN2jV%2FuNqLuMDow3ZCacRjprVtf6SsLLoq0czl5ysLXaaP6AK%2FdFL3KrQx6inahE%2FK8zT26MZyYevaCyk1oInWIo%2Bj17x6jkeaivM%2BXdzLI3boNUEmfzRqSCqb0xblFfZHoDBLhP5A%2Ffpa%2Bm7IY1bh7CXfH0sCuNUKMYa7q%2FTX%2BLhQBVxeNUw%2Fsnh2QY6lwG4ZVzvqa21o8f%2FAMsHEKxnPlYIEmw7pnBu%2BPGs%2FuF388Y4AWuUfpLsuymKD%2BQfCDMRES3tQQUnLH%2Bgr6TPTNOR52NbbkVLQsj6a8Ie2i1kwjWZUft98b1MkcmeRHptVdBLleyKveRP6QfU1VtmVqQ1o21vDvVKThaEj43btoUPTiQer0PiK5z4uQT1gUC%2F6dGkYYkxf2JX&X-Amz-Signature=8565629f578c745d372f2956002d6debca802cc8c0940e9cade1aa04bb6a4d70&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8d456ab58bdd72b5&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WWIPFTUL%2F20270102%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20270102T040118Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEGMaCXVzLXdlc3QtMiJGMEQCIF%2FkUNyOQTQxkjbOuKrJZjFEnVvIar94N9%2FQSov7XNFhAiBopf1u8sLX4ObzFIgghxIEuCYvhv5L1xtfuohLxtiGMSqOBAgrEAAaDDYzNzQyMzE4MzgwNSIMmc%2FQUD0GTOai9P%2FFKusDxng85SrlEOvZnhIgLTksoPSzpQ5J3OIISj%2Fr0VmP6C6K0pHAnDdjwFjqltjwIV50oEiKrLufQeFCI6FgEM9SWgmtrlko0cfqZCP9BsDOvb7a4I4Ntg8DNIWFgA9MmSAt4aOV11HtXmnR%2Bxm%2F8wtpEiKocL1qvp4tmHcdLnfp6PavzBWMCssNdV80OpF5YAoJaBT%2BRdsA7B82ZgIeOaG7i9r1BmWkRiaGnYVwwAFlck8aLsKtOVIWj6RcmrXCu1glOFVNZNZxQgKPeBKvIP0VuBmDYBwxZhAsKxsNAEGn5PznwMWy5%2Bx21vniQhmmlrbYhcpnnz4H5g1AwKZ6TKjbDJE3IONMuYA%2BctyGJ9v06YMpRWNlfWb3DuJKIXbDn4r%2F5IAVSdmxTFG1rWWMay48OOTpYnSAhXacodhiSfPSoCFBHw61TYTg7BIPhgokl8p2MSWPuNpQBOualWZSINzjoOhDYzTfN2jV%2FuNqLuMDow3ZCacRjprVtf6SsLLoq0czl5ysLXaaP6AK%2FdFL3KrQx6inahE%2FK8zT26MZyYevaCyk1oInWIo%2Bj17x6jkeaivM%2BXdzLI3boNUEmfzRqSCqb0xblFfZHoDBLhP5A%2Ffpa%2Bm7IY1bh7CXfH0sCuNUKMYa7q%2FTX%2BLhQBVxeNUw%2Fsnh2QY6lwG4ZVzvqa21o8f%2FAMsHEKxnPlYIEmw7pnBu%2BPGs%2FuF388Y4AWuUfpLsuymKD%2BQfCDMRES3tQQUnLH%2Bgr6TPTNOR52NbbkVLQsj6a8Ie2i1kwjWZUft98b1MkcmeRHptVdBLleyKveRP6QfU1VtmVqQ1o21vDvVKThaEj43btoUPTiQer0PiK5z4uQT1gUC%2F6dGkYYkxf2JX&X-Amz-Signature=5f465d6cf91bf9e2e9e42e6a014daabdcf3eaabe0dcba16f22cce47fd5fd6370&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4a9757290bde57ed&x-notion-source=api)
