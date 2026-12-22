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
fetched_at: '2026-12-22T04:50:29.598Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VQGZXMU5%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T045023Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJGMEQCIDQfv0IPR4O6sw%2BbzWcyQPJpfePWxU6qy8mqIt%2F3vD7HAiAS2LuQqeFqYOHsoAXnmbn5aG3RyAdEfKmJhBDE4PmGsyqOBAgkEAAaDDYzNzQyMzE4MzgwNSIMm165LRHSOAzKdt3YKusDMIGeap%2F6cmUX0AhnYa%2B9e9c4i%2Fn9cTeLyQPVX%2F6lyNKeQCjCxMokJ7LJ2ZAHyLNOR4GdpDtb4jptF5HGr%2Fu8DNZGn7P7Qj%2BhwSjEIdEJaIBRQFa%2BJjRK%2FpIfPUND1yHfu3jSjFPxSVlZ3LoJ5UgB28qULoK80P%2B3FjzJtVFytvmN55XohOIVi%2FetyJgeOaw4YBttcUL8wZM0Iu4BTADxABn3j4pP0ZnvDdOWdZZOBzeWseE7JoDQzXy2A8EQ3%2BVAGbucmctNJu2F2QbzbRNCIwwMYKA5xQFDJZ6de5DFvTeXZcFQKbJx7XYedorGxOCaYXnqabdpQLNzZo8JWBy5vN6If0P%2BMMWpjkq4pAATNfUq442i8YLva7kknP%2BDOe7uoHb%2BqppENEPwWozYa9yh7ulrYhHZJe58oCO0BFQP2Ax1%2FHotW4qwT9QGK%2Ba9OW6%2Bj9ni13EXzJ7C3%2BSqA20Ro2sr3KR2JPxHQCRzgRrrGO%2FVNsQ8uS%2FeqvUiDDpLVeHNSeGmbvoWDNvT7GHby5cgOV9txxbGB7p4OlhnXqrGU1mr28n5Ryyo2iEPuneX3bMCRP7q%2FGI0spHUgkQUS44NlnX%2B0LyL7fSjv9uqC3mTQphiL3QbnA73e%2FQeYoli4RZoYQW4fONcZAVA6Bsw1s%2Bn2QY6lwE3sXXgSdsqK%2F%2B5xF5%2F1Geg0jp62gYQZesL%2BBeB9nmzuhpyy5Hh9To6JyqE%2FMv1oFPurc3bcv3Y93SYMgPblmUWbNbD49wSS1euxcFyntiJROkE6EuCPSa%2Fx2QBvk0ueeFgf1BLR6mJ78ucmloCVseZ2UADYKQtpSJd2RBpU6LpV0HHC9NlyL9rIA7AMEdynRPr1qjZRId2&X-Amz-Signature=e64845d261ea10630ec6bce0db78d2cb82ccb8c6484b0c61bc20d1ee260de6d3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=456f66eebee9f773&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VQGZXMU5%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T045023Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJGMEQCIDQfv0IPR4O6sw%2BbzWcyQPJpfePWxU6qy8mqIt%2F3vD7HAiAS2LuQqeFqYOHsoAXnmbn5aG3RyAdEfKmJhBDE4PmGsyqOBAgkEAAaDDYzNzQyMzE4MzgwNSIMm165LRHSOAzKdt3YKusDMIGeap%2F6cmUX0AhnYa%2B9e9c4i%2Fn9cTeLyQPVX%2F6lyNKeQCjCxMokJ7LJ2ZAHyLNOR4GdpDtb4jptF5HGr%2Fu8DNZGn7P7Qj%2BhwSjEIdEJaIBRQFa%2BJjRK%2FpIfPUND1yHfu3jSjFPxSVlZ3LoJ5UgB28qULoK80P%2B3FjzJtVFytvmN55XohOIVi%2FetyJgeOaw4YBttcUL8wZM0Iu4BTADxABn3j4pP0ZnvDdOWdZZOBzeWseE7JoDQzXy2A8EQ3%2BVAGbucmctNJu2F2QbzbRNCIwwMYKA5xQFDJZ6de5DFvTeXZcFQKbJx7XYedorGxOCaYXnqabdpQLNzZo8JWBy5vN6If0P%2BMMWpjkq4pAATNfUq442i8YLva7kknP%2BDOe7uoHb%2BqppENEPwWozYa9yh7ulrYhHZJe58oCO0BFQP2Ax1%2FHotW4qwT9QGK%2Ba9OW6%2Bj9ni13EXzJ7C3%2BSqA20Ro2sr3KR2JPxHQCRzgRrrGO%2FVNsQ8uS%2FeqvUiDDpLVeHNSeGmbvoWDNvT7GHby5cgOV9txxbGB7p4OlhnXqrGU1mr28n5Ryyo2iEPuneX3bMCRP7q%2FGI0spHUgkQUS44NlnX%2B0LyL7fSjv9uqC3mTQphiL3QbnA73e%2FQeYoli4RZoYQW4fONcZAVA6Bsw1s%2Bn2QY6lwE3sXXgSdsqK%2F%2B5xF5%2F1Geg0jp62gYQZesL%2BBeB9nmzuhpyy5Hh9To6JyqE%2FMv1oFPurc3bcv3Y93SYMgPblmUWbNbD49wSS1euxcFyntiJROkE6EuCPSa%2Fx2QBvk0ueeFgf1BLR6mJ78ucmloCVseZ2UADYKQtpSJd2RBpU6LpV0HHC9NlyL9rIA7AMEdynRPr1qjZRId2&X-Amz-Signature=63ac11e39db7386940363961ebff295e45be670ba88c5ba52b9ad4722a29d1f2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0f8be1ac02b02d02&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VQGZXMU5%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T045023Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJGMEQCIDQfv0IPR4O6sw%2BbzWcyQPJpfePWxU6qy8mqIt%2F3vD7HAiAS2LuQqeFqYOHsoAXnmbn5aG3RyAdEfKmJhBDE4PmGsyqOBAgkEAAaDDYzNzQyMzE4MzgwNSIMm165LRHSOAzKdt3YKusDMIGeap%2F6cmUX0AhnYa%2B9e9c4i%2Fn9cTeLyQPVX%2F6lyNKeQCjCxMokJ7LJ2ZAHyLNOR4GdpDtb4jptF5HGr%2Fu8DNZGn7P7Qj%2BhwSjEIdEJaIBRQFa%2BJjRK%2FpIfPUND1yHfu3jSjFPxSVlZ3LoJ5UgB28qULoK80P%2B3FjzJtVFytvmN55XohOIVi%2FetyJgeOaw4YBttcUL8wZM0Iu4BTADxABn3j4pP0ZnvDdOWdZZOBzeWseE7JoDQzXy2A8EQ3%2BVAGbucmctNJu2F2QbzbRNCIwwMYKA5xQFDJZ6de5DFvTeXZcFQKbJx7XYedorGxOCaYXnqabdpQLNzZo8JWBy5vN6If0P%2BMMWpjkq4pAATNfUq442i8YLva7kknP%2BDOe7uoHb%2BqppENEPwWozYa9yh7ulrYhHZJe58oCO0BFQP2Ax1%2FHotW4qwT9QGK%2Ba9OW6%2Bj9ni13EXzJ7C3%2BSqA20Ro2sr3KR2JPxHQCRzgRrrGO%2FVNsQ8uS%2FeqvUiDDpLVeHNSeGmbvoWDNvT7GHby5cgOV9txxbGB7p4OlhnXqrGU1mr28n5Ryyo2iEPuneX3bMCRP7q%2FGI0spHUgkQUS44NlnX%2B0LyL7fSjv9uqC3mTQphiL3QbnA73e%2FQeYoli4RZoYQW4fONcZAVA6Bsw1s%2Bn2QY6lwE3sXXgSdsqK%2F%2B5xF5%2F1Geg0jp62gYQZesL%2BBeB9nmzuhpyy5Hh9To6JyqE%2FMv1oFPurc3bcv3Y93SYMgPblmUWbNbD49wSS1euxcFyntiJROkE6EuCPSa%2Fx2QBvk0ueeFgf1BLR6mJ78ucmloCVseZ2UADYKQtpSJd2RBpU6LpV0HHC9NlyL9rIA7AMEdynRPr1qjZRId2&X-Amz-Signature=caa902a078eb07c91e76405e36ccbd4b807ad796bc2c706389ea7a99c8fb100e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e3cdc03f63514afc&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VQGZXMU5%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T045023Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJGMEQCIDQfv0IPR4O6sw%2BbzWcyQPJpfePWxU6qy8mqIt%2F3vD7HAiAS2LuQqeFqYOHsoAXnmbn5aG3RyAdEfKmJhBDE4PmGsyqOBAgkEAAaDDYzNzQyMzE4MzgwNSIMm165LRHSOAzKdt3YKusDMIGeap%2F6cmUX0AhnYa%2B9e9c4i%2Fn9cTeLyQPVX%2F6lyNKeQCjCxMokJ7LJ2ZAHyLNOR4GdpDtb4jptF5HGr%2Fu8DNZGn7P7Qj%2BhwSjEIdEJaIBRQFa%2BJjRK%2FpIfPUND1yHfu3jSjFPxSVlZ3LoJ5UgB28qULoK80P%2B3FjzJtVFytvmN55XohOIVi%2FetyJgeOaw4YBttcUL8wZM0Iu4BTADxABn3j4pP0ZnvDdOWdZZOBzeWseE7JoDQzXy2A8EQ3%2BVAGbucmctNJu2F2QbzbRNCIwwMYKA5xQFDJZ6de5DFvTeXZcFQKbJx7XYedorGxOCaYXnqabdpQLNzZo8JWBy5vN6If0P%2BMMWpjkq4pAATNfUq442i8YLva7kknP%2BDOe7uoHb%2BqppENEPwWozYa9yh7ulrYhHZJe58oCO0BFQP2Ax1%2FHotW4qwT9QGK%2Ba9OW6%2Bj9ni13EXzJ7C3%2BSqA20Ro2sr3KR2JPxHQCRzgRrrGO%2FVNsQ8uS%2FeqvUiDDpLVeHNSeGmbvoWDNvT7GHby5cgOV9txxbGB7p4OlhnXqrGU1mr28n5Ryyo2iEPuneX3bMCRP7q%2FGI0spHUgkQUS44NlnX%2B0LyL7fSjv9uqC3mTQphiL3QbnA73e%2FQeYoli4RZoYQW4fONcZAVA6Bsw1s%2Bn2QY6lwE3sXXgSdsqK%2F%2B5xF5%2F1Geg0jp62gYQZesL%2BBeB9nmzuhpyy5Hh9To6JyqE%2FMv1oFPurc3bcv3Y93SYMgPblmUWbNbD49wSS1euxcFyntiJROkE6EuCPSa%2Fx2QBvk0ueeFgf1BLR6mJ78ucmloCVseZ2UADYKQtpSJd2RBpU6LpV0HHC9NlyL9rIA7AMEdynRPr1qjZRId2&X-Amz-Signature=70d374d0d8eb1c13133c5c154796e7ea80c8d26fb2e4cdae0db11c1c39e74475&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e4474401a9251721&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VQGZXMU5%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T045023Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJGMEQCIDQfv0IPR4O6sw%2BbzWcyQPJpfePWxU6qy8mqIt%2F3vD7HAiAS2LuQqeFqYOHsoAXnmbn5aG3RyAdEfKmJhBDE4PmGsyqOBAgkEAAaDDYzNzQyMzE4MzgwNSIMm165LRHSOAzKdt3YKusDMIGeap%2F6cmUX0AhnYa%2B9e9c4i%2Fn9cTeLyQPVX%2F6lyNKeQCjCxMokJ7LJ2ZAHyLNOR4GdpDtb4jptF5HGr%2Fu8DNZGn7P7Qj%2BhwSjEIdEJaIBRQFa%2BJjRK%2FpIfPUND1yHfu3jSjFPxSVlZ3LoJ5UgB28qULoK80P%2B3FjzJtVFytvmN55XohOIVi%2FetyJgeOaw4YBttcUL8wZM0Iu4BTADxABn3j4pP0ZnvDdOWdZZOBzeWseE7JoDQzXy2A8EQ3%2BVAGbucmctNJu2F2QbzbRNCIwwMYKA5xQFDJZ6de5DFvTeXZcFQKbJx7XYedorGxOCaYXnqabdpQLNzZo8JWBy5vN6If0P%2BMMWpjkq4pAATNfUq442i8YLva7kknP%2BDOe7uoHb%2BqppENEPwWozYa9yh7ulrYhHZJe58oCO0BFQP2Ax1%2FHotW4qwT9QGK%2Ba9OW6%2Bj9ni13EXzJ7C3%2BSqA20Ro2sr3KR2JPxHQCRzgRrrGO%2FVNsQ8uS%2FeqvUiDDpLVeHNSeGmbvoWDNvT7GHby5cgOV9txxbGB7p4OlhnXqrGU1mr28n5Ryyo2iEPuneX3bMCRP7q%2FGI0spHUgkQUS44NlnX%2B0LyL7fSjv9uqC3mTQphiL3QbnA73e%2FQeYoli4RZoYQW4fONcZAVA6Bsw1s%2Bn2QY6lwE3sXXgSdsqK%2F%2B5xF5%2F1Geg0jp62gYQZesL%2BBeB9nmzuhpyy5Hh9To6JyqE%2FMv1oFPurc3bcv3Y93SYMgPblmUWbNbD49wSS1euxcFyntiJROkE6EuCPSa%2Fx2QBvk0ueeFgf1BLR6mJ78ucmloCVseZ2UADYKQtpSJd2RBpU6LpV0HHC9NlyL9rIA7AMEdynRPr1qjZRId2&X-Amz-Signature=b76cb6b589bc3e5f776ea49ac84c25b06569da9b357cbe0276763c4ab8af6b34&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3cf9303df7862660&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VQGZXMU5%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T045023Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJGMEQCIDQfv0IPR4O6sw%2BbzWcyQPJpfePWxU6qy8mqIt%2F3vD7HAiAS2LuQqeFqYOHsoAXnmbn5aG3RyAdEfKmJhBDE4PmGsyqOBAgkEAAaDDYzNzQyMzE4MzgwNSIMm165LRHSOAzKdt3YKusDMIGeap%2F6cmUX0AhnYa%2B9e9c4i%2Fn9cTeLyQPVX%2F6lyNKeQCjCxMokJ7LJ2ZAHyLNOR4GdpDtb4jptF5HGr%2Fu8DNZGn7P7Qj%2BhwSjEIdEJaIBRQFa%2BJjRK%2FpIfPUND1yHfu3jSjFPxSVlZ3LoJ5UgB28qULoK80P%2B3FjzJtVFytvmN55XohOIVi%2FetyJgeOaw4YBttcUL8wZM0Iu4BTADxABn3j4pP0ZnvDdOWdZZOBzeWseE7JoDQzXy2A8EQ3%2BVAGbucmctNJu2F2QbzbRNCIwwMYKA5xQFDJZ6de5DFvTeXZcFQKbJx7XYedorGxOCaYXnqabdpQLNzZo8JWBy5vN6If0P%2BMMWpjkq4pAATNfUq442i8YLva7kknP%2BDOe7uoHb%2BqppENEPwWozYa9yh7ulrYhHZJe58oCO0BFQP2Ax1%2FHotW4qwT9QGK%2Ba9OW6%2Bj9ni13EXzJ7C3%2BSqA20Ro2sr3KR2JPxHQCRzgRrrGO%2FVNsQ8uS%2FeqvUiDDpLVeHNSeGmbvoWDNvT7GHby5cgOV9txxbGB7p4OlhnXqrGU1mr28n5Ryyo2iEPuneX3bMCRP7q%2FGI0spHUgkQUS44NlnX%2B0LyL7fSjv9uqC3mTQphiL3QbnA73e%2FQeYoli4RZoYQW4fONcZAVA6Bsw1s%2Bn2QY6lwE3sXXgSdsqK%2F%2B5xF5%2F1Geg0jp62gYQZesL%2BBeB9nmzuhpyy5Hh9To6JyqE%2FMv1oFPurc3bcv3Y93SYMgPblmUWbNbD49wSS1euxcFyntiJROkE6EuCPSa%2Fx2QBvk0ueeFgf1BLR6mJ78ucmloCVseZ2UADYKQtpSJd2RBpU6LpV0HHC9NlyL9rIA7AMEdynRPr1qjZRId2&X-Amz-Signature=f40c54f09f2e7f236407f698820983820479781dfdbe24d8395361b09e72ca4d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=087f196169c16d62&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VQGZXMU5%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T045023Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJGMEQCIDQfv0IPR4O6sw%2BbzWcyQPJpfePWxU6qy8mqIt%2F3vD7HAiAS2LuQqeFqYOHsoAXnmbn5aG3RyAdEfKmJhBDE4PmGsyqOBAgkEAAaDDYzNzQyMzE4MzgwNSIMm165LRHSOAzKdt3YKusDMIGeap%2F6cmUX0AhnYa%2B9e9c4i%2Fn9cTeLyQPVX%2F6lyNKeQCjCxMokJ7LJ2ZAHyLNOR4GdpDtb4jptF5HGr%2Fu8DNZGn7P7Qj%2BhwSjEIdEJaIBRQFa%2BJjRK%2FpIfPUND1yHfu3jSjFPxSVlZ3LoJ5UgB28qULoK80P%2B3FjzJtVFytvmN55XohOIVi%2FetyJgeOaw4YBttcUL8wZM0Iu4BTADxABn3j4pP0ZnvDdOWdZZOBzeWseE7JoDQzXy2A8EQ3%2BVAGbucmctNJu2F2QbzbRNCIwwMYKA5xQFDJZ6de5DFvTeXZcFQKbJx7XYedorGxOCaYXnqabdpQLNzZo8JWBy5vN6If0P%2BMMWpjkq4pAATNfUq442i8YLva7kknP%2BDOe7uoHb%2BqppENEPwWozYa9yh7ulrYhHZJe58oCO0BFQP2Ax1%2FHotW4qwT9QGK%2Ba9OW6%2Bj9ni13EXzJ7C3%2BSqA20Ro2sr3KR2JPxHQCRzgRrrGO%2FVNsQ8uS%2FeqvUiDDpLVeHNSeGmbvoWDNvT7GHby5cgOV9txxbGB7p4OlhnXqrGU1mr28n5Ryyo2iEPuneX3bMCRP7q%2FGI0spHUgkQUS44NlnX%2B0LyL7fSjv9uqC3mTQphiL3QbnA73e%2FQeYoli4RZoYQW4fONcZAVA6Bsw1s%2Bn2QY6lwE3sXXgSdsqK%2F%2B5xF5%2F1Geg0jp62gYQZesL%2BBeB9nmzuhpyy5Hh9To6JyqE%2FMv1oFPurc3bcv3Y93SYMgPblmUWbNbD49wSS1euxcFyntiJROkE6EuCPSa%2Fx2QBvk0ueeFgf1BLR6mJ78ucmloCVseZ2UADYKQtpSJd2RBpU6LpV0HHC9NlyL9rIA7AMEdynRPr1qjZRId2&X-Amz-Signature=bac663edb511e9c06bf33f20227df12c8d22a1fb4256041f99ae616503b9aa56&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fa8d98d6f6b4267f&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VQGZXMU5%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T045023Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJGMEQCIDQfv0IPR4O6sw%2BbzWcyQPJpfePWxU6qy8mqIt%2F3vD7HAiAS2LuQqeFqYOHsoAXnmbn5aG3RyAdEfKmJhBDE4PmGsyqOBAgkEAAaDDYzNzQyMzE4MzgwNSIMm165LRHSOAzKdt3YKusDMIGeap%2F6cmUX0AhnYa%2B9e9c4i%2Fn9cTeLyQPVX%2F6lyNKeQCjCxMokJ7LJ2ZAHyLNOR4GdpDtb4jptF5HGr%2Fu8DNZGn7P7Qj%2BhwSjEIdEJaIBRQFa%2BJjRK%2FpIfPUND1yHfu3jSjFPxSVlZ3LoJ5UgB28qULoK80P%2B3FjzJtVFytvmN55XohOIVi%2FetyJgeOaw4YBttcUL8wZM0Iu4BTADxABn3j4pP0ZnvDdOWdZZOBzeWseE7JoDQzXy2A8EQ3%2BVAGbucmctNJu2F2QbzbRNCIwwMYKA5xQFDJZ6de5DFvTeXZcFQKbJx7XYedorGxOCaYXnqabdpQLNzZo8JWBy5vN6If0P%2BMMWpjkq4pAATNfUq442i8YLva7kknP%2BDOe7uoHb%2BqppENEPwWozYa9yh7ulrYhHZJe58oCO0BFQP2Ax1%2FHotW4qwT9QGK%2Ba9OW6%2Bj9ni13EXzJ7C3%2BSqA20Ro2sr3KR2JPxHQCRzgRrrGO%2FVNsQ8uS%2FeqvUiDDpLVeHNSeGmbvoWDNvT7GHby5cgOV9txxbGB7p4OlhnXqrGU1mr28n5Ryyo2iEPuneX3bMCRP7q%2FGI0spHUgkQUS44NlnX%2B0LyL7fSjv9uqC3mTQphiL3QbnA73e%2FQeYoli4RZoYQW4fONcZAVA6Bsw1s%2Bn2QY6lwE3sXXgSdsqK%2F%2B5xF5%2F1Geg0jp62gYQZesL%2BBeB9nmzuhpyy5Hh9To6JyqE%2FMv1oFPurc3bcv3Y93SYMgPblmUWbNbD49wSS1euxcFyntiJROkE6EuCPSa%2Fx2QBvk0ueeFgf1BLR6mJ78ucmloCVseZ2UADYKQtpSJd2RBpU6LpV0HHC9NlyL9rIA7AMEdynRPr1qjZRId2&X-Amz-Signature=61f392d7abb4fd321c8d85f616922dfcd5c98f23572bc44ce3dbfe0e5b5aea63&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b8dd97b11e0c12c0&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VQGZXMU5%2F20261222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261222T045023Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEFsaCXVzLXdlc3QtMiJGMEQCIDQfv0IPR4O6sw%2BbzWcyQPJpfePWxU6qy8mqIt%2F3vD7HAiAS2LuQqeFqYOHsoAXnmbn5aG3RyAdEfKmJhBDE4PmGsyqOBAgkEAAaDDYzNzQyMzE4MzgwNSIMm165LRHSOAzKdt3YKusDMIGeap%2F6cmUX0AhnYa%2B9e9c4i%2Fn9cTeLyQPVX%2F6lyNKeQCjCxMokJ7LJ2ZAHyLNOR4GdpDtb4jptF5HGr%2Fu8DNZGn7P7Qj%2BhwSjEIdEJaIBRQFa%2BJjRK%2FpIfPUND1yHfu3jSjFPxSVlZ3LoJ5UgB28qULoK80P%2B3FjzJtVFytvmN55XohOIVi%2FetyJgeOaw4YBttcUL8wZM0Iu4BTADxABn3j4pP0ZnvDdOWdZZOBzeWseE7JoDQzXy2A8EQ3%2BVAGbucmctNJu2F2QbzbRNCIwwMYKA5xQFDJZ6de5DFvTeXZcFQKbJx7XYedorGxOCaYXnqabdpQLNzZo8JWBy5vN6If0P%2BMMWpjkq4pAATNfUq442i8YLva7kknP%2BDOe7uoHb%2BqppENEPwWozYa9yh7ulrYhHZJe58oCO0BFQP2Ax1%2FHotW4qwT9QGK%2Ba9OW6%2Bj9ni13EXzJ7C3%2BSqA20Ro2sr3KR2JPxHQCRzgRrrGO%2FVNsQ8uS%2FeqvUiDDpLVeHNSeGmbvoWDNvT7GHby5cgOV9txxbGB7p4OlhnXqrGU1mr28n5Ryyo2iEPuneX3bMCRP7q%2FGI0spHUgkQUS44NlnX%2B0LyL7fSjv9uqC3mTQphiL3QbnA73e%2FQeYoli4RZoYQW4fONcZAVA6Bsw1s%2Bn2QY6lwE3sXXgSdsqK%2F%2B5xF5%2F1Geg0jp62gYQZesL%2BBeB9nmzuhpyy5Hh9To6JyqE%2FMv1oFPurc3bcv3Y93SYMgPblmUWbNbD49wSS1euxcFyntiJROkE6EuCPSa%2Fx2QBvk0ueeFgf1BLR6mJ78ucmloCVseZ2UADYKQtpSJd2RBpU6LpV0HHC9NlyL9rIA7AMEdynRPr1qjZRId2&X-Amz-Signature=c67e0793db2a919e083a5af3bd88e862f02694819d1a86659125395845fd623d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f68bd05a51cfb049&x-notion-source=api)
