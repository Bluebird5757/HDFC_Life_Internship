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
fetched_at: '2026-12-15T17:36:10.432Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664V5DUGIU%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173603Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAlQUid5q4IY6dr6gog53wKC8VjJ%2FzJS1i7lMDnFF2teAiEAi126n2Jj96qhRt%2FbQ4EZmGbMuu4NOyHgIUpZvihHj6gqiAQIif%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLHgnowjMhfGen79ayrcA4JuJ2MJHzjNohvtIYEbfmq6IuprYnupZgdeDdORFpuBx2deq1Vaqe4CG6yMtOGwkLElsw4wQNiTkBdCFp0S%2BQY0rPHxtHsygScpqWVIp8OadrXkSrvvOSRw4skIP2hnli2D%2F1dWFrR%2FoE9gYTcRttKEhKRnn1Qw1xa7muLkpTiztui3SkCX59rxpRdWoAsM6l9ZcWy%2FjErKtjcoX%2BDXAed8JuGmCwyHpa5RKy3zqal5%2BNfneCbsO0MiABJsvKKZ8keV2IsB%2BXOKVuimUnoWWo3KO4BlIViL7o2KTqriqCHTqVsXsz5r0%2BejXFnVSDE%2BXRLARtyq9%2FqfMqzhcT5DvHGfVtzv5JzIjvqydSmaQ7WdDoHYPa02Ov6RTm65oUv59briKF4CTTN4n%2B7SVZfzUIc9ypwoPwiyYQm4M7pbOwnQz8YISF4HuQd7FluzVzBVY59yNAY2GFE0CWzD1yRCVDWTQbO3ZeDVI%2BWHjBwIQNzzMcjJ5%2FWJqJq%2FvMdodWzkjQs3tZTDpDFyPX9CtkN5GkzXAHUHGn7JARIdkoJYFSJr%2FwaWD4ivNu2zxQihWyhIXvJkyyYTZAI69Yb8Gp%2BpiYBQ5bg4n1GfV6eKi8sYRLRBvfITo7FsTAD6%2BfdNMKTkhdkGOqUBiABkFMztVo8aiKbsO9fJAo1qHOyZdfYceswmEgM9mnAmAB2ZMOIbUefKaWCgNwCjF%2BYMEeVE2sICe5U9GY8uCBPxPcMW0w0bd3f4JsMYZB1Uf7R0UsZAc0kdp%2FODcAOErjq1n%2F7NQkyWgidbbuWkuYNMgEKpudrsPxAGwhL2pwfMl9W2cyWQhVQqq4RrbUXkV7FXJ9fH1ZK2lPvZ0TaLLo7nPH7W&X-Amz-Signature=dd6c32a0a7157c46c334ef1fc36ae359e2263ad80a90077f1fbb451b80f49f1c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1a2b9ab3a76666bd&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664V5DUGIU%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173603Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAlQUid5q4IY6dr6gog53wKC8VjJ%2FzJS1i7lMDnFF2teAiEAi126n2Jj96qhRt%2FbQ4EZmGbMuu4NOyHgIUpZvihHj6gqiAQIif%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLHgnowjMhfGen79ayrcA4JuJ2MJHzjNohvtIYEbfmq6IuprYnupZgdeDdORFpuBx2deq1Vaqe4CG6yMtOGwkLElsw4wQNiTkBdCFp0S%2BQY0rPHxtHsygScpqWVIp8OadrXkSrvvOSRw4skIP2hnli2D%2F1dWFrR%2FoE9gYTcRttKEhKRnn1Qw1xa7muLkpTiztui3SkCX59rxpRdWoAsM6l9ZcWy%2FjErKtjcoX%2BDXAed8JuGmCwyHpa5RKy3zqal5%2BNfneCbsO0MiABJsvKKZ8keV2IsB%2BXOKVuimUnoWWo3KO4BlIViL7o2KTqriqCHTqVsXsz5r0%2BejXFnVSDE%2BXRLARtyq9%2FqfMqzhcT5DvHGfVtzv5JzIjvqydSmaQ7WdDoHYPa02Ov6RTm65oUv59briKF4CTTN4n%2B7SVZfzUIc9ypwoPwiyYQm4M7pbOwnQz8YISF4HuQd7FluzVzBVY59yNAY2GFE0CWzD1yRCVDWTQbO3ZeDVI%2BWHjBwIQNzzMcjJ5%2FWJqJq%2FvMdodWzkjQs3tZTDpDFyPX9CtkN5GkzXAHUHGn7JARIdkoJYFSJr%2FwaWD4ivNu2zxQihWyhIXvJkyyYTZAI69Yb8Gp%2BpiYBQ5bg4n1GfV6eKi8sYRLRBvfITo7FsTAD6%2BfdNMKTkhdkGOqUBiABkFMztVo8aiKbsO9fJAo1qHOyZdfYceswmEgM9mnAmAB2ZMOIbUefKaWCgNwCjF%2BYMEeVE2sICe5U9GY8uCBPxPcMW0w0bd3f4JsMYZB1Uf7R0UsZAc0kdp%2FODcAOErjq1n%2F7NQkyWgidbbuWkuYNMgEKpudrsPxAGwhL2pwfMl9W2cyWQhVQqq4RrbUXkV7FXJ9fH1ZK2lPvZ0TaLLo7nPH7W&X-Amz-Signature=b4aae84a21a805f8cf7cdd6ee1235eaa10b9dca02080345c49462d66a82791a6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4bf77f25cf047dc3&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664V5DUGIU%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173603Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAlQUid5q4IY6dr6gog53wKC8VjJ%2FzJS1i7lMDnFF2teAiEAi126n2Jj96qhRt%2FbQ4EZmGbMuu4NOyHgIUpZvihHj6gqiAQIif%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLHgnowjMhfGen79ayrcA4JuJ2MJHzjNohvtIYEbfmq6IuprYnupZgdeDdORFpuBx2deq1Vaqe4CG6yMtOGwkLElsw4wQNiTkBdCFp0S%2BQY0rPHxtHsygScpqWVIp8OadrXkSrvvOSRw4skIP2hnli2D%2F1dWFrR%2FoE9gYTcRttKEhKRnn1Qw1xa7muLkpTiztui3SkCX59rxpRdWoAsM6l9ZcWy%2FjErKtjcoX%2BDXAed8JuGmCwyHpa5RKy3zqal5%2BNfneCbsO0MiABJsvKKZ8keV2IsB%2BXOKVuimUnoWWo3KO4BlIViL7o2KTqriqCHTqVsXsz5r0%2BejXFnVSDE%2BXRLARtyq9%2FqfMqzhcT5DvHGfVtzv5JzIjvqydSmaQ7WdDoHYPa02Ov6RTm65oUv59briKF4CTTN4n%2B7SVZfzUIc9ypwoPwiyYQm4M7pbOwnQz8YISF4HuQd7FluzVzBVY59yNAY2GFE0CWzD1yRCVDWTQbO3ZeDVI%2BWHjBwIQNzzMcjJ5%2FWJqJq%2FvMdodWzkjQs3tZTDpDFyPX9CtkN5GkzXAHUHGn7JARIdkoJYFSJr%2FwaWD4ivNu2zxQihWyhIXvJkyyYTZAI69Yb8Gp%2BpiYBQ5bg4n1GfV6eKi8sYRLRBvfITo7FsTAD6%2BfdNMKTkhdkGOqUBiABkFMztVo8aiKbsO9fJAo1qHOyZdfYceswmEgM9mnAmAB2ZMOIbUefKaWCgNwCjF%2BYMEeVE2sICe5U9GY8uCBPxPcMW0w0bd3f4JsMYZB1Uf7R0UsZAc0kdp%2FODcAOErjq1n%2F7NQkyWgidbbuWkuYNMgEKpudrsPxAGwhL2pwfMl9W2cyWQhVQqq4RrbUXkV7FXJ9fH1ZK2lPvZ0TaLLo7nPH7W&X-Amz-Signature=7daf8ed112c2b5a6a8718ee5d6d4372bb851454fbb0d4a313dff76a85bee3d1f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ab3581eaab01ac43&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664V5DUGIU%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173603Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAlQUid5q4IY6dr6gog53wKC8VjJ%2FzJS1i7lMDnFF2teAiEAi126n2Jj96qhRt%2FbQ4EZmGbMuu4NOyHgIUpZvihHj6gqiAQIif%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLHgnowjMhfGen79ayrcA4JuJ2MJHzjNohvtIYEbfmq6IuprYnupZgdeDdORFpuBx2deq1Vaqe4CG6yMtOGwkLElsw4wQNiTkBdCFp0S%2BQY0rPHxtHsygScpqWVIp8OadrXkSrvvOSRw4skIP2hnli2D%2F1dWFrR%2FoE9gYTcRttKEhKRnn1Qw1xa7muLkpTiztui3SkCX59rxpRdWoAsM6l9ZcWy%2FjErKtjcoX%2BDXAed8JuGmCwyHpa5RKy3zqal5%2BNfneCbsO0MiABJsvKKZ8keV2IsB%2BXOKVuimUnoWWo3KO4BlIViL7o2KTqriqCHTqVsXsz5r0%2BejXFnVSDE%2BXRLARtyq9%2FqfMqzhcT5DvHGfVtzv5JzIjvqydSmaQ7WdDoHYPa02Ov6RTm65oUv59briKF4CTTN4n%2B7SVZfzUIc9ypwoPwiyYQm4M7pbOwnQz8YISF4HuQd7FluzVzBVY59yNAY2GFE0CWzD1yRCVDWTQbO3ZeDVI%2BWHjBwIQNzzMcjJ5%2FWJqJq%2FvMdodWzkjQs3tZTDpDFyPX9CtkN5GkzXAHUHGn7JARIdkoJYFSJr%2FwaWD4ivNu2zxQihWyhIXvJkyyYTZAI69Yb8Gp%2BpiYBQ5bg4n1GfV6eKi8sYRLRBvfITo7FsTAD6%2BfdNMKTkhdkGOqUBiABkFMztVo8aiKbsO9fJAo1qHOyZdfYceswmEgM9mnAmAB2ZMOIbUefKaWCgNwCjF%2BYMEeVE2sICe5U9GY8uCBPxPcMW0w0bd3f4JsMYZB1Uf7R0UsZAc0kdp%2FODcAOErjq1n%2F7NQkyWgidbbuWkuYNMgEKpudrsPxAGwhL2pwfMl9W2cyWQhVQqq4RrbUXkV7FXJ9fH1ZK2lPvZ0TaLLo7nPH7W&X-Amz-Signature=5a050c890429d2bc03ac577adce3b333ad6d3ac6cef62a4391e06d4ff60e327a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ad4ab8d36160327b&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664V5DUGIU%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173603Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAlQUid5q4IY6dr6gog53wKC8VjJ%2FzJS1i7lMDnFF2teAiEAi126n2Jj96qhRt%2FbQ4EZmGbMuu4NOyHgIUpZvihHj6gqiAQIif%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLHgnowjMhfGen79ayrcA4JuJ2MJHzjNohvtIYEbfmq6IuprYnupZgdeDdORFpuBx2deq1Vaqe4CG6yMtOGwkLElsw4wQNiTkBdCFp0S%2BQY0rPHxtHsygScpqWVIp8OadrXkSrvvOSRw4skIP2hnli2D%2F1dWFrR%2FoE9gYTcRttKEhKRnn1Qw1xa7muLkpTiztui3SkCX59rxpRdWoAsM6l9ZcWy%2FjErKtjcoX%2BDXAed8JuGmCwyHpa5RKy3zqal5%2BNfneCbsO0MiABJsvKKZ8keV2IsB%2BXOKVuimUnoWWo3KO4BlIViL7o2KTqriqCHTqVsXsz5r0%2BejXFnVSDE%2BXRLARtyq9%2FqfMqzhcT5DvHGfVtzv5JzIjvqydSmaQ7WdDoHYPa02Ov6RTm65oUv59briKF4CTTN4n%2B7SVZfzUIc9ypwoPwiyYQm4M7pbOwnQz8YISF4HuQd7FluzVzBVY59yNAY2GFE0CWzD1yRCVDWTQbO3ZeDVI%2BWHjBwIQNzzMcjJ5%2FWJqJq%2FvMdodWzkjQs3tZTDpDFyPX9CtkN5GkzXAHUHGn7JARIdkoJYFSJr%2FwaWD4ivNu2zxQihWyhIXvJkyyYTZAI69Yb8Gp%2BpiYBQ5bg4n1GfV6eKi8sYRLRBvfITo7FsTAD6%2BfdNMKTkhdkGOqUBiABkFMztVo8aiKbsO9fJAo1qHOyZdfYceswmEgM9mnAmAB2ZMOIbUefKaWCgNwCjF%2BYMEeVE2sICe5U9GY8uCBPxPcMW0w0bd3f4JsMYZB1Uf7R0UsZAc0kdp%2FODcAOErjq1n%2F7NQkyWgidbbuWkuYNMgEKpudrsPxAGwhL2pwfMl9W2cyWQhVQqq4RrbUXkV7FXJ9fH1ZK2lPvZ0TaLLo7nPH7W&X-Amz-Signature=ab27259d825b8fbbe886e2a8990f3b390b57ca63e5c448d635cdd08cc9c57e15&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9864382029146962&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664V5DUGIU%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173603Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAlQUid5q4IY6dr6gog53wKC8VjJ%2FzJS1i7lMDnFF2teAiEAi126n2Jj96qhRt%2FbQ4EZmGbMuu4NOyHgIUpZvihHj6gqiAQIif%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLHgnowjMhfGen79ayrcA4JuJ2MJHzjNohvtIYEbfmq6IuprYnupZgdeDdORFpuBx2deq1Vaqe4CG6yMtOGwkLElsw4wQNiTkBdCFp0S%2BQY0rPHxtHsygScpqWVIp8OadrXkSrvvOSRw4skIP2hnli2D%2F1dWFrR%2FoE9gYTcRttKEhKRnn1Qw1xa7muLkpTiztui3SkCX59rxpRdWoAsM6l9ZcWy%2FjErKtjcoX%2BDXAed8JuGmCwyHpa5RKy3zqal5%2BNfneCbsO0MiABJsvKKZ8keV2IsB%2BXOKVuimUnoWWo3KO4BlIViL7o2KTqriqCHTqVsXsz5r0%2BejXFnVSDE%2BXRLARtyq9%2FqfMqzhcT5DvHGfVtzv5JzIjvqydSmaQ7WdDoHYPa02Ov6RTm65oUv59briKF4CTTN4n%2B7SVZfzUIc9ypwoPwiyYQm4M7pbOwnQz8YISF4HuQd7FluzVzBVY59yNAY2GFE0CWzD1yRCVDWTQbO3ZeDVI%2BWHjBwIQNzzMcjJ5%2FWJqJq%2FvMdodWzkjQs3tZTDpDFyPX9CtkN5GkzXAHUHGn7JARIdkoJYFSJr%2FwaWD4ivNu2zxQihWyhIXvJkyyYTZAI69Yb8Gp%2BpiYBQ5bg4n1GfV6eKi8sYRLRBvfITo7FsTAD6%2BfdNMKTkhdkGOqUBiABkFMztVo8aiKbsO9fJAo1qHOyZdfYceswmEgM9mnAmAB2ZMOIbUefKaWCgNwCjF%2BYMEeVE2sICe5U9GY8uCBPxPcMW0w0bd3f4JsMYZB1Uf7R0UsZAc0kdp%2FODcAOErjq1n%2F7NQkyWgidbbuWkuYNMgEKpudrsPxAGwhL2pwfMl9W2cyWQhVQqq4RrbUXkV7FXJ9fH1ZK2lPvZ0TaLLo7nPH7W&X-Amz-Signature=969ecf30ab9469f1480d828454f97417d9ed391ec42fae5c6b1be3995ab3b60b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e8439bcbed4fde14&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664V5DUGIU%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173603Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAlQUid5q4IY6dr6gog53wKC8VjJ%2FzJS1i7lMDnFF2teAiEAi126n2Jj96qhRt%2FbQ4EZmGbMuu4NOyHgIUpZvihHj6gqiAQIif%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLHgnowjMhfGen79ayrcA4JuJ2MJHzjNohvtIYEbfmq6IuprYnupZgdeDdORFpuBx2deq1Vaqe4CG6yMtOGwkLElsw4wQNiTkBdCFp0S%2BQY0rPHxtHsygScpqWVIp8OadrXkSrvvOSRw4skIP2hnli2D%2F1dWFrR%2FoE9gYTcRttKEhKRnn1Qw1xa7muLkpTiztui3SkCX59rxpRdWoAsM6l9ZcWy%2FjErKtjcoX%2BDXAed8JuGmCwyHpa5RKy3zqal5%2BNfneCbsO0MiABJsvKKZ8keV2IsB%2BXOKVuimUnoWWo3KO4BlIViL7o2KTqriqCHTqVsXsz5r0%2BejXFnVSDE%2BXRLARtyq9%2FqfMqzhcT5DvHGfVtzv5JzIjvqydSmaQ7WdDoHYPa02Ov6RTm65oUv59briKF4CTTN4n%2B7SVZfzUIc9ypwoPwiyYQm4M7pbOwnQz8YISF4HuQd7FluzVzBVY59yNAY2GFE0CWzD1yRCVDWTQbO3ZeDVI%2BWHjBwIQNzzMcjJ5%2FWJqJq%2FvMdodWzkjQs3tZTDpDFyPX9CtkN5GkzXAHUHGn7JARIdkoJYFSJr%2FwaWD4ivNu2zxQihWyhIXvJkyyYTZAI69Yb8Gp%2BpiYBQ5bg4n1GfV6eKi8sYRLRBvfITo7FsTAD6%2BfdNMKTkhdkGOqUBiABkFMztVo8aiKbsO9fJAo1qHOyZdfYceswmEgM9mnAmAB2ZMOIbUefKaWCgNwCjF%2BYMEeVE2sICe5U9GY8uCBPxPcMW0w0bd3f4JsMYZB1Uf7R0UsZAc0kdp%2FODcAOErjq1n%2F7NQkyWgidbbuWkuYNMgEKpudrsPxAGwhL2pwfMl9W2cyWQhVQqq4RrbUXkV7FXJ9fH1ZK2lPvZ0TaLLo7nPH7W&X-Amz-Signature=1cae268a81321c93facc7beeab3449a8db5369d1c7a128705705662024861747&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=017c7cacc867e5d0&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664V5DUGIU%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173603Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAlQUid5q4IY6dr6gog53wKC8VjJ%2FzJS1i7lMDnFF2teAiEAi126n2Jj96qhRt%2FbQ4EZmGbMuu4NOyHgIUpZvihHj6gqiAQIif%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLHgnowjMhfGen79ayrcA4JuJ2MJHzjNohvtIYEbfmq6IuprYnupZgdeDdORFpuBx2deq1Vaqe4CG6yMtOGwkLElsw4wQNiTkBdCFp0S%2BQY0rPHxtHsygScpqWVIp8OadrXkSrvvOSRw4skIP2hnli2D%2F1dWFrR%2FoE9gYTcRttKEhKRnn1Qw1xa7muLkpTiztui3SkCX59rxpRdWoAsM6l9ZcWy%2FjErKtjcoX%2BDXAed8JuGmCwyHpa5RKy3zqal5%2BNfneCbsO0MiABJsvKKZ8keV2IsB%2BXOKVuimUnoWWo3KO4BlIViL7o2KTqriqCHTqVsXsz5r0%2BejXFnVSDE%2BXRLARtyq9%2FqfMqzhcT5DvHGfVtzv5JzIjvqydSmaQ7WdDoHYPa02Ov6RTm65oUv59briKF4CTTN4n%2B7SVZfzUIc9ypwoPwiyYQm4M7pbOwnQz8YISF4HuQd7FluzVzBVY59yNAY2GFE0CWzD1yRCVDWTQbO3ZeDVI%2BWHjBwIQNzzMcjJ5%2FWJqJq%2FvMdodWzkjQs3tZTDpDFyPX9CtkN5GkzXAHUHGn7JARIdkoJYFSJr%2FwaWD4ivNu2zxQihWyhIXvJkyyYTZAI69Yb8Gp%2BpiYBQ5bg4n1GfV6eKi8sYRLRBvfITo7FsTAD6%2BfdNMKTkhdkGOqUBiABkFMztVo8aiKbsO9fJAo1qHOyZdfYceswmEgM9mnAmAB2ZMOIbUefKaWCgNwCjF%2BYMEeVE2sICe5U9GY8uCBPxPcMW0w0bd3f4JsMYZB1Uf7R0UsZAc0kdp%2FODcAOErjq1n%2F7NQkyWgidbbuWkuYNMgEKpudrsPxAGwhL2pwfMl9W2cyWQhVQqq4RrbUXkV7FXJ9fH1ZK2lPvZ0TaLLo7nPH7W&X-Amz-Signature=7d10a3504c7e881d14bfb91a555ea73cec22862db648de4bb590e20a03136312&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2848ed1c8ab7d78f&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664V5DUGIU%2F20261215%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261215T173603Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMH%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIAlQUid5q4IY6dr6gog53wKC8VjJ%2FzJS1i7lMDnFF2teAiEAi126n2Jj96qhRt%2FbQ4EZmGbMuu4NOyHgIUpZvihHj6gqiAQIif%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDLHgnowjMhfGen79ayrcA4JuJ2MJHzjNohvtIYEbfmq6IuprYnupZgdeDdORFpuBx2deq1Vaqe4CG6yMtOGwkLElsw4wQNiTkBdCFp0S%2BQY0rPHxtHsygScpqWVIp8OadrXkSrvvOSRw4skIP2hnli2D%2F1dWFrR%2FoE9gYTcRttKEhKRnn1Qw1xa7muLkpTiztui3SkCX59rxpRdWoAsM6l9ZcWy%2FjErKtjcoX%2BDXAed8JuGmCwyHpa5RKy3zqal5%2BNfneCbsO0MiABJsvKKZ8keV2IsB%2BXOKVuimUnoWWo3KO4BlIViL7o2KTqriqCHTqVsXsz5r0%2BejXFnVSDE%2BXRLARtyq9%2FqfMqzhcT5DvHGfVtzv5JzIjvqydSmaQ7WdDoHYPa02Ov6RTm65oUv59briKF4CTTN4n%2B7SVZfzUIc9ypwoPwiyYQm4M7pbOwnQz8YISF4HuQd7FluzVzBVY59yNAY2GFE0CWzD1yRCVDWTQbO3ZeDVI%2BWHjBwIQNzzMcjJ5%2FWJqJq%2FvMdodWzkjQs3tZTDpDFyPX9CtkN5GkzXAHUHGn7JARIdkoJYFSJr%2FwaWD4ivNu2zxQihWyhIXvJkyyYTZAI69Yb8Gp%2BpiYBQ5bg4n1GfV6eKi8sYRLRBvfITo7FsTAD6%2BfdNMKTkhdkGOqUBiABkFMztVo8aiKbsO9fJAo1qHOyZdfYceswmEgM9mnAmAB2ZMOIbUefKaWCgNwCjF%2BYMEeVE2sICe5U9GY8uCBPxPcMW0w0bd3f4JsMYZB1Uf7R0UsZAc0kdp%2FODcAOErjq1n%2F7NQkyWgidbbuWkuYNMgEKpudrsPxAGwhL2pwfMl9W2cyWQhVQqq4RrbUXkV7FXJ9fH1ZK2lPvZ0TaLLo7nPH7W&X-Amz-Signature=c58b1bdb1b1e3897725fab80fc3e4c0bf9f5527747ad188090bc4312d0b12bd9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=91104c89b65624ff&x-notion-source=api)
