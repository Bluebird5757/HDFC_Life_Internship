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
fetched_at: '2026-12-20T02:49:02.125Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W4PG5QLE%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024856Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECsaCXVzLXdlc3QtMiJHMEUCIClG%2F%2B2Pnf76rpMEFuWIiqub6P6e2egy9eY4iGw78JDXAiEArJ7rUAGNpP33HZxy2ZmG202tO7k%2BUZ%2BYdxbJsT8BWAgqlwQI8%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPr5nbNxRhrQwpvuwCrrA94ggYkbzCg6MGr409g4O1I9cC4y8tgvFykOzFDfmxUPm6GDhqlYQXz4TDAELoYJMMn6itYmETip8ev30RyBQqoVk4JsPrH2mIkIDmqhbnGAJEPPqGRgcjjk0F7GyeN%2BHbSxO0x7RPBNLs1ab6zA7CyQVXlKtd8KpoKXuY%2FH5G4ZmgPfYI%2BInrr9q4tIOiHH6hNy3jZlbZ%2Be7lOpyignjgfv4%2Ftm8Bl9dxSDIPcc3FFWAfoxyBD3FQSmY8UBfu2IQ5mfsyRxgohMyZgiObkc6xLudX%2BEuLdzIKu17svkhkBT1iBDBnxTIgOJ5kyqOIiXACHqk8Z2vzynFcd0rfmsmmSxhDAMfvZyVp0aXsR%2FGnTf7XqNNYZzrr5NssgJqS%2FDqaVX4yqByxttHLYMc%2FJ07iqHdiK%2FSFAn2FIqtNMzZo4ZTabcb%2F6tWLthNhYOfpC7bpjMdEaqbqCUkl7KFhcVewsxD1PFOFrJGeGJ2THzEaQfzcrJOTs1pXBU2PI8gs0w5b681ox0UApEb9HR9FtDch5pfI0WfjwoH1jwGvhVIaipDwwaydj7zrd3dw7IHftpAe0AncVToAIPGNjlrBIJM%2FtHD9VPeXm5Is7y7z6Beg%2FOdgb68%2BsLN3pDAUCTwwpJCY7NTUGBAdCzN%2BLFMKr7nNkGOpYBZeHQFDkIU6NcgMkcV8daK0x%2FooNTmX2Cm2LIRzmm6SFz5%2BMAGd4h2faxTp45tQpxopjkGpVjo3SrW1c78%2Bfz4QvEN9nJijVZi6XtGeIAGtuszcFSIYEdnNRkVyHEjnT%2F2uAgQux55FTkFCmWk6hQcPNkcQ23QcdVA1ib2DTQC25pBsgnwNd5P8S4j%2BHZ%2Brbl3cGHiwtV&X-Amz-Signature=c041efa13ff3edc8589896be85511b6f8ad6f3e7f9f48ac804659b392c894ce0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=be613b5801181b16&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W4PG5QLE%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024856Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECsaCXVzLXdlc3QtMiJHMEUCIClG%2F%2B2Pnf76rpMEFuWIiqub6P6e2egy9eY4iGw78JDXAiEArJ7rUAGNpP33HZxy2ZmG202tO7k%2BUZ%2BYdxbJsT8BWAgqlwQI8%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPr5nbNxRhrQwpvuwCrrA94ggYkbzCg6MGr409g4O1I9cC4y8tgvFykOzFDfmxUPm6GDhqlYQXz4TDAELoYJMMn6itYmETip8ev30RyBQqoVk4JsPrH2mIkIDmqhbnGAJEPPqGRgcjjk0F7GyeN%2BHbSxO0x7RPBNLs1ab6zA7CyQVXlKtd8KpoKXuY%2FH5G4ZmgPfYI%2BInrr9q4tIOiHH6hNy3jZlbZ%2Be7lOpyignjgfv4%2Ftm8Bl9dxSDIPcc3FFWAfoxyBD3FQSmY8UBfu2IQ5mfsyRxgohMyZgiObkc6xLudX%2BEuLdzIKu17svkhkBT1iBDBnxTIgOJ5kyqOIiXACHqk8Z2vzynFcd0rfmsmmSxhDAMfvZyVp0aXsR%2FGnTf7XqNNYZzrr5NssgJqS%2FDqaVX4yqByxttHLYMc%2FJ07iqHdiK%2FSFAn2FIqtNMzZo4ZTabcb%2F6tWLthNhYOfpC7bpjMdEaqbqCUkl7KFhcVewsxD1PFOFrJGeGJ2THzEaQfzcrJOTs1pXBU2PI8gs0w5b681ox0UApEb9HR9FtDch5pfI0WfjwoH1jwGvhVIaipDwwaydj7zrd3dw7IHftpAe0AncVToAIPGNjlrBIJM%2FtHD9VPeXm5Is7y7z6Beg%2FOdgb68%2BsLN3pDAUCTwwpJCY7NTUGBAdCzN%2BLFMKr7nNkGOpYBZeHQFDkIU6NcgMkcV8daK0x%2FooNTmX2Cm2LIRzmm6SFz5%2BMAGd4h2faxTp45tQpxopjkGpVjo3SrW1c78%2Bfz4QvEN9nJijVZi6XtGeIAGtuszcFSIYEdnNRkVyHEjnT%2F2uAgQux55FTkFCmWk6hQcPNkcQ23QcdVA1ib2DTQC25pBsgnwNd5P8S4j%2BHZ%2Brbl3cGHiwtV&X-Amz-Signature=9159a295a48d3db410fa3190dbb43b86489d3873516e730d85c90e9eb87bf31d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f63aa8562b7c60a2&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W4PG5QLE%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024856Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECsaCXVzLXdlc3QtMiJHMEUCIClG%2F%2B2Pnf76rpMEFuWIiqub6P6e2egy9eY4iGw78JDXAiEArJ7rUAGNpP33HZxy2ZmG202tO7k%2BUZ%2BYdxbJsT8BWAgqlwQI8%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPr5nbNxRhrQwpvuwCrrA94ggYkbzCg6MGr409g4O1I9cC4y8tgvFykOzFDfmxUPm6GDhqlYQXz4TDAELoYJMMn6itYmETip8ev30RyBQqoVk4JsPrH2mIkIDmqhbnGAJEPPqGRgcjjk0F7GyeN%2BHbSxO0x7RPBNLs1ab6zA7CyQVXlKtd8KpoKXuY%2FH5G4ZmgPfYI%2BInrr9q4tIOiHH6hNy3jZlbZ%2Be7lOpyignjgfv4%2Ftm8Bl9dxSDIPcc3FFWAfoxyBD3FQSmY8UBfu2IQ5mfsyRxgohMyZgiObkc6xLudX%2BEuLdzIKu17svkhkBT1iBDBnxTIgOJ5kyqOIiXACHqk8Z2vzynFcd0rfmsmmSxhDAMfvZyVp0aXsR%2FGnTf7XqNNYZzrr5NssgJqS%2FDqaVX4yqByxttHLYMc%2FJ07iqHdiK%2FSFAn2FIqtNMzZo4ZTabcb%2F6tWLthNhYOfpC7bpjMdEaqbqCUkl7KFhcVewsxD1PFOFrJGeGJ2THzEaQfzcrJOTs1pXBU2PI8gs0w5b681ox0UApEb9HR9FtDch5pfI0WfjwoH1jwGvhVIaipDwwaydj7zrd3dw7IHftpAe0AncVToAIPGNjlrBIJM%2FtHD9VPeXm5Is7y7z6Beg%2FOdgb68%2BsLN3pDAUCTwwpJCY7NTUGBAdCzN%2BLFMKr7nNkGOpYBZeHQFDkIU6NcgMkcV8daK0x%2FooNTmX2Cm2LIRzmm6SFz5%2BMAGd4h2faxTp45tQpxopjkGpVjo3SrW1c78%2Bfz4QvEN9nJijVZi6XtGeIAGtuszcFSIYEdnNRkVyHEjnT%2F2uAgQux55FTkFCmWk6hQcPNkcQ23QcdVA1ib2DTQC25pBsgnwNd5P8S4j%2BHZ%2Brbl3cGHiwtV&X-Amz-Signature=65d27b1b2896bb2a47f9d22d683f6f4b2fc3f41d931309ee6130f223ee49b000&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4ce9eb2ed9bc26d1&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W4PG5QLE%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024856Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECsaCXVzLXdlc3QtMiJHMEUCIClG%2F%2B2Pnf76rpMEFuWIiqub6P6e2egy9eY4iGw78JDXAiEArJ7rUAGNpP33HZxy2ZmG202tO7k%2BUZ%2BYdxbJsT8BWAgqlwQI8%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPr5nbNxRhrQwpvuwCrrA94ggYkbzCg6MGr409g4O1I9cC4y8tgvFykOzFDfmxUPm6GDhqlYQXz4TDAELoYJMMn6itYmETip8ev30RyBQqoVk4JsPrH2mIkIDmqhbnGAJEPPqGRgcjjk0F7GyeN%2BHbSxO0x7RPBNLs1ab6zA7CyQVXlKtd8KpoKXuY%2FH5G4ZmgPfYI%2BInrr9q4tIOiHH6hNy3jZlbZ%2Be7lOpyignjgfv4%2Ftm8Bl9dxSDIPcc3FFWAfoxyBD3FQSmY8UBfu2IQ5mfsyRxgohMyZgiObkc6xLudX%2BEuLdzIKu17svkhkBT1iBDBnxTIgOJ5kyqOIiXACHqk8Z2vzynFcd0rfmsmmSxhDAMfvZyVp0aXsR%2FGnTf7XqNNYZzrr5NssgJqS%2FDqaVX4yqByxttHLYMc%2FJ07iqHdiK%2FSFAn2FIqtNMzZo4ZTabcb%2F6tWLthNhYOfpC7bpjMdEaqbqCUkl7KFhcVewsxD1PFOFrJGeGJ2THzEaQfzcrJOTs1pXBU2PI8gs0w5b681ox0UApEb9HR9FtDch5pfI0WfjwoH1jwGvhVIaipDwwaydj7zrd3dw7IHftpAe0AncVToAIPGNjlrBIJM%2FtHD9VPeXm5Is7y7z6Beg%2FOdgb68%2BsLN3pDAUCTwwpJCY7NTUGBAdCzN%2BLFMKr7nNkGOpYBZeHQFDkIU6NcgMkcV8daK0x%2FooNTmX2Cm2LIRzmm6SFz5%2BMAGd4h2faxTp45tQpxopjkGpVjo3SrW1c78%2Bfz4QvEN9nJijVZi6XtGeIAGtuszcFSIYEdnNRkVyHEjnT%2F2uAgQux55FTkFCmWk6hQcPNkcQ23QcdVA1ib2DTQC25pBsgnwNd5P8S4j%2BHZ%2Brbl3cGHiwtV&X-Amz-Signature=2c26c00b45c3d4e598685fa3ff97f07531adb02286bc75292ee01d2698340035&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=87621810473818ab&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W4PG5QLE%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024856Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECsaCXVzLXdlc3QtMiJHMEUCIClG%2F%2B2Pnf76rpMEFuWIiqub6P6e2egy9eY4iGw78JDXAiEArJ7rUAGNpP33HZxy2ZmG202tO7k%2BUZ%2BYdxbJsT8BWAgqlwQI8%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPr5nbNxRhrQwpvuwCrrA94ggYkbzCg6MGr409g4O1I9cC4y8tgvFykOzFDfmxUPm6GDhqlYQXz4TDAELoYJMMn6itYmETip8ev30RyBQqoVk4JsPrH2mIkIDmqhbnGAJEPPqGRgcjjk0F7GyeN%2BHbSxO0x7RPBNLs1ab6zA7CyQVXlKtd8KpoKXuY%2FH5G4ZmgPfYI%2BInrr9q4tIOiHH6hNy3jZlbZ%2Be7lOpyignjgfv4%2Ftm8Bl9dxSDIPcc3FFWAfoxyBD3FQSmY8UBfu2IQ5mfsyRxgohMyZgiObkc6xLudX%2BEuLdzIKu17svkhkBT1iBDBnxTIgOJ5kyqOIiXACHqk8Z2vzynFcd0rfmsmmSxhDAMfvZyVp0aXsR%2FGnTf7XqNNYZzrr5NssgJqS%2FDqaVX4yqByxttHLYMc%2FJ07iqHdiK%2FSFAn2FIqtNMzZo4ZTabcb%2F6tWLthNhYOfpC7bpjMdEaqbqCUkl7KFhcVewsxD1PFOFrJGeGJ2THzEaQfzcrJOTs1pXBU2PI8gs0w5b681ox0UApEb9HR9FtDch5pfI0WfjwoH1jwGvhVIaipDwwaydj7zrd3dw7IHftpAe0AncVToAIPGNjlrBIJM%2FtHD9VPeXm5Is7y7z6Beg%2FOdgb68%2BsLN3pDAUCTwwpJCY7NTUGBAdCzN%2BLFMKr7nNkGOpYBZeHQFDkIU6NcgMkcV8daK0x%2FooNTmX2Cm2LIRzmm6SFz5%2BMAGd4h2faxTp45tQpxopjkGpVjo3SrW1c78%2Bfz4QvEN9nJijVZi6XtGeIAGtuszcFSIYEdnNRkVyHEjnT%2F2uAgQux55FTkFCmWk6hQcPNkcQ23QcdVA1ib2DTQC25pBsgnwNd5P8S4j%2BHZ%2Brbl3cGHiwtV&X-Amz-Signature=afadc3e69380daabcce5af55212aaeed1ae7927a7ef49bc83605f28851c77551&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e3780c02fde0989c&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W4PG5QLE%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024856Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECsaCXVzLXdlc3QtMiJHMEUCIClG%2F%2B2Pnf76rpMEFuWIiqub6P6e2egy9eY4iGw78JDXAiEArJ7rUAGNpP33HZxy2ZmG202tO7k%2BUZ%2BYdxbJsT8BWAgqlwQI8%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPr5nbNxRhrQwpvuwCrrA94ggYkbzCg6MGr409g4O1I9cC4y8tgvFykOzFDfmxUPm6GDhqlYQXz4TDAELoYJMMn6itYmETip8ev30RyBQqoVk4JsPrH2mIkIDmqhbnGAJEPPqGRgcjjk0F7GyeN%2BHbSxO0x7RPBNLs1ab6zA7CyQVXlKtd8KpoKXuY%2FH5G4ZmgPfYI%2BInrr9q4tIOiHH6hNy3jZlbZ%2Be7lOpyignjgfv4%2Ftm8Bl9dxSDIPcc3FFWAfoxyBD3FQSmY8UBfu2IQ5mfsyRxgohMyZgiObkc6xLudX%2BEuLdzIKu17svkhkBT1iBDBnxTIgOJ5kyqOIiXACHqk8Z2vzynFcd0rfmsmmSxhDAMfvZyVp0aXsR%2FGnTf7XqNNYZzrr5NssgJqS%2FDqaVX4yqByxttHLYMc%2FJ07iqHdiK%2FSFAn2FIqtNMzZo4ZTabcb%2F6tWLthNhYOfpC7bpjMdEaqbqCUkl7KFhcVewsxD1PFOFrJGeGJ2THzEaQfzcrJOTs1pXBU2PI8gs0w5b681ox0UApEb9HR9FtDch5pfI0WfjwoH1jwGvhVIaipDwwaydj7zrd3dw7IHftpAe0AncVToAIPGNjlrBIJM%2FtHD9VPeXm5Is7y7z6Beg%2FOdgb68%2BsLN3pDAUCTwwpJCY7NTUGBAdCzN%2BLFMKr7nNkGOpYBZeHQFDkIU6NcgMkcV8daK0x%2FooNTmX2Cm2LIRzmm6SFz5%2BMAGd4h2faxTp45tQpxopjkGpVjo3SrW1c78%2Bfz4QvEN9nJijVZi6XtGeIAGtuszcFSIYEdnNRkVyHEjnT%2F2uAgQux55FTkFCmWk6hQcPNkcQ23QcdVA1ib2DTQC25pBsgnwNd5P8S4j%2BHZ%2Brbl3cGHiwtV&X-Amz-Signature=72776801891f8828fee2749514f8e0faac76c1144f330b94287614d089e3a406&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=673d6c9252bd6e05&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W4PG5QLE%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024856Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECsaCXVzLXdlc3QtMiJHMEUCIClG%2F%2B2Pnf76rpMEFuWIiqub6P6e2egy9eY4iGw78JDXAiEArJ7rUAGNpP33HZxy2ZmG202tO7k%2BUZ%2BYdxbJsT8BWAgqlwQI8%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPr5nbNxRhrQwpvuwCrrA94ggYkbzCg6MGr409g4O1I9cC4y8tgvFykOzFDfmxUPm6GDhqlYQXz4TDAELoYJMMn6itYmETip8ev30RyBQqoVk4JsPrH2mIkIDmqhbnGAJEPPqGRgcjjk0F7GyeN%2BHbSxO0x7RPBNLs1ab6zA7CyQVXlKtd8KpoKXuY%2FH5G4ZmgPfYI%2BInrr9q4tIOiHH6hNy3jZlbZ%2Be7lOpyignjgfv4%2Ftm8Bl9dxSDIPcc3FFWAfoxyBD3FQSmY8UBfu2IQ5mfsyRxgohMyZgiObkc6xLudX%2BEuLdzIKu17svkhkBT1iBDBnxTIgOJ5kyqOIiXACHqk8Z2vzynFcd0rfmsmmSxhDAMfvZyVp0aXsR%2FGnTf7XqNNYZzrr5NssgJqS%2FDqaVX4yqByxttHLYMc%2FJ07iqHdiK%2FSFAn2FIqtNMzZo4ZTabcb%2F6tWLthNhYOfpC7bpjMdEaqbqCUkl7KFhcVewsxD1PFOFrJGeGJ2THzEaQfzcrJOTs1pXBU2PI8gs0w5b681ox0UApEb9HR9FtDch5pfI0WfjwoH1jwGvhVIaipDwwaydj7zrd3dw7IHftpAe0AncVToAIPGNjlrBIJM%2FtHD9VPeXm5Is7y7z6Beg%2FOdgb68%2BsLN3pDAUCTwwpJCY7NTUGBAdCzN%2BLFMKr7nNkGOpYBZeHQFDkIU6NcgMkcV8daK0x%2FooNTmX2Cm2LIRzmm6SFz5%2BMAGd4h2faxTp45tQpxopjkGpVjo3SrW1c78%2Bfz4QvEN9nJijVZi6XtGeIAGtuszcFSIYEdnNRkVyHEjnT%2F2uAgQux55FTkFCmWk6hQcPNkcQ23QcdVA1ib2DTQC25pBsgnwNd5P8S4j%2BHZ%2Brbl3cGHiwtV&X-Amz-Signature=2feba1dc15ca5046d31035a2d454eaf6b510410c934f50907c338b9373d7ea48&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f444f9fdb48bfe00&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W4PG5QLE%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024856Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECsaCXVzLXdlc3QtMiJHMEUCIClG%2F%2B2Pnf76rpMEFuWIiqub6P6e2egy9eY4iGw78JDXAiEArJ7rUAGNpP33HZxy2ZmG202tO7k%2BUZ%2BYdxbJsT8BWAgqlwQI8%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPr5nbNxRhrQwpvuwCrrA94ggYkbzCg6MGr409g4O1I9cC4y8tgvFykOzFDfmxUPm6GDhqlYQXz4TDAELoYJMMn6itYmETip8ev30RyBQqoVk4JsPrH2mIkIDmqhbnGAJEPPqGRgcjjk0F7GyeN%2BHbSxO0x7RPBNLs1ab6zA7CyQVXlKtd8KpoKXuY%2FH5G4ZmgPfYI%2BInrr9q4tIOiHH6hNy3jZlbZ%2Be7lOpyignjgfv4%2Ftm8Bl9dxSDIPcc3FFWAfoxyBD3FQSmY8UBfu2IQ5mfsyRxgohMyZgiObkc6xLudX%2BEuLdzIKu17svkhkBT1iBDBnxTIgOJ5kyqOIiXACHqk8Z2vzynFcd0rfmsmmSxhDAMfvZyVp0aXsR%2FGnTf7XqNNYZzrr5NssgJqS%2FDqaVX4yqByxttHLYMc%2FJ07iqHdiK%2FSFAn2FIqtNMzZo4ZTabcb%2F6tWLthNhYOfpC7bpjMdEaqbqCUkl7KFhcVewsxD1PFOFrJGeGJ2THzEaQfzcrJOTs1pXBU2PI8gs0w5b681ox0UApEb9HR9FtDch5pfI0WfjwoH1jwGvhVIaipDwwaydj7zrd3dw7IHftpAe0AncVToAIPGNjlrBIJM%2FtHD9VPeXm5Is7y7z6Beg%2FOdgb68%2BsLN3pDAUCTwwpJCY7NTUGBAdCzN%2BLFMKr7nNkGOpYBZeHQFDkIU6NcgMkcV8daK0x%2FooNTmX2Cm2LIRzmm6SFz5%2BMAGd4h2faxTp45tQpxopjkGpVjo3SrW1c78%2Bfz4QvEN9nJijVZi6XtGeIAGtuszcFSIYEdnNRkVyHEjnT%2F2uAgQux55FTkFCmWk6hQcPNkcQ23QcdVA1ib2DTQC25pBsgnwNd5P8S4j%2BHZ%2Brbl3cGHiwtV&X-Amz-Signature=81378e787df5fb84a27405d685f24825d06dc6c3bf7b94711e9b97e49f2c003c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=eb046960465c44e8&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466W4PG5QLE%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T024856Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECsaCXVzLXdlc3QtMiJHMEUCIClG%2F%2B2Pnf76rpMEFuWIiqub6P6e2egy9eY4iGw78JDXAiEArJ7rUAGNpP33HZxy2ZmG202tO7k%2BUZ%2BYdxbJsT8BWAgqlwQI8%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDPr5nbNxRhrQwpvuwCrrA94ggYkbzCg6MGr409g4O1I9cC4y8tgvFykOzFDfmxUPm6GDhqlYQXz4TDAELoYJMMn6itYmETip8ev30RyBQqoVk4JsPrH2mIkIDmqhbnGAJEPPqGRgcjjk0F7GyeN%2BHbSxO0x7RPBNLs1ab6zA7CyQVXlKtd8KpoKXuY%2FH5G4ZmgPfYI%2BInrr9q4tIOiHH6hNy3jZlbZ%2Be7lOpyignjgfv4%2Ftm8Bl9dxSDIPcc3FFWAfoxyBD3FQSmY8UBfu2IQ5mfsyRxgohMyZgiObkc6xLudX%2BEuLdzIKu17svkhkBT1iBDBnxTIgOJ5kyqOIiXACHqk8Z2vzynFcd0rfmsmmSxhDAMfvZyVp0aXsR%2FGnTf7XqNNYZzrr5NssgJqS%2FDqaVX4yqByxttHLYMc%2FJ07iqHdiK%2FSFAn2FIqtNMzZo4ZTabcb%2F6tWLthNhYOfpC7bpjMdEaqbqCUkl7KFhcVewsxD1PFOFrJGeGJ2THzEaQfzcrJOTs1pXBU2PI8gs0w5b681ox0UApEb9HR9FtDch5pfI0WfjwoH1jwGvhVIaipDwwaydj7zrd3dw7IHftpAe0AncVToAIPGNjlrBIJM%2FtHD9VPeXm5Is7y7z6Beg%2FOdgb68%2BsLN3pDAUCTwwpJCY7NTUGBAdCzN%2BLFMKr7nNkGOpYBZeHQFDkIU6NcgMkcV8daK0x%2FooNTmX2Cm2LIRzmm6SFz5%2BMAGd4h2faxTp45tQpxopjkGpVjo3SrW1c78%2Bfz4QvEN9nJijVZi6XtGeIAGtuszcFSIYEdnNRkVyHEjnT%2F2uAgQux55FTkFCmWk6hQcPNkcQ23QcdVA1ib2DTQC25pBsgnwNd5P8S4j%2BHZ%2Brbl3cGHiwtV&X-Amz-Signature=b06d3a63195a862b19f44135e035288251bf2c1ee47a8417412d367c9a62144c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b38c4be2b3cefe3f&x-notion-source=api)
