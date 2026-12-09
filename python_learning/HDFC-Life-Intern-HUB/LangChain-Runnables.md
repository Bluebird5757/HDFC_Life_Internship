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
fetched_at: '2026-12-09T08:32:02.324Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UGF7TRF5%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T083157Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECgaCXVzLXdlc3QtMiJHMEUCIHMo9blQj9IfMAcVI6XXnyl714c%2FBSxPVlMJHck6uDbSAiEA7%2Bx1vEyu7u0T9SsnSb5kVUhb67JPlIbnvfA9yclSDWcqiAQI8f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIPuY7v%2BFpFba8LFmCrcA3thGByVzaGRmRtky5GiE1A0QxJUzTZLI1EKxILe0N0wJ6CUEtb%2BXWZK7FJ8jU6T3cjlVrr26blRqZZdVBRQOZK0M64D8lDMkna0fQ3lBGijD61Q9LAWylzjHRAdFMHSG08xB2VxI68WfTjl1LmEW3oFNB%2FEJglg4KdgiBplRFXnlagKxqIJJj5ftgMm0GtOgCYhrxTVyuADRF580lX5Pz%2FBXpqQV7jCeTtGO0W4s%2FFbV3%2FrVg2OVzVOrkk2aS5rdHPloql74ftdu8tY27aqbTBJo2S2wbzE4%2BNdiQ2gtWRiX912vHJZ2zoqIo8ic6attMdM2nsLwzjiGBw5JcIaZmjGy1v0MXneoMIMmgzJVAikFeJ9kRfipgY3odVz7E9BinE1H%2BY7QjYia8kDyUJThGR346t8BYtRS3EdjJfUmtjbpZpQdw2L7ZvQ3Yv8rCqXfqLzxGnpPGg9aslaRxu23DbyITykzJ%2Fz4lNzikMunXb4Xj0PKRDzHehTAvXNB2LMeOSdjkV6AG9uOO95hD%2F1UojSQEkk13afQ%2BWCp8A6LIYUWcz0lMrEfpDKC88qU4d0Vp7SN2Z%2BnxrlnkYNBvjPsiSIGvze8fVTdQXC45wbDKWC%2Fr%2BE5%2F3UNe6P7GRYMOaE5NgGOqUBdWGwBHZdY%2FyHk66NObLxCxGc2QkjUTWjWmCmLToJjDYqLF4ttB8nQ7MbjCGRRuq%2Fb3l4MfbEhDYGtCJk0UYg2CcEh6KfRH%2F8ywLaopynqHWOvE9FKCNDvEmgCX3swuBEh56oI0%2BU2yF7T%2Fugu8y606Xc7GQDDuIP5ZB70owb4JlJk9g%2F%2FQ0fLGH4l0xbsEfc1KfLPEkGuC5hVS2zwPD%2BXpdCjcGX&X-Amz-Signature=619409ac463f087901fcb1568e696d9a6eda3d98b69cdc11678a78dcd5aa4348&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UGF7TRF5%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T083157Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECgaCXVzLXdlc3QtMiJHMEUCIHMo9blQj9IfMAcVI6XXnyl714c%2FBSxPVlMJHck6uDbSAiEA7%2Bx1vEyu7u0T9SsnSb5kVUhb67JPlIbnvfA9yclSDWcqiAQI8f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIPuY7v%2BFpFba8LFmCrcA3thGByVzaGRmRtky5GiE1A0QxJUzTZLI1EKxILe0N0wJ6CUEtb%2BXWZK7FJ8jU6T3cjlVrr26blRqZZdVBRQOZK0M64D8lDMkna0fQ3lBGijD61Q9LAWylzjHRAdFMHSG08xB2VxI68WfTjl1LmEW3oFNB%2FEJglg4KdgiBplRFXnlagKxqIJJj5ftgMm0GtOgCYhrxTVyuADRF580lX5Pz%2FBXpqQV7jCeTtGO0W4s%2FFbV3%2FrVg2OVzVOrkk2aS5rdHPloql74ftdu8tY27aqbTBJo2S2wbzE4%2BNdiQ2gtWRiX912vHJZ2zoqIo8ic6attMdM2nsLwzjiGBw5JcIaZmjGy1v0MXneoMIMmgzJVAikFeJ9kRfipgY3odVz7E9BinE1H%2BY7QjYia8kDyUJThGR346t8BYtRS3EdjJfUmtjbpZpQdw2L7ZvQ3Yv8rCqXfqLzxGnpPGg9aslaRxu23DbyITykzJ%2Fz4lNzikMunXb4Xj0PKRDzHehTAvXNB2LMeOSdjkV6AG9uOO95hD%2F1UojSQEkk13afQ%2BWCp8A6LIYUWcz0lMrEfpDKC88qU4d0Vp7SN2Z%2BnxrlnkYNBvjPsiSIGvze8fVTdQXC45wbDKWC%2Fr%2BE5%2F3UNe6P7GRYMOaE5NgGOqUBdWGwBHZdY%2FyHk66NObLxCxGc2QkjUTWjWmCmLToJjDYqLF4ttB8nQ7MbjCGRRuq%2Fb3l4MfbEhDYGtCJk0UYg2CcEh6KfRH%2F8ywLaopynqHWOvE9FKCNDvEmgCX3swuBEh56oI0%2BU2yF7T%2Fugu8y606Xc7GQDDuIP5ZB70owb4JlJk9g%2F%2FQ0fLGH4l0xbsEfc1KfLPEkGuC5hVS2zwPD%2BXpdCjcGX&X-Amz-Signature=a08cff220978f480807534f2797c8a6b77c062c90d9ad4099e585bbfbdea8a81&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UGF7TRF5%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T083157Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECgaCXVzLXdlc3QtMiJHMEUCIHMo9blQj9IfMAcVI6XXnyl714c%2FBSxPVlMJHck6uDbSAiEA7%2Bx1vEyu7u0T9SsnSb5kVUhb67JPlIbnvfA9yclSDWcqiAQI8f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIPuY7v%2BFpFba8LFmCrcA3thGByVzaGRmRtky5GiE1A0QxJUzTZLI1EKxILe0N0wJ6CUEtb%2BXWZK7FJ8jU6T3cjlVrr26blRqZZdVBRQOZK0M64D8lDMkna0fQ3lBGijD61Q9LAWylzjHRAdFMHSG08xB2VxI68WfTjl1LmEW3oFNB%2FEJglg4KdgiBplRFXnlagKxqIJJj5ftgMm0GtOgCYhrxTVyuADRF580lX5Pz%2FBXpqQV7jCeTtGO0W4s%2FFbV3%2FrVg2OVzVOrkk2aS5rdHPloql74ftdu8tY27aqbTBJo2S2wbzE4%2BNdiQ2gtWRiX912vHJZ2zoqIo8ic6attMdM2nsLwzjiGBw5JcIaZmjGy1v0MXneoMIMmgzJVAikFeJ9kRfipgY3odVz7E9BinE1H%2BY7QjYia8kDyUJThGR346t8BYtRS3EdjJfUmtjbpZpQdw2L7ZvQ3Yv8rCqXfqLzxGnpPGg9aslaRxu23DbyITykzJ%2Fz4lNzikMunXb4Xj0PKRDzHehTAvXNB2LMeOSdjkV6AG9uOO95hD%2F1UojSQEkk13afQ%2BWCp8A6LIYUWcz0lMrEfpDKC88qU4d0Vp7SN2Z%2BnxrlnkYNBvjPsiSIGvze8fVTdQXC45wbDKWC%2Fr%2BE5%2F3UNe6P7GRYMOaE5NgGOqUBdWGwBHZdY%2FyHk66NObLxCxGc2QkjUTWjWmCmLToJjDYqLF4ttB8nQ7MbjCGRRuq%2Fb3l4MfbEhDYGtCJk0UYg2CcEh6KfRH%2F8ywLaopynqHWOvE9FKCNDvEmgCX3swuBEh56oI0%2BU2yF7T%2Fugu8y606Xc7GQDDuIP5ZB70owb4JlJk9g%2F%2FQ0fLGH4l0xbsEfc1KfLPEkGuC5hVS2zwPD%2BXpdCjcGX&X-Amz-Signature=d4c19c70e0c5f76723599c06d5b0ce9ee514b1812f4798b278ae3f3d5990b2d5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UGF7TRF5%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T083157Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECgaCXVzLXdlc3QtMiJHMEUCIHMo9blQj9IfMAcVI6XXnyl714c%2FBSxPVlMJHck6uDbSAiEA7%2Bx1vEyu7u0T9SsnSb5kVUhb67JPlIbnvfA9yclSDWcqiAQI8f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIPuY7v%2BFpFba8LFmCrcA3thGByVzaGRmRtky5GiE1A0QxJUzTZLI1EKxILe0N0wJ6CUEtb%2BXWZK7FJ8jU6T3cjlVrr26blRqZZdVBRQOZK0M64D8lDMkna0fQ3lBGijD61Q9LAWylzjHRAdFMHSG08xB2VxI68WfTjl1LmEW3oFNB%2FEJglg4KdgiBplRFXnlagKxqIJJj5ftgMm0GtOgCYhrxTVyuADRF580lX5Pz%2FBXpqQV7jCeTtGO0W4s%2FFbV3%2FrVg2OVzVOrkk2aS5rdHPloql74ftdu8tY27aqbTBJo2S2wbzE4%2BNdiQ2gtWRiX912vHJZ2zoqIo8ic6attMdM2nsLwzjiGBw5JcIaZmjGy1v0MXneoMIMmgzJVAikFeJ9kRfipgY3odVz7E9BinE1H%2BY7QjYia8kDyUJThGR346t8BYtRS3EdjJfUmtjbpZpQdw2L7ZvQ3Yv8rCqXfqLzxGnpPGg9aslaRxu23DbyITykzJ%2Fz4lNzikMunXb4Xj0PKRDzHehTAvXNB2LMeOSdjkV6AG9uOO95hD%2F1UojSQEkk13afQ%2BWCp8A6LIYUWcz0lMrEfpDKC88qU4d0Vp7SN2Z%2BnxrlnkYNBvjPsiSIGvze8fVTdQXC45wbDKWC%2Fr%2BE5%2F3UNe6P7GRYMOaE5NgGOqUBdWGwBHZdY%2FyHk66NObLxCxGc2QkjUTWjWmCmLToJjDYqLF4ttB8nQ7MbjCGRRuq%2Fb3l4MfbEhDYGtCJk0UYg2CcEh6KfRH%2F8ywLaopynqHWOvE9FKCNDvEmgCX3swuBEh56oI0%2BU2yF7T%2Fugu8y606Xc7GQDDuIP5ZB70owb4JlJk9g%2F%2FQ0fLGH4l0xbsEfc1KfLPEkGuC5hVS2zwPD%2BXpdCjcGX&X-Amz-Signature=2011cff6b4ee3682887d6be3f56816d9944d5b9f6cb0e2909296b2d1b37575b6&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UGF7TRF5%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T083157Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECgaCXVzLXdlc3QtMiJHMEUCIHMo9blQj9IfMAcVI6XXnyl714c%2FBSxPVlMJHck6uDbSAiEA7%2Bx1vEyu7u0T9SsnSb5kVUhb67JPlIbnvfA9yclSDWcqiAQI8f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIPuY7v%2BFpFba8LFmCrcA3thGByVzaGRmRtky5GiE1A0QxJUzTZLI1EKxILe0N0wJ6CUEtb%2BXWZK7FJ8jU6T3cjlVrr26blRqZZdVBRQOZK0M64D8lDMkna0fQ3lBGijD61Q9LAWylzjHRAdFMHSG08xB2VxI68WfTjl1LmEW3oFNB%2FEJglg4KdgiBplRFXnlagKxqIJJj5ftgMm0GtOgCYhrxTVyuADRF580lX5Pz%2FBXpqQV7jCeTtGO0W4s%2FFbV3%2FrVg2OVzVOrkk2aS5rdHPloql74ftdu8tY27aqbTBJo2S2wbzE4%2BNdiQ2gtWRiX912vHJZ2zoqIo8ic6attMdM2nsLwzjiGBw5JcIaZmjGy1v0MXneoMIMmgzJVAikFeJ9kRfipgY3odVz7E9BinE1H%2BY7QjYia8kDyUJThGR346t8BYtRS3EdjJfUmtjbpZpQdw2L7ZvQ3Yv8rCqXfqLzxGnpPGg9aslaRxu23DbyITykzJ%2Fz4lNzikMunXb4Xj0PKRDzHehTAvXNB2LMeOSdjkV6AG9uOO95hD%2F1UojSQEkk13afQ%2BWCp8A6LIYUWcz0lMrEfpDKC88qU4d0Vp7SN2Z%2BnxrlnkYNBvjPsiSIGvze8fVTdQXC45wbDKWC%2Fr%2BE5%2F3UNe6P7GRYMOaE5NgGOqUBdWGwBHZdY%2FyHk66NObLxCxGc2QkjUTWjWmCmLToJjDYqLF4ttB8nQ7MbjCGRRuq%2Fb3l4MfbEhDYGtCJk0UYg2CcEh6KfRH%2F8ywLaopynqHWOvE9FKCNDvEmgCX3swuBEh56oI0%2BU2yF7T%2Fugu8y606Xc7GQDDuIP5ZB70owb4JlJk9g%2F%2FQ0fLGH4l0xbsEfc1KfLPEkGuC5hVS2zwPD%2BXpdCjcGX&X-Amz-Signature=514e795c2dd33e6165c886e7fbd3343ea5df8e74ef3115d946fbe53d320bdb9a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UGF7TRF5%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T083157Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECgaCXVzLXdlc3QtMiJHMEUCIHMo9blQj9IfMAcVI6XXnyl714c%2FBSxPVlMJHck6uDbSAiEA7%2Bx1vEyu7u0T9SsnSb5kVUhb67JPlIbnvfA9yclSDWcqiAQI8f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIPuY7v%2BFpFba8LFmCrcA3thGByVzaGRmRtky5GiE1A0QxJUzTZLI1EKxILe0N0wJ6CUEtb%2BXWZK7FJ8jU6T3cjlVrr26blRqZZdVBRQOZK0M64D8lDMkna0fQ3lBGijD61Q9LAWylzjHRAdFMHSG08xB2VxI68WfTjl1LmEW3oFNB%2FEJglg4KdgiBplRFXnlagKxqIJJj5ftgMm0GtOgCYhrxTVyuADRF580lX5Pz%2FBXpqQV7jCeTtGO0W4s%2FFbV3%2FrVg2OVzVOrkk2aS5rdHPloql74ftdu8tY27aqbTBJo2S2wbzE4%2BNdiQ2gtWRiX912vHJZ2zoqIo8ic6attMdM2nsLwzjiGBw5JcIaZmjGy1v0MXneoMIMmgzJVAikFeJ9kRfipgY3odVz7E9BinE1H%2BY7QjYia8kDyUJThGR346t8BYtRS3EdjJfUmtjbpZpQdw2L7ZvQ3Yv8rCqXfqLzxGnpPGg9aslaRxu23DbyITykzJ%2Fz4lNzikMunXb4Xj0PKRDzHehTAvXNB2LMeOSdjkV6AG9uOO95hD%2F1UojSQEkk13afQ%2BWCp8A6LIYUWcz0lMrEfpDKC88qU4d0Vp7SN2Z%2BnxrlnkYNBvjPsiSIGvze8fVTdQXC45wbDKWC%2Fr%2BE5%2F3UNe6P7GRYMOaE5NgGOqUBdWGwBHZdY%2FyHk66NObLxCxGc2QkjUTWjWmCmLToJjDYqLF4ttB8nQ7MbjCGRRuq%2Fb3l4MfbEhDYGtCJk0UYg2CcEh6KfRH%2F8ywLaopynqHWOvE9FKCNDvEmgCX3swuBEh56oI0%2BU2yF7T%2Fugu8y606Xc7GQDDuIP5ZB70owb4JlJk9g%2F%2FQ0fLGH4l0xbsEfc1KfLPEkGuC5hVS2zwPD%2BXpdCjcGX&X-Amz-Signature=68d388d98c558d2d23a977c85b43e19041a2a6066308b90abd1fadcfca39eb9b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UGF7TRF5%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T083157Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECgaCXVzLXdlc3QtMiJHMEUCIHMo9blQj9IfMAcVI6XXnyl714c%2FBSxPVlMJHck6uDbSAiEA7%2Bx1vEyu7u0T9SsnSb5kVUhb67JPlIbnvfA9yclSDWcqiAQI8f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIPuY7v%2BFpFba8LFmCrcA3thGByVzaGRmRtky5GiE1A0QxJUzTZLI1EKxILe0N0wJ6CUEtb%2BXWZK7FJ8jU6T3cjlVrr26blRqZZdVBRQOZK0M64D8lDMkna0fQ3lBGijD61Q9LAWylzjHRAdFMHSG08xB2VxI68WfTjl1LmEW3oFNB%2FEJglg4KdgiBplRFXnlagKxqIJJj5ftgMm0GtOgCYhrxTVyuADRF580lX5Pz%2FBXpqQV7jCeTtGO0W4s%2FFbV3%2FrVg2OVzVOrkk2aS5rdHPloql74ftdu8tY27aqbTBJo2S2wbzE4%2BNdiQ2gtWRiX912vHJZ2zoqIo8ic6attMdM2nsLwzjiGBw5JcIaZmjGy1v0MXneoMIMmgzJVAikFeJ9kRfipgY3odVz7E9BinE1H%2BY7QjYia8kDyUJThGR346t8BYtRS3EdjJfUmtjbpZpQdw2L7ZvQ3Yv8rCqXfqLzxGnpPGg9aslaRxu23DbyITykzJ%2Fz4lNzikMunXb4Xj0PKRDzHehTAvXNB2LMeOSdjkV6AG9uOO95hD%2F1UojSQEkk13afQ%2BWCp8A6LIYUWcz0lMrEfpDKC88qU4d0Vp7SN2Z%2BnxrlnkYNBvjPsiSIGvze8fVTdQXC45wbDKWC%2Fr%2BE5%2F3UNe6P7GRYMOaE5NgGOqUBdWGwBHZdY%2FyHk66NObLxCxGc2QkjUTWjWmCmLToJjDYqLF4ttB8nQ7MbjCGRRuq%2Fb3l4MfbEhDYGtCJk0UYg2CcEh6KfRH%2F8ywLaopynqHWOvE9FKCNDvEmgCX3swuBEh56oI0%2BU2yF7T%2Fugu8y606Xc7GQDDuIP5ZB70owb4JlJk9g%2F%2FQ0fLGH4l0xbsEfc1KfLPEkGuC5hVS2zwPD%2BXpdCjcGX&X-Amz-Signature=71d64a35a720a0e78da4bbcf5f344c09408fa2606633007be4ed4e1e3a540908&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UGF7TRF5%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T083157Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECgaCXVzLXdlc3QtMiJHMEUCIHMo9blQj9IfMAcVI6XXnyl714c%2FBSxPVlMJHck6uDbSAiEA7%2Bx1vEyu7u0T9SsnSb5kVUhb67JPlIbnvfA9yclSDWcqiAQI8f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIPuY7v%2BFpFba8LFmCrcA3thGByVzaGRmRtky5GiE1A0QxJUzTZLI1EKxILe0N0wJ6CUEtb%2BXWZK7FJ8jU6T3cjlVrr26blRqZZdVBRQOZK0M64D8lDMkna0fQ3lBGijD61Q9LAWylzjHRAdFMHSG08xB2VxI68WfTjl1LmEW3oFNB%2FEJglg4KdgiBplRFXnlagKxqIJJj5ftgMm0GtOgCYhrxTVyuADRF580lX5Pz%2FBXpqQV7jCeTtGO0W4s%2FFbV3%2FrVg2OVzVOrkk2aS5rdHPloql74ftdu8tY27aqbTBJo2S2wbzE4%2BNdiQ2gtWRiX912vHJZ2zoqIo8ic6attMdM2nsLwzjiGBw5JcIaZmjGy1v0MXneoMIMmgzJVAikFeJ9kRfipgY3odVz7E9BinE1H%2BY7QjYia8kDyUJThGR346t8BYtRS3EdjJfUmtjbpZpQdw2L7ZvQ3Yv8rCqXfqLzxGnpPGg9aslaRxu23DbyITykzJ%2Fz4lNzikMunXb4Xj0PKRDzHehTAvXNB2LMeOSdjkV6AG9uOO95hD%2F1UojSQEkk13afQ%2BWCp8A6LIYUWcz0lMrEfpDKC88qU4d0Vp7SN2Z%2BnxrlnkYNBvjPsiSIGvze8fVTdQXC45wbDKWC%2Fr%2BE5%2F3UNe6P7GRYMOaE5NgGOqUBdWGwBHZdY%2FyHk66NObLxCxGc2QkjUTWjWmCmLToJjDYqLF4ttB8nQ7MbjCGRRuq%2Fb3l4MfbEhDYGtCJk0UYg2CcEh6KfRH%2F8ywLaopynqHWOvE9FKCNDvEmgCX3swuBEh56oI0%2BU2yF7T%2Fugu8y606Xc7GQDDuIP5ZB70owb4JlJk9g%2F%2FQ0fLGH4l0xbsEfc1KfLPEkGuC5hVS2zwPD%2BXpdCjcGX&X-Amz-Signature=0c7e49926bb62a0fecab26cf0fdf1acd1ca111aa3e9af386a34d3bcefb43e76b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UGF7TRF5%2F20261209%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261209T083157Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjECgaCXVzLXdlc3QtMiJHMEUCIHMo9blQj9IfMAcVI6XXnyl714c%2FBSxPVlMJHck6uDbSAiEA7%2Bx1vEyu7u0T9SsnSb5kVUhb67JPlIbnvfA9yclSDWcqiAQI8f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDIPuY7v%2BFpFba8LFmCrcA3thGByVzaGRmRtky5GiE1A0QxJUzTZLI1EKxILe0N0wJ6CUEtb%2BXWZK7FJ8jU6T3cjlVrr26blRqZZdVBRQOZK0M64D8lDMkna0fQ3lBGijD61Q9LAWylzjHRAdFMHSG08xB2VxI68WfTjl1LmEW3oFNB%2FEJglg4KdgiBplRFXnlagKxqIJJj5ftgMm0GtOgCYhrxTVyuADRF580lX5Pz%2FBXpqQV7jCeTtGO0W4s%2FFbV3%2FrVg2OVzVOrkk2aS5rdHPloql74ftdu8tY27aqbTBJo2S2wbzE4%2BNdiQ2gtWRiX912vHJZ2zoqIo8ic6attMdM2nsLwzjiGBw5JcIaZmjGy1v0MXneoMIMmgzJVAikFeJ9kRfipgY3odVz7E9BinE1H%2BY7QjYia8kDyUJThGR346t8BYtRS3EdjJfUmtjbpZpQdw2L7ZvQ3Yv8rCqXfqLzxGnpPGg9aslaRxu23DbyITykzJ%2Fz4lNzikMunXb4Xj0PKRDzHehTAvXNB2LMeOSdjkV6AG9uOO95hD%2F1UojSQEkk13afQ%2BWCp8A6LIYUWcz0lMrEfpDKC88qU4d0Vp7SN2Z%2BnxrlnkYNBvjPsiSIGvze8fVTdQXC45wbDKWC%2Fr%2BE5%2F3UNe6P7GRYMOaE5NgGOqUBdWGwBHZdY%2FyHk66NObLxCxGc2QkjUTWjWmCmLToJjDYqLF4ttB8nQ7MbjCGRRuq%2Fb3l4MfbEhDYGtCJk0UYg2CcEh6KfRH%2F8ywLaopynqHWOvE9FKCNDvEmgCX3swuBEh56oI0%2BU2yF7T%2Fugu8y606Xc7GQDDuIP5ZB70owb4JlJk9g%2F%2FQ0fLGH4l0xbsEfc1KfLPEkGuC5hVS2zwPD%2BXpdCjcGX&X-Amz-Signature=3c1b9297b58960c57549f58d312d98195d0d913c21071772e7459159f2313530&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
