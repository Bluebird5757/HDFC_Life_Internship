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
fetched_at: '2026-12-16T10:33:55.693Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46626E266SF%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T103351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHeOty9uIwiQ6sIRlCheS6IcyyPPYnZ4fTvCAw1IUKb0AiByD9pJKIniK89SFrJpEc0A%2FvMKhOnrvUWfEurUp4RRBCqIBAib%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMUahHP%2BmpRYk%2BeMlKKtwDL60JBo%2FAEZjmllOLFoaASzoDvEMmTGkH6ojhsX27jkYancbBoLhesfUFyZSUP1I%2FUJcYZEqJEU5E1r94%2FSyRDvlUIkch3%2BeyV%2Fzfk6OjR4S4s8RUrU%2F2P8ZerHnWuXTEplNoE0N6i2bqPEifZIQyF6iR7GMf1Kh6623MqUERGUWb51owwCA%2FxDUHDGscOkCEn89%2BgMrNWXix6sRKdUS2teQu8OgRrIRDYCQZ1%2B3LzijujI1Cf8vxhUEoJ5WP62lxaEAiClA2LzAAilpIHSGCbaaQttxsk%2BcfsMEfSUEAsL5I1XhyTd%2BSQByH47yfM2RRoqPwjOPrTNFTidhbiLiLHs3QpVGC1kpkbkAG3F8qmqIdDy%2BcNQHyIwWxvccrpawRY8KOsY9Zq22bcSJbFJY69E5rXgy6pePL9uPbGdO237uS9YA8Bazgqoc%2BWSjviV08KTKJLwWUjmwpeSRYNpZQWDJNm%2BQBhxsFysIiaxxe7OuhUd6oJatmVLuYpYtkMpxD67EFSZq88Erdp5v4hbJepfGzLL3bKfcPyMoQd%2Boj%2BsPZwl%2F%2B2aPz7MpPthG4vCbE9FH4%2BYJl16lo%2BoaDwtsmOHvS45UpIC1ecZHv91cKDZXO4uzNiYAg%2Bs8YHugw0MaJ2QY6pgG88GmbkPvsiQA6j%2F6pfF3kaB2KYYvLowMaWF0s5iO9VauR8eGhK4ujd%2BgY2F7mIE3NtrwYdiFOKmI3y17bip4S0PjG7%2FAOHiY4mb8WPtRiZNOYS6QEdl0vXaZMecRof0WcHUhSJd19yl%2F5dmsXwnCdn5SXkdn8Vlg7QqsgTrhxuWi8WUXB4m8TFlRfNZenwjyDX8KkvDPyLYnhiRMrYvPDXIi%2BJhGw&X-Amz-Signature=acb8e467762d59675a0f269f1968a630edd94fa3e3f2ad4a81e84e072d8ce4c5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=37f1f9cf903c7898&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46626E266SF%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T103351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHeOty9uIwiQ6sIRlCheS6IcyyPPYnZ4fTvCAw1IUKb0AiByD9pJKIniK89SFrJpEc0A%2FvMKhOnrvUWfEurUp4RRBCqIBAib%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMUahHP%2BmpRYk%2BeMlKKtwDL60JBo%2FAEZjmllOLFoaASzoDvEMmTGkH6ojhsX27jkYancbBoLhesfUFyZSUP1I%2FUJcYZEqJEU5E1r94%2FSyRDvlUIkch3%2BeyV%2Fzfk6OjR4S4s8RUrU%2F2P8ZerHnWuXTEplNoE0N6i2bqPEifZIQyF6iR7GMf1Kh6623MqUERGUWb51owwCA%2FxDUHDGscOkCEn89%2BgMrNWXix6sRKdUS2teQu8OgRrIRDYCQZ1%2B3LzijujI1Cf8vxhUEoJ5WP62lxaEAiClA2LzAAilpIHSGCbaaQttxsk%2BcfsMEfSUEAsL5I1XhyTd%2BSQByH47yfM2RRoqPwjOPrTNFTidhbiLiLHs3QpVGC1kpkbkAG3F8qmqIdDy%2BcNQHyIwWxvccrpawRY8KOsY9Zq22bcSJbFJY69E5rXgy6pePL9uPbGdO237uS9YA8Bazgqoc%2BWSjviV08KTKJLwWUjmwpeSRYNpZQWDJNm%2BQBhxsFysIiaxxe7OuhUd6oJatmVLuYpYtkMpxD67EFSZq88Erdp5v4hbJepfGzLL3bKfcPyMoQd%2Boj%2BsPZwl%2F%2B2aPz7MpPthG4vCbE9FH4%2BYJl16lo%2BoaDwtsmOHvS45UpIC1ecZHv91cKDZXO4uzNiYAg%2Bs8YHugw0MaJ2QY6pgG88GmbkPvsiQA6j%2F6pfF3kaB2KYYvLowMaWF0s5iO9VauR8eGhK4ujd%2BgY2F7mIE3NtrwYdiFOKmI3y17bip4S0PjG7%2FAOHiY4mb8WPtRiZNOYS6QEdl0vXaZMecRof0WcHUhSJd19yl%2F5dmsXwnCdn5SXkdn8Vlg7QqsgTrhxuWi8WUXB4m8TFlRfNZenwjyDX8KkvDPyLYnhiRMrYvPDXIi%2BJhGw&X-Amz-Signature=047c51203b82dbead1444ec6b70aaf24e1e000d914b4ab323094d55ad7229724&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9216e0d9ccf8c98a&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46626E266SF%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T103351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHeOty9uIwiQ6sIRlCheS6IcyyPPYnZ4fTvCAw1IUKb0AiByD9pJKIniK89SFrJpEc0A%2FvMKhOnrvUWfEurUp4RRBCqIBAib%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMUahHP%2BmpRYk%2BeMlKKtwDL60JBo%2FAEZjmllOLFoaASzoDvEMmTGkH6ojhsX27jkYancbBoLhesfUFyZSUP1I%2FUJcYZEqJEU5E1r94%2FSyRDvlUIkch3%2BeyV%2Fzfk6OjR4S4s8RUrU%2F2P8ZerHnWuXTEplNoE0N6i2bqPEifZIQyF6iR7GMf1Kh6623MqUERGUWb51owwCA%2FxDUHDGscOkCEn89%2BgMrNWXix6sRKdUS2teQu8OgRrIRDYCQZ1%2B3LzijujI1Cf8vxhUEoJ5WP62lxaEAiClA2LzAAilpIHSGCbaaQttxsk%2BcfsMEfSUEAsL5I1XhyTd%2BSQByH47yfM2RRoqPwjOPrTNFTidhbiLiLHs3QpVGC1kpkbkAG3F8qmqIdDy%2BcNQHyIwWxvccrpawRY8KOsY9Zq22bcSJbFJY69E5rXgy6pePL9uPbGdO237uS9YA8Bazgqoc%2BWSjviV08KTKJLwWUjmwpeSRYNpZQWDJNm%2BQBhxsFysIiaxxe7OuhUd6oJatmVLuYpYtkMpxD67EFSZq88Erdp5v4hbJepfGzLL3bKfcPyMoQd%2Boj%2BsPZwl%2F%2B2aPz7MpPthG4vCbE9FH4%2BYJl16lo%2BoaDwtsmOHvS45UpIC1ecZHv91cKDZXO4uzNiYAg%2Bs8YHugw0MaJ2QY6pgG88GmbkPvsiQA6j%2F6pfF3kaB2KYYvLowMaWF0s5iO9VauR8eGhK4ujd%2BgY2F7mIE3NtrwYdiFOKmI3y17bip4S0PjG7%2FAOHiY4mb8WPtRiZNOYS6QEdl0vXaZMecRof0WcHUhSJd19yl%2F5dmsXwnCdn5SXkdn8Vlg7QqsgTrhxuWi8WUXB4m8TFlRfNZenwjyDX8KkvDPyLYnhiRMrYvPDXIi%2BJhGw&X-Amz-Signature=245dc2a559c7ca9a5355b155d8b76603165d8465faf182e47de21a88cdfdd50f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=c73041d369510c85&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46626E266SF%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T103351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHeOty9uIwiQ6sIRlCheS6IcyyPPYnZ4fTvCAw1IUKb0AiByD9pJKIniK89SFrJpEc0A%2FvMKhOnrvUWfEurUp4RRBCqIBAib%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMUahHP%2BmpRYk%2BeMlKKtwDL60JBo%2FAEZjmllOLFoaASzoDvEMmTGkH6ojhsX27jkYancbBoLhesfUFyZSUP1I%2FUJcYZEqJEU5E1r94%2FSyRDvlUIkch3%2BeyV%2Fzfk6OjR4S4s8RUrU%2F2P8ZerHnWuXTEplNoE0N6i2bqPEifZIQyF6iR7GMf1Kh6623MqUERGUWb51owwCA%2FxDUHDGscOkCEn89%2BgMrNWXix6sRKdUS2teQu8OgRrIRDYCQZ1%2B3LzijujI1Cf8vxhUEoJ5WP62lxaEAiClA2LzAAilpIHSGCbaaQttxsk%2BcfsMEfSUEAsL5I1XhyTd%2BSQByH47yfM2RRoqPwjOPrTNFTidhbiLiLHs3QpVGC1kpkbkAG3F8qmqIdDy%2BcNQHyIwWxvccrpawRY8KOsY9Zq22bcSJbFJY69E5rXgy6pePL9uPbGdO237uS9YA8Bazgqoc%2BWSjviV08KTKJLwWUjmwpeSRYNpZQWDJNm%2BQBhxsFysIiaxxe7OuhUd6oJatmVLuYpYtkMpxD67EFSZq88Erdp5v4hbJepfGzLL3bKfcPyMoQd%2Boj%2BsPZwl%2F%2B2aPz7MpPthG4vCbE9FH4%2BYJl16lo%2BoaDwtsmOHvS45UpIC1ecZHv91cKDZXO4uzNiYAg%2Bs8YHugw0MaJ2QY6pgG88GmbkPvsiQA6j%2F6pfF3kaB2KYYvLowMaWF0s5iO9VauR8eGhK4ujd%2BgY2F7mIE3NtrwYdiFOKmI3y17bip4S0PjG7%2FAOHiY4mb8WPtRiZNOYS6QEdl0vXaZMecRof0WcHUhSJd19yl%2F5dmsXwnCdn5SXkdn8Vlg7QqsgTrhxuWi8WUXB4m8TFlRfNZenwjyDX8KkvDPyLYnhiRMrYvPDXIi%2BJhGw&X-Amz-Signature=77caa6a544bf7288c9feeebff29280293a01f43eb58c3f18ebc0657721e70de0&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4dea5c41535415cd&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46626E266SF%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T103351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHeOty9uIwiQ6sIRlCheS6IcyyPPYnZ4fTvCAw1IUKb0AiByD9pJKIniK89SFrJpEc0A%2FvMKhOnrvUWfEurUp4RRBCqIBAib%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMUahHP%2BmpRYk%2BeMlKKtwDL60JBo%2FAEZjmllOLFoaASzoDvEMmTGkH6ojhsX27jkYancbBoLhesfUFyZSUP1I%2FUJcYZEqJEU5E1r94%2FSyRDvlUIkch3%2BeyV%2Fzfk6OjR4S4s8RUrU%2F2P8ZerHnWuXTEplNoE0N6i2bqPEifZIQyF6iR7GMf1Kh6623MqUERGUWb51owwCA%2FxDUHDGscOkCEn89%2BgMrNWXix6sRKdUS2teQu8OgRrIRDYCQZ1%2B3LzijujI1Cf8vxhUEoJ5WP62lxaEAiClA2LzAAilpIHSGCbaaQttxsk%2BcfsMEfSUEAsL5I1XhyTd%2BSQByH47yfM2RRoqPwjOPrTNFTidhbiLiLHs3QpVGC1kpkbkAG3F8qmqIdDy%2BcNQHyIwWxvccrpawRY8KOsY9Zq22bcSJbFJY69E5rXgy6pePL9uPbGdO237uS9YA8Bazgqoc%2BWSjviV08KTKJLwWUjmwpeSRYNpZQWDJNm%2BQBhxsFysIiaxxe7OuhUd6oJatmVLuYpYtkMpxD67EFSZq88Erdp5v4hbJepfGzLL3bKfcPyMoQd%2Boj%2BsPZwl%2F%2B2aPz7MpPthG4vCbE9FH4%2BYJl16lo%2BoaDwtsmOHvS45UpIC1ecZHv91cKDZXO4uzNiYAg%2Bs8YHugw0MaJ2QY6pgG88GmbkPvsiQA6j%2F6pfF3kaB2KYYvLowMaWF0s5iO9VauR8eGhK4ujd%2BgY2F7mIE3NtrwYdiFOKmI3y17bip4S0PjG7%2FAOHiY4mb8WPtRiZNOYS6QEdl0vXaZMecRof0WcHUhSJd19yl%2F5dmsXwnCdn5SXkdn8Vlg7QqsgTrhxuWi8WUXB4m8TFlRfNZenwjyDX8KkvDPyLYnhiRMrYvPDXIi%2BJhGw&X-Amz-Signature=f1b68f25092d540236d21e347dacd843c9088b0e2a463300e9787a49486e389d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3e25c3fbe4e7cb05&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46626E266SF%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T103351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHeOty9uIwiQ6sIRlCheS6IcyyPPYnZ4fTvCAw1IUKb0AiByD9pJKIniK89SFrJpEc0A%2FvMKhOnrvUWfEurUp4RRBCqIBAib%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMUahHP%2BmpRYk%2BeMlKKtwDL60JBo%2FAEZjmllOLFoaASzoDvEMmTGkH6ojhsX27jkYancbBoLhesfUFyZSUP1I%2FUJcYZEqJEU5E1r94%2FSyRDvlUIkch3%2BeyV%2Fzfk6OjR4S4s8RUrU%2F2P8ZerHnWuXTEplNoE0N6i2bqPEifZIQyF6iR7GMf1Kh6623MqUERGUWb51owwCA%2FxDUHDGscOkCEn89%2BgMrNWXix6sRKdUS2teQu8OgRrIRDYCQZ1%2B3LzijujI1Cf8vxhUEoJ5WP62lxaEAiClA2LzAAilpIHSGCbaaQttxsk%2BcfsMEfSUEAsL5I1XhyTd%2BSQByH47yfM2RRoqPwjOPrTNFTidhbiLiLHs3QpVGC1kpkbkAG3F8qmqIdDy%2BcNQHyIwWxvccrpawRY8KOsY9Zq22bcSJbFJY69E5rXgy6pePL9uPbGdO237uS9YA8Bazgqoc%2BWSjviV08KTKJLwWUjmwpeSRYNpZQWDJNm%2BQBhxsFysIiaxxe7OuhUd6oJatmVLuYpYtkMpxD67EFSZq88Erdp5v4hbJepfGzLL3bKfcPyMoQd%2Boj%2BsPZwl%2F%2B2aPz7MpPthG4vCbE9FH4%2BYJl16lo%2BoaDwtsmOHvS45UpIC1ecZHv91cKDZXO4uzNiYAg%2Bs8YHugw0MaJ2QY6pgG88GmbkPvsiQA6j%2F6pfF3kaB2KYYvLowMaWF0s5iO9VauR8eGhK4ujd%2BgY2F7mIE3NtrwYdiFOKmI3y17bip4S0PjG7%2FAOHiY4mb8WPtRiZNOYS6QEdl0vXaZMecRof0WcHUhSJd19yl%2F5dmsXwnCdn5SXkdn8Vlg7QqsgTrhxuWi8WUXB4m8TFlRfNZenwjyDX8KkvDPyLYnhiRMrYvPDXIi%2BJhGw&X-Amz-Signature=3d1877231fbb9c9ac5141db219b59d9c1201c5cc10f4583b003ef54a5e1ef7d2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=481a8d56aa142eb0&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46626E266SF%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T103351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHeOty9uIwiQ6sIRlCheS6IcyyPPYnZ4fTvCAw1IUKb0AiByD9pJKIniK89SFrJpEc0A%2FvMKhOnrvUWfEurUp4RRBCqIBAib%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMUahHP%2BmpRYk%2BeMlKKtwDL60JBo%2FAEZjmllOLFoaASzoDvEMmTGkH6ojhsX27jkYancbBoLhesfUFyZSUP1I%2FUJcYZEqJEU5E1r94%2FSyRDvlUIkch3%2BeyV%2Fzfk6OjR4S4s8RUrU%2F2P8ZerHnWuXTEplNoE0N6i2bqPEifZIQyF6iR7GMf1Kh6623MqUERGUWb51owwCA%2FxDUHDGscOkCEn89%2BgMrNWXix6sRKdUS2teQu8OgRrIRDYCQZ1%2B3LzijujI1Cf8vxhUEoJ5WP62lxaEAiClA2LzAAilpIHSGCbaaQttxsk%2BcfsMEfSUEAsL5I1XhyTd%2BSQByH47yfM2RRoqPwjOPrTNFTidhbiLiLHs3QpVGC1kpkbkAG3F8qmqIdDy%2BcNQHyIwWxvccrpawRY8KOsY9Zq22bcSJbFJY69E5rXgy6pePL9uPbGdO237uS9YA8Bazgqoc%2BWSjviV08KTKJLwWUjmwpeSRYNpZQWDJNm%2BQBhxsFysIiaxxe7OuhUd6oJatmVLuYpYtkMpxD67EFSZq88Erdp5v4hbJepfGzLL3bKfcPyMoQd%2Boj%2BsPZwl%2F%2B2aPz7MpPthG4vCbE9FH4%2BYJl16lo%2BoaDwtsmOHvS45UpIC1ecZHv91cKDZXO4uzNiYAg%2Bs8YHugw0MaJ2QY6pgG88GmbkPvsiQA6j%2F6pfF3kaB2KYYvLowMaWF0s5iO9VauR8eGhK4ujd%2BgY2F7mIE3NtrwYdiFOKmI3y17bip4S0PjG7%2FAOHiY4mb8WPtRiZNOYS6QEdl0vXaZMecRof0WcHUhSJd19yl%2F5dmsXwnCdn5SXkdn8Vlg7QqsgTrhxuWi8WUXB4m8TFlRfNZenwjyDX8KkvDPyLYnhiRMrYvPDXIi%2BJhGw&X-Amz-Signature=8aaff6db1750828f7f961e2a4026cdfb5ec0265dcc47968c42dc79bcc4930f69&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5af1d88fe332eac9&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46626E266SF%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T103351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHeOty9uIwiQ6sIRlCheS6IcyyPPYnZ4fTvCAw1IUKb0AiByD9pJKIniK89SFrJpEc0A%2FvMKhOnrvUWfEurUp4RRBCqIBAib%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMUahHP%2BmpRYk%2BeMlKKtwDL60JBo%2FAEZjmllOLFoaASzoDvEMmTGkH6ojhsX27jkYancbBoLhesfUFyZSUP1I%2FUJcYZEqJEU5E1r94%2FSyRDvlUIkch3%2BeyV%2Fzfk6OjR4S4s8RUrU%2F2P8ZerHnWuXTEplNoE0N6i2bqPEifZIQyF6iR7GMf1Kh6623MqUERGUWb51owwCA%2FxDUHDGscOkCEn89%2BgMrNWXix6sRKdUS2teQu8OgRrIRDYCQZ1%2B3LzijujI1Cf8vxhUEoJ5WP62lxaEAiClA2LzAAilpIHSGCbaaQttxsk%2BcfsMEfSUEAsL5I1XhyTd%2BSQByH47yfM2RRoqPwjOPrTNFTidhbiLiLHs3QpVGC1kpkbkAG3F8qmqIdDy%2BcNQHyIwWxvccrpawRY8KOsY9Zq22bcSJbFJY69E5rXgy6pePL9uPbGdO237uS9YA8Bazgqoc%2BWSjviV08KTKJLwWUjmwpeSRYNpZQWDJNm%2BQBhxsFysIiaxxe7OuhUd6oJatmVLuYpYtkMpxD67EFSZq88Erdp5v4hbJepfGzLL3bKfcPyMoQd%2Boj%2BsPZwl%2F%2B2aPz7MpPthG4vCbE9FH4%2BYJl16lo%2BoaDwtsmOHvS45UpIC1ecZHv91cKDZXO4uzNiYAg%2Bs8YHugw0MaJ2QY6pgG88GmbkPvsiQA6j%2F6pfF3kaB2KYYvLowMaWF0s5iO9VauR8eGhK4ujd%2BgY2F7mIE3NtrwYdiFOKmI3y17bip4S0PjG7%2FAOHiY4mb8WPtRiZNOYS6QEdl0vXaZMecRof0WcHUhSJd19yl%2F5dmsXwnCdn5SXkdn8Vlg7QqsgTrhxuWi8WUXB4m8TFlRfNZenwjyDX8KkvDPyLYnhiRMrYvPDXIi%2BJhGw&X-Amz-Signature=568961dfbbc7984286448b948450e18e52714064a51a757907623b65be373550&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=789588e6a1353fe8&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46626E266SF%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T103351Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjENL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIHeOty9uIwiQ6sIRlCheS6IcyyPPYnZ4fTvCAw1IUKb0AiByD9pJKIniK89SFrJpEc0A%2FvMKhOnrvUWfEurUp4RRBCqIBAib%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMUahHP%2BmpRYk%2BeMlKKtwDL60JBo%2FAEZjmllOLFoaASzoDvEMmTGkH6ojhsX27jkYancbBoLhesfUFyZSUP1I%2FUJcYZEqJEU5E1r94%2FSyRDvlUIkch3%2BeyV%2Fzfk6OjR4S4s8RUrU%2F2P8ZerHnWuXTEplNoE0N6i2bqPEifZIQyF6iR7GMf1Kh6623MqUERGUWb51owwCA%2FxDUHDGscOkCEn89%2BgMrNWXix6sRKdUS2teQu8OgRrIRDYCQZ1%2B3LzijujI1Cf8vxhUEoJ5WP62lxaEAiClA2LzAAilpIHSGCbaaQttxsk%2BcfsMEfSUEAsL5I1XhyTd%2BSQByH47yfM2RRoqPwjOPrTNFTidhbiLiLHs3QpVGC1kpkbkAG3F8qmqIdDy%2BcNQHyIwWxvccrpawRY8KOsY9Zq22bcSJbFJY69E5rXgy6pePL9uPbGdO237uS9YA8Bazgqoc%2BWSjviV08KTKJLwWUjmwpeSRYNpZQWDJNm%2BQBhxsFysIiaxxe7OuhUd6oJatmVLuYpYtkMpxD67EFSZq88Erdp5v4hbJepfGzLL3bKfcPyMoQd%2Boj%2BsPZwl%2F%2B2aPz7MpPthG4vCbE9FH4%2BYJl16lo%2BoaDwtsmOHvS45UpIC1ecZHv91cKDZXO4uzNiYAg%2Bs8YHugw0MaJ2QY6pgG88GmbkPvsiQA6j%2F6pfF3kaB2KYYvLowMaWF0s5iO9VauR8eGhK4ujd%2BgY2F7mIE3NtrwYdiFOKmI3y17bip4S0PjG7%2FAOHiY4mb8WPtRiZNOYS6QEdl0vXaZMecRof0WcHUhSJd19yl%2F5dmsXwnCdn5SXkdn8Vlg7QqsgTrhxuWi8WUXB4m8TFlRfNZenwjyDX8KkvDPyLYnhiRMrYvPDXIi%2BJhGw&X-Amz-Signature=36e1a1b0e8107e14b1e6f5135eb9fb7148bf8c729400659a8811ee6612c3db45&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=acad4169b3e0b254&x-notion-source=api)
