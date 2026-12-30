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
fetched_at: '2026-12-30T04:06:53.071Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RHUZSPSE%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040646Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBYaCXVzLXdlc3QtMiJGMEQCIDaHSfFiXMGPNhczRekZNju21xn78UUpoqZy1cqXrrAiAiAh3eyDto9HYTcqPmx7JNFHHwvDaYq5LX4wAsGkMhWuTCqXBAjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMRy7MmXKVQgVQNQ%2FTKusDFhzM9Se1fI0Dlbs%2F3%2FgxlPIzYdJFlSon3lyZdgrwiVmsWoo9ywSAQwVeZYtvxFOA7Wlq%2Bn88JpNiF1PXIUAY2NQwSae7fGhK85ph8xF9lgloVKa1mdnlNiIUP%2FTDBvAH8kCNTxg0EBjDeYnpw5PWas1HHr3Jj4ZxGoijZOopu%2FdgMXvc2xe4xSQXuGQTFdhyqlF6z%2BfwduC4T1aHH6WyZ98kC6%2F%2Bj8YxD1bPhfjDQEHbtDGHleMQUbHD%2FciUaGEXdCfHF0ztnR1D8P92TYFiu3nTEyIz44ynWBWAEYyGI%2FPXTuBUk2RXs1i5Qq8BeN0N6j4n3WNAUmCtHSba58sYDImrIlf1OzWMs6AHWe9KY2WwkNJSJzwcRa5Az%2F3fRbV77E4mifhcR%2F1NqjMhe1FFVR12bwSNj1A1002AMOgjSh5HIlO1LvyvpPzUfWShhgWdkKINwBqS0GbYbtcPQN5TX75OiECC9%2BoZDf3yLAvgv2FJLNB%2B6yw32T%2F7ASX1L44vtxijNoK4jpztVKyZiBxF97VxN%2FgJ55XOucyPeA17tco9lIS1mfjnp495FEshepQsYaJ7tOi7nof0AhAjXMKYYtBceoBIHNp0DcnbpCy1g2kdk64R2ox%2FKRtBGqfNARGqV6963yKl%2BweYOkowpuLQ2QY6lwENd4HQfQnysCv%2FbR5IVWMOF2TXlg9PN%2Fxb655b1SRPBYhFG8p3qgsMFpvTN6Lcq7Cmq6AOU92ZCtGI4kcfWyvKCpficNKLaMe5BLcIjBZRfLwTIr7CLMmlIXSafT6nH77Lq0sx5LY2KX4Ak75azTwjK%2FhtOqUkQm7TP420t0rZ%2FE2%2BCr0ONPQDk0XqbFZcjcvOpU9oyxVN&X-Amz-Signature=8534229541df48e0b1731c8d9ec3a84f55d5dcd6d09b610866181e38ca9b12d3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=1370cf37451f888f&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RHUZSPSE%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040646Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBYaCXVzLXdlc3QtMiJGMEQCIDaHSfFiXMGPNhczRekZNju21xn78UUpoqZy1cqXrrAiAiAh3eyDto9HYTcqPmx7JNFHHwvDaYq5LX4wAsGkMhWuTCqXBAjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMRy7MmXKVQgVQNQ%2FTKusDFhzM9Se1fI0Dlbs%2F3%2FgxlPIzYdJFlSon3lyZdgrwiVmsWoo9ywSAQwVeZYtvxFOA7Wlq%2Bn88JpNiF1PXIUAY2NQwSae7fGhK85ph8xF9lgloVKa1mdnlNiIUP%2FTDBvAH8kCNTxg0EBjDeYnpw5PWas1HHr3Jj4ZxGoijZOopu%2FdgMXvc2xe4xSQXuGQTFdhyqlF6z%2BfwduC4T1aHH6WyZ98kC6%2F%2Bj8YxD1bPhfjDQEHbtDGHleMQUbHD%2FciUaGEXdCfHF0ztnR1D8P92TYFiu3nTEyIz44ynWBWAEYyGI%2FPXTuBUk2RXs1i5Qq8BeN0N6j4n3WNAUmCtHSba58sYDImrIlf1OzWMs6AHWe9KY2WwkNJSJzwcRa5Az%2F3fRbV77E4mifhcR%2F1NqjMhe1FFVR12bwSNj1A1002AMOgjSh5HIlO1LvyvpPzUfWShhgWdkKINwBqS0GbYbtcPQN5TX75OiECC9%2BoZDf3yLAvgv2FJLNB%2B6yw32T%2F7ASX1L44vtxijNoK4jpztVKyZiBxF97VxN%2FgJ55XOucyPeA17tco9lIS1mfjnp495FEshepQsYaJ7tOi7nof0AhAjXMKYYtBceoBIHNp0DcnbpCy1g2kdk64R2ox%2FKRtBGqfNARGqV6963yKl%2BweYOkowpuLQ2QY6lwENd4HQfQnysCv%2FbR5IVWMOF2TXlg9PN%2Fxb655b1SRPBYhFG8p3qgsMFpvTN6Lcq7Cmq6AOU92ZCtGI4kcfWyvKCpficNKLaMe5BLcIjBZRfLwTIr7CLMmlIXSafT6nH77Lq0sx5LY2KX4Ak75azTwjK%2FhtOqUkQm7TP420t0rZ%2FE2%2BCr0ONPQDk0XqbFZcjcvOpU9oyxVN&X-Amz-Signature=b412ac7cf4869f9d1bd7d4385019a3e9b7bd478f4301e6917d1b5f204aae0d66&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ddbb2a64e8acb483&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RHUZSPSE%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040646Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBYaCXVzLXdlc3QtMiJGMEQCIDaHSfFiXMGPNhczRekZNju21xn78UUpoqZy1cqXrrAiAiAh3eyDto9HYTcqPmx7JNFHHwvDaYq5LX4wAsGkMhWuTCqXBAjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMRy7MmXKVQgVQNQ%2FTKusDFhzM9Se1fI0Dlbs%2F3%2FgxlPIzYdJFlSon3lyZdgrwiVmsWoo9ywSAQwVeZYtvxFOA7Wlq%2Bn88JpNiF1PXIUAY2NQwSae7fGhK85ph8xF9lgloVKa1mdnlNiIUP%2FTDBvAH8kCNTxg0EBjDeYnpw5PWas1HHr3Jj4ZxGoijZOopu%2FdgMXvc2xe4xSQXuGQTFdhyqlF6z%2BfwduC4T1aHH6WyZ98kC6%2F%2Bj8YxD1bPhfjDQEHbtDGHleMQUbHD%2FciUaGEXdCfHF0ztnR1D8P92TYFiu3nTEyIz44ynWBWAEYyGI%2FPXTuBUk2RXs1i5Qq8BeN0N6j4n3WNAUmCtHSba58sYDImrIlf1OzWMs6AHWe9KY2WwkNJSJzwcRa5Az%2F3fRbV77E4mifhcR%2F1NqjMhe1FFVR12bwSNj1A1002AMOgjSh5HIlO1LvyvpPzUfWShhgWdkKINwBqS0GbYbtcPQN5TX75OiECC9%2BoZDf3yLAvgv2FJLNB%2B6yw32T%2F7ASX1L44vtxijNoK4jpztVKyZiBxF97VxN%2FgJ55XOucyPeA17tco9lIS1mfjnp495FEshepQsYaJ7tOi7nof0AhAjXMKYYtBceoBIHNp0DcnbpCy1g2kdk64R2ox%2FKRtBGqfNARGqV6963yKl%2BweYOkowpuLQ2QY6lwENd4HQfQnysCv%2FbR5IVWMOF2TXlg9PN%2Fxb655b1SRPBYhFG8p3qgsMFpvTN6Lcq7Cmq6AOU92ZCtGI4kcfWyvKCpficNKLaMe5BLcIjBZRfLwTIr7CLMmlIXSafT6nH77Lq0sx5LY2KX4Ak75azTwjK%2FhtOqUkQm7TP420t0rZ%2FE2%2BCr0ONPQDk0XqbFZcjcvOpU9oyxVN&X-Amz-Signature=e4663c231bcbc37b741278f082c3d3c34b6af943adcb3acf9b716aab09bab38b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ac6a8c6814a408b3&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RHUZSPSE%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040646Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBYaCXVzLXdlc3QtMiJGMEQCIDaHSfFiXMGPNhczRekZNju21xn78UUpoqZy1cqXrrAiAiAh3eyDto9HYTcqPmx7JNFHHwvDaYq5LX4wAsGkMhWuTCqXBAjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMRy7MmXKVQgVQNQ%2FTKusDFhzM9Se1fI0Dlbs%2F3%2FgxlPIzYdJFlSon3lyZdgrwiVmsWoo9ywSAQwVeZYtvxFOA7Wlq%2Bn88JpNiF1PXIUAY2NQwSae7fGhK85ph8xF9lgloVKa1mdnlNiIUP%2FTDBvAH8kCNTxg0EBjDeYnpw5PWas1HHr3Jj4ZxGoijZOopu%2FdgMXvc2xe4xSQXuGQTFdhyqlF6z%2BfwduC4T1aHH6WyZ98kC6%2F%2Bj8YxD1bPhfjDQEHbtDGHleMQUbHD%2FciUaGEXdCfHF0ztnR1D8P92TYFiu3nTEyIz44ynWBWAEYyGI%2FPXTuBUk2RXs1i5Qq8BeN0N6j4n3WNAUmCtHSba58sYDImrIlf1OzWMs6AHWe9KY2WwkNJSJzwcRa5Az%2F3fRbV77E4mifhcR%2F1NqjMhe1FFVR12bwSNj1A1002AMOgjSh5HIlO1LvyvpPzUfWShhgWdkKINwBqS0GbYbtcPQN5TX75OiECC9%2BoZDf3yLAvgv2FJLNB%2B6yw32T%2F7ASX1L44vtxijNoK4jpztVKyZiBxF97VxN%2FgJ55XOucyPeA17tco9lIS1mfjnp495FEshepQsYaJ7tOi7nof0AhAjXMKYYtBceoBIHNp0DcnbpCy1g2kdk64R2ox%2FKRtBGqfNARGqV6963yKl%2BweYOkowpuLQ2QY6lwENd4HQfQnysCv%2FbR5IVWMOF2TXlg9PN%2Fxb655b1SRPBYhFG8p3qgsMFpvTN6Lcq7Cmq6AOU92ZCtGI4kcfWyvKCpficNKLaMe5BLcIjBZRfLwTIr7CLMmlIXSafT6nH77Lq0sx5LY2KX4Ak75azTwjK%2FhtOqUkQm7TP420t0rZ%2FE2%2BCr0ONPQDk0XqbFZcjcvOpU9oyxVN&X-Amz-Signature=a0820ba1aa351ee9ef12bc4703ebc456381ca6cbbbfd06e5415465944e1a5258&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4e5b27066cff8627&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RHUZSPSE%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040646Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBYaCXVzLXdlc3QtMiJGMEQCIDaHSfFiXMGPNhczRekZNju21xn78UUpoqZy1cqXrrAiAiAh3eyDto9HYTcqPmx7JNFHHwvDaYq5LX4wAsGkMhWuTCqXBAjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMRy7MmXKVQgVQNQ%2FTKusDFhzM9Se1fI0Dlbs%2F3%2FgxlPIzYdJFlSon3lyZdgrwiVmsWoo9ywSAQwVeZYtvxFOA7Wlq%2Bn88JpNiF1PXIUAY2NQwSae7fGhK85ph8xF9lgloVKa1mdnlNiIUP%2FTDBvAH8kCNTxg0EBjDeYnpw5PWas1HHr3Jj4ZxGoijZOopu%2FdgMXvc2xe4xSQXuGQTFdhyqlF6z%2BfwduC4T1aHH6WyZ98kC6%2F%2Bj8YxD1bPhfjDQEHbtDGHleMQUbHD%2FciUaGEXdCfHF0ztnR1D8P92TYFiu3nTEyIz44ynWBWAEYyGI%2FPXTuBUk2RXs1i5Qq8BeN0N6j4n3WNAUmCtHSba58sYDImrIlf1OzWMs6AHWe9KY2WwkNJSJzwcRa5Az%2F3fRbV77E4mifhcR%2F1NqjMhe1FFVR12bwSNj1A1002AMOgjSh5HIlO1LvyvpPzUfWShhgWdkKINwBqS0GbYbtcPQN5TX75OiECC9%2BoZDf3yLAvgv2FJLNB%2B6yw32T%2F7ASX1L44vtxijNoK4jpztVKyZiBxF97VxN%2FgJ55XOucyPeA17tco9lIS1mfjnp495FEshepQsYaJ7tOi7nof0AhAjXMKYYtBceoBIHNp0DcnbpCy1g2kdk64R2ox%2FKRtBGqfNARGqV6963yKl%2BweYOkowpuLQ2QY6lwENd4HQfQnysCv%2FbR5IVWMOF2TXlg9PN%2Fxb655b1SRPBYhFG8p3qgsMFpvTN6Lcq7Cmq6AOU92ZCtGI4kcfWyvKCpficNKLaMe5BLcIjBZRfLwTIr7CLMmlIXSafT6nH77Lq0sx5LY2KX4Ak75azTwjK%2FhtOqUkQm7TP420t0rZ%2FE2%2BCr0ONPQDk0XqbFZcjcvOpU9oyxVN&X-Amz-Signature=277d062edfc235c2fe89cfc9d6778c777775ae2dad14db55d26a6d6a8c55924e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=481e53c8be978d94&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RHUZSPSE%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040646Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBYaCXVzLXdlc3QtMiJGMEQCIDaHSfFiXMGPNhczRekZNju21xn78UUpoqZy1cqXrrAiAiAh3eyDto9HYTcqPmx7JNFHHwvDaYq5LX4wAsGkMhWuTCqXBAjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMRy7MmXKVQgVQNQ%2FTKusDFhzM9Se1fI0Dlbs%2F3%2FgxlPIzYdJFlSon3lyZdgrwiVmsWoo9ywSAQwVeZYtvxFOA7Wlq%2Bn88JpNiF1PXIUAY2NQwSae7fGhK85ph8xF9lgloVKa1mdnlNiIUP%2FTDBvAH8kCNTxg0EBjDeYnpw5PWas1HHr3Jj4ZxGoijZOopu%2FdgMXvc2xe4xSQXuGQTFdhyqlF6z%2BfwduC4T1aHH6WyZ98kC6%2F%2Bj8YxD1bPhfjDQEHbtDGHleMQUbHD%2FciUaGEXdCfHF0ztnR1D8P92TYFiu3nTEyIz44ynWBWAEYyGI%2FPXTuBUk2RXs1i5Qq8BeN0N6j4n3WNAUmCtHSba58sYDImrIlf1OzWMs6AHWe9KY2WwkNJSJzwcRa5Az%2F3fRbV77E4mifhcR%2F1NqjMhe1FFVR12bwSNj1A1002AMOgjSh5HIlO1LvyvpPzUfWShhgWdkKINwBqS0GbYbtcPQN5TX75OiECC9%2BoZDf3yLAvgv2FJLNB%2B6yw32T%2F7ASX1L44vtxijNoK4jpztVKyZiBxF97VxN%2FgJ55XOucyPeA17tco9lIS1mfjnp495FEshepQsYaJ7tOi7nof0AhAjXMKYYtBceoBIHNp0DcnbpCy1g2kdk64R2ox%2FKRtBGqfNARGqV6963yKl%2BweYOkowpuLQ2QY6lwENd4HQfQnysCv%2FbR5IVWMOF2TXlg9PN%2Fxb655b1SRPBYhFG8p3qgsMFpvTN6Lcq7Cmq6AOU92ZCtGI4kcfWyvKCpficNKLaMe5BLcIjBZRfLwTIr7CLMmlIXSafT6nH77Lq0sx5LY2KX4Ak75azTwjK%2FhtOqUkQm7TP420t0rZ%2FE2%2BCr0ONPQDk0XqbFZcjcvOpU9oyxVN&X-Amz-Signature=0511ef4c747a5e3a03a917ac9ef7be6f62e795a56c8b1443b6fd43900d6d44b9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=16acd9080b52b2ad&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RHUZSPSE%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040646Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBYaCXVzLXdlc3QtMiJGMEQCIDaHSfFiXMGPNhczRekZNju21xn78UUpoqZy1cqXrrAiAiAh3eyDto9HYTcqPmx7JNFHHwvDaYq5LX4wAsGkMhWuTCqXBAjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMRy7MmXKVQgVQNQ%2FTKusDFhzM9Se1fI0Dlbs%2F3%2FgxlPIzYdJFlSon3lyZdgrwiVmsWoo9ywSAQwVeZYtvxFOA7Wlq%2Bn88JpNiF1PXIUAY2NQwSae7fGhK85ph8xF9lgloVKa1mdnlNiIUP%2FTDBvAH8kCNTxg0EBjDeYnpw5PWas1HHr3Jj4ZxGoijZOopu%2FdgMXvc2xe4xSQXuGQTFdhyqlF6z%2BfwduC4T1aHH6WyZ98kC6%2F%2Bj8YxD1bPhfjDQEHbtDGHleMQUbHD%2FciUaGEXdCfHF0ztnR1D8P92TYFiu3nTEyIz44ynWBWAEYyGI%2FPXTuBUk2RXs1i5Qq8BeN0N6j4n3WNAUmCtHSba58sYDImrIlf1OzWMs6AHWe9KY2WwkNJSJzwcRa5Az%2F3fRbV77E4mifhcR%2F1NqjMhe1FFVR12bwSNj1A1002AMOgjSh5HIlO1LvyvpPzUfWShhgWdkKINwBqS0GbYbtcPQN5TX75OiECC9%2BoZDf3yLAvgv2FJLNB%2B6yw32T%2F7ASX1L44vtxijNoK4jpztVKyZiBxF97VxN%2FgJ55XOucyPeA17tco9lIS1mfjnp495FEshepQsYaJ7tOi7nof0AhAjXMKYYtBceoBIHNp0DcnbpCy1g2kdk64R2ox%2FKRtBGqfNARGqV6963yKl%2BweYOkowpuLQ2QY6lwENd4HQfQnysCv%2FbR5IVWMOF2TXlg9PN%2Fxb655b1SRPBYhFG8p3qgsMFpvTN6Lcq7Cmq6AOU92ZCtGI4kcfWyvKCpficNKLaMe5BLcIjBZRfLwTIr7CLMmlIXSafT6nH77Lq0sx5LY2KX4Ak75azTwjK%2FhtOqUkQm7TP420t0rZ%2FE2%2BCr0ONPQDk0XqbFZcjcvOpU9oyxVN&X-Amz-Signature=e0a6ec7098009cb2281682ba972665264daa40eae0d697cb445169bf07c51cd5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f207b848815a9ffb&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RHUZSPSE%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040646Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBYaCXVzLXdlc3QtMiJGMEQCIDaHSfFiXMGPNhczRekZNju21xn78UUpoqZy1cqXrrAiAiAh3eyDto9HYTcqPmx7JNFHHwvDaYq5LX4wAsGkMhWuTCqXBAjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMRy7MmXKVQgVQNQ%2FTKusDFhzM9Se1fI0Dlbs%2F3%2FgxlPIzYdJFlSon3lyZdgrwiVmsWoo9ywSAQwVeZYtvxFOA7Wlq%2Bn88JpNiF1PXIUAY2NQwSae7fGhK85ph8xF9lgloVKa1mdnlNiIUP%2FTDBvAH8kCNTxg0EBjDeYnpw5PWas1HHr3Jj4ZxGoijZOopu%2FdgMXvc2xe4xSQXuGQTFdhyqlF6z%2BfwduC4T1aHH6WyZ98kC6%2F%2Bj8YxD1bPhfjDQEHbtDGHleMQUbHD%2FciUaGEXdCfHF0ztnR1D8P92TYFiu3nTEyIz44ynWBWAEYyGI%2FPXTuBUk2RXs1i5Qq8BeN0N6j4n3WNAUmCtHSba58sYDImrIlf1OzWMs6AHWe9KY2WwkNJSJzwcRa5Az%2F3fRbV77E4mifhcR%2F1NqjMhe1FFVR12bwSNj1A1002AMOgjSh5HIlO1LvyvpPzUfWShhgWdkKINwBqS0GbYbtcPQN5TX75OiECC9%2BoZDf3yLAvgv2FJLNB%2B6yw32T%2F7ASX1L44vtxijNoK4jpztVKyZiBxF97VxN%2FgJ55XOucyPeA17tco9lIS1mfjnp495FEshepQsYaJ7tOi7nof0AhAjXMKYYtBceoBIHNp0DcnbpCy1g2kdk64R2ox%2FKRtBGqfNARGqV6963yKl%2BweYOkowpuLQ2QY6lwENd4HQfQnysCv%2FbR5IVWMOF2TXlg9PN%2Fxb655b1SRPBYhFG8p3qgsMFpvTN6Lcq7Cmq6AOU92ZCtGI4kcfWyvKCpficNKLaMe5BLcIjBZRfLwTIr7CLMmlIXSafT6nH77Lq0sx5LY2KX4Ak75azTwjK%2FhtOqUkQm7TP420t0rZ%2FE2%2BCr0ONPQDk0XqbFZcjcvOpU9oyxVN&X-Amz-Signature=23082590c348db28eec7cc50297cc8b1370cf3d81752dd3b082aec1cf58c774d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d14f52fe6c6c43c0&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RHUZSPSE%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T040646Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBYaCXVzLXdlc3QtMiJGMEQCIDaHSfFiXMGPNhczRekZNju21xn78UUpoqZy1cqXrrAiAiAh3eyDto9HYTcqPmx7JNFHHwvDaYq5LX4wAsGkMhWuTCqXBAjf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMRy7MmXKVQgVQNQ%2FTKusDFhzM9Se1fI0Dlbs%2F3%2FgxlPIzYdJFlSon3lyZdgrwiVmsWoo9ywSAQwVeZYtvxFOA7Wlq%2Bn88JpNiF1PXIUAY2NQwSae7fGhK85ph8xF9lgloVKa1mdnlNiIUP%2FTDBvAH8kCNTxg0EBjDeYnpw5PWas1HHr3Jj4ZxGoijZOopu%2FdgMXvc2xe4xSQXuGQTFdhyqlF6z%2BfwduC4T1aHH6WyZ98kC6%2F%2Bj8YxD1bPhfjDQEHbtDGHleMQUbHD%2FciUaGEXdCfHF0ztnR1D8P92TYFiu3nTEyIz44ynWBWAEYyGI%2FPXTuBUk2RXs1i5Qq8BeN0N6j4n3WNAUmCtHSba58sYDImrIlf1OzWMs6AHWe9KY2WwkNJSJzwcRa5Az%2F3fRbV77E4mifhcR%2F1NqjMhe1FFVR12bwSNj1A1002AMOgjSh5HIlO1LvyvpPzUfWShhgWdkKINwBqS0GbYbtcPQN5TX75OiECC9%2BoZDf3yLAvgv2FJLNB%2B6yw32T%2F7ASX1L44vtxijNoK4jpztVKyZiBxF97VxN%2FgJ55XOucyPeA17tco9lIS1mfjnp495FEshepQsYaJ7tOi7nof0AhAjXMKYYtBceoBIHNp0DcnbpCy1g2kdk64R2ox%2FKRtBGqfNARGqV6963yKl%2BweYOkowpuLQ2QY6lwENd4HQfQnysCv%2FbR5IVWMOF2TXlg9PN%2Fxb655b1SRPBYhFG8p3qgsMFpvTN6Lcq7Cmq6AOU92ZCtGI4kcfWyvKCpficNKLaMe5BLcIjBZRfLwTIr7CLMmlIXSafT6nH77Lq0sx5LY2KX4Ak75azTwjK%2FhtOqUkQm7TP420t0rZ%2FE2%2BCr0ONPQDk0XqbFZcjcvOpU9oyxVN&X-Amz-Signature=6f86066f696d23e53f263c3210b5d5aabdf1cd45680e19f3ab8b6af21aded801&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5f01071bd3fc1e93&x-notion-source=api)
