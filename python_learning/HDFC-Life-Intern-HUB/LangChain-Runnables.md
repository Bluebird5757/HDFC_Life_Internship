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
fetched_at: '2026-12-12T12:57:34.660Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RBDVAQDQ%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T125729Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHUaCXVzLXdlc3QtMiJHMEUCIQC2gCv8ykHaTV5wV4UBlaJmvs8XjzYZkbN8dWuSv%2Fn38QIgCcB%2BRhn3k9BhJJG%2BuKjeUP6zCkd4Ll6D5lokd57wqVoq%2FwMIPRAAGgw2Mzc0MjMxODM4MDUiDGyMVVE9sf7DGK53%2ByrcA2B6mFO6agIm5NxOPzi%2Bmr1ZdIQlziTdMdwX%2FyT56hRxrRiaRxrlTDtij38cjLeeHCEZt2LPYZL1vxzXdgofKwyJTIA2iCZconbP9QtmhxKgZT1QU53Pfu3%2BLjWmz9gEj345Nwbr5cKI8Ynye3P6QPkwPNcjurbdkHZwHgFt1d4MdLgdf%2FphWQqe1FxnIxiJpvM9SUrzmzTK%2BQCR269yxSoNoYweJLouXfaGn%2BhBdfQzQeFrbymL3FsLeO2If8ZalMkZ%2BV85eeUfjSiLJJHCxreCHBQ%2BkVnlV3ShA%2FOCohXOn%2BQbDrw1trvYFlH7%2B6w%2BPUF0FLgN0ft%2FhqNYjlri9fGjRGvjljFtPLqKWTZTOOL3wdDfbgRvzeasDrRVY1HV4WkAUoGYqM90wYfKVcbi90ohf79XVDClJNNUkRkmPo4yPhk9X9vX%2BF%2Bd6xHWmFujudWjV9PwHTToJBEl2TT%2BErSvMMHYEeCMP2jmXSFHXb9ZlNc71H25lHjtCiAFdxJm3iOgloyynMkUKxUZmn0vPjT0lzsr2c41UKRsYgatHXCPsQOfOBH%2BBb66URxPMme4%2FM99%2FPhnmgebNPdYTO%2F1k4TjW0es%2B2L1olWvK7VPDNP6KWTmmb8oNMGm%2FxpDMLOC9dgGOqUBRgapR0p2cG6YnEuVYdkw6sfeRDqWTWIUwAf1NloMhS5I74qnUXmtUWrDdw0LGas5kIZ14AD45MToffmUheeqTm42ThN3Go1s%2Bc6UKi%2B6kxIVgowhVnf%2FDe67tJrhC21JKlokzGeKCR1PblpSDn12NJsqYsdEDf1azdE11XJ5qHS1fes6stEeCFcuR97lDjcVg1JnsUc62dUNDvEBRo1f6UlvWbP8&X-Amz-Signature=366e750715f94576ab83304d9b25c617ae19d4ba5c656bbd0b587cece050ebf3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=49ac32e6c287371b&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RBDVAQDQ%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T125729Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHUaCXVzLXdlc3QtMiJHMEUCIQC2gCv8ykHaTV5wV4UBlaJmvs8XjzYZkbN8dWuSv%2Fn38QIgCcB%2BRhn3k9BhJJG%2BuKjeUP6zCkd4Ll6D5lokd57wqVoq%2FwMIPRAAGgw2Mzc0MjMxODM4MDUiDGyMVVE9sf7DGK53%2ByrcA2B6mFO6agIm5NxOPzi%2Bmr1ZdIQlziTdMdwX%2FyT56hRxrRiaRxrlTDtij38cjLeeHCEZt2LPYZL1vxzXdgofKwyJTIA2iCZconbP9QtmhxKgZT1QU53Pfu3%2BLjWmz9gEj345Nwbr5cKI8Ynye3P6QPkwPNcjurbdkHZwHgFt1d4MdLgdf%2FphWQqe1FxnIxiJpvM9SUrzmzTK%2BQCR269yxSoNoYweJLouXfaGn%2BhBdfQzQeFrbymL3FsLeO2If8ZalMkZ%2BV85eeUfjSiLJJHCxreCHBQ%2BkVnlV3ShA%2FOCohXOn%2BQbDrw1trvYFlH7%2B6w%2BPUF0FLgN0ft%2FhqNYjlri9fGjRGvjljFtPLqKWTZTOOL3wdDfbgRvzeasDrRVY1HV4WkAUoGYqM90wYfKVcbi90ohf79XVDClJNNUkRkmPo4yPhk9X9vX%2BF%2Bd6xHWmFujudWjV9PwHTToJBEl2TT%2BErSvMMHYEeCMP2jmXSFHXb9ZlNc71H25lHjtCiAFdxJm3iOgloyynMkUKxUZmn0vPjT0lzsr2c41UKRsYgatHXCPsQOfOBH%2BBb66URxPMme4%2FM99%2FPhnmgebNPdYTO%2F1k4TjW0es%2B2L1olWvK7VPDNP6KWTmmb8oNMGm%2FxpDMLOC9dgGOqUBRgapR0p2cG6YnEuVYdkw6sfeRDqWTWIUwAf1NloMhS5I74qnUXmtUWrDdw0LGas5kIZ14AD45MToffmUheeqTm42ThN3Go1s%2Bc6UKi%2B6kxIVgowhVnf%2FDe67tJrhC21JKlokzGeKCR1PblpSDn12NJsqYsdEDf1azdE11XJ5qHS1fes6stEeCFcuR97lDjcVg1JnsUc62dUNDvEBRo1f6UlvWbP8&X-Amz-Signature=01ae0d68316bb8c0649b7cbe02fded8d277cbc719fa553908dd4dfdd512e6e72&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ea31c5d7044c7765&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RBDVAQDQ%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T125729Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHUaCXVzLXdlc3QtMiJHMEUCIQC2gCv8ykHaTV5wV4UBlaJmvs8XjzYZkbN8dWuSv%2Fn38QIgCcB%2BRhn3k9BhJJG%2BuKjeUP6zCkd4Ll6D5lokd57wqVoq%2FwMIPRAAGgw2Mzc0MjMxODM4MDUiDGyMVVE9sf7DGK53%2ByrcA2B6mFO6agIm5NxOPzi%2Bmr1ZdIQlziTdMdwX%2FyT56hRxrRiaRxrlTDtij38cjLeeHCEZt2LPYZL1vxzXdgofKwyJTIA2iCZconbP9QtmhxKgZT1QU53Pfu3%2BLjWmz9gEj345Nwbr5cKI8Ynye3P6QPkwPNcjurbdkHZwHgFt1d4MdLgdf%2FphWQqe1FxnIxiJpvM9SUrzmzTK%2BQCR269yxSoNoYweJLouXfaGn%2BhBdfQzQeFrbymL3FsLeO2If8ZalMkZ%2BV85eeUfjSiLJJHCxreCHBQ%2BkVnlV3ShA%2FOCohXOn%2BQbDrw1trvYFlH7%2B6w%2BPUF0FLgN0ft%2FhqNYjlri9fGjRGvjljFtPLqKWTZTOOL3wdDfbgRvzeasDrRVY1HV4WkAUoGYqM90wYfKVcbi90ohf79XVDClJNNUkRkmPo4yPhk9X9vX%2BF%2Bd6xHWmFujudWjV9PwHTToJBEl2TT%2BErSvMMHYEeCMP2jmXSFHXb9ZlNc71H25lHjtCiAFdxJm3iOgloyynMkUKxUZmn0vPjT0lzsr2c41UKRsYgatHXCPsQOfOBH%2BBb66URxPMme4%2FM99%2FPhnmgebNPdYTO%2F1k4TjW0es%2B2L1olWvK7VPDNP6KWTmmb8oNMGm%2FxpDMLOC9dgGOqUBRgapR0p2cG6YnEuVYdkw6sfeRDqWTWIUwAf1NloMhS5I74qnUXmtUWrDdw0LGas5kIZ14AD45MToffmUheeqTm42ThN3Go1s%2Bc6UKi%2B6kxIVgowhVnf%2FDe67tJrhC21JKlokzGeKCR1PblpSDn12NJsqYsdEDf1azdE11XJ5qHS1fes6stEeCFcuR97lDjcVg1JnsUc62dUNDvEBRo1f6UlvWbP8&X-Amz-Signature=ee23e2acb72713ee028934e83df98355192da53fccda66b10131ba7066b6e91e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=eceb71134287bc61&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RBDVAQDQ%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T125729Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHUaCXVzLXdlc3QtMiJHMEUCIQC2gCv8ykHaTV5wV4UBlaJmvs8XjzYZkbN8dWuSv%2Fn38QIgCcB%2BRhn3k9BhJJG%2BuKjeUP6zCkd4Ll6D5lokd57wqVoq%2FwMIPRAAGgw2Mzc0MjMxODM4MDUiDGyMVVE9sf7DGK53%2ByrcA2B6mFO6agIm5NxOPzi%2Bmr1ZdIQlziTdMdwX%2FyT56hRxrRiaRxrlTDtij38cjLeeHCEZt2LPYZL1vxzXdgofKwyJTIA2iCZconbP9QtmhxKgZT1QU53Pfu3%2BLjWmz9gEj345Nwbr5cKI8Ynye3P6QPkwPNcjurbdkHZwHgFt1d4MdLgdf%2FphWQqe1FxnIxiJpvM9SUrzmzTK%2BQCR269yxSoNoYweJLouXfaGn%2BhBdfQzQeFrbymL3FsLeO2If8ZalMkZ%2BV85eeUfjSiLJJHCxreCHBQ%2BkVnlV3ShA%2FOCohXOn%2BQbDrw1trvYFlH7%2B6w%2BPUF0FLgN0ft%2FhqNYjlri9fGjRGvjljFtPLqKWTZTOOL3wdDfbgRvzeasDrRVY1HV4WkAUoGYqM90wYfKVcbi90ohf79XVDClJNNUkRkmPo4yPhk9X9vX%2BF%2Bd6xHWmFujudWjV9PwHTToJBEl2TT%2BErSvMMHYEeCMP2jmXSFHXb9ZlNc71H25lHjtCiAFdxJm3iOgloyynMkUKxUZmn0vPjT0lzsr2c41UKRsYgatHXCPsQOfOBH%2BBb66URxPMme4%2FM99%2FPhnmgebNPdYTO%2F1k4TjW0es%2B2L1olWvK7VPDNP6KWTmmb8oNMGm%2FxpDMLOC9dgGOqUBRgapR0p2cG6YnEuVYdkw6sfeRDqWTWIUwAf1NloMhS5I74qnUXmtUWrDdw0LGas5kIZ14AD45MToffmUheeqTm42ThN3Go1s%2Bc6UKi%2B6kxIVgowhVnf%2FDe67tJrhC21JKlokzGeKCR1PblpSDn12NJsqYsdEDf1azdE11XJ5qHS1fes6stEeCFcuR97lDjcVg1JnsUc62dUNDvEBRo1f6UlvWbP8&X-Amz-Signature=7039732246187eb2c2ab71abe084a69de4a18bab82ff8dd96b819ed029a61685&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=19a3b5768de44324&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RBDVAQDQ%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T125729Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHUaCXVzLXdlc3QtMiJHMEUCIQC2gCv8ykHaTV5wV4UBlaJmvs8XjzYZkbN8dWuSv%2Fn38QIgCcB%2BRhn3k9BhJJG%2BuKjeUP6zCkd4Ll6D5lokd57wqVoq%2FwMIPRAAGgw2Mzc0MjMxODM4MDUiDGyMVVE9sf7DGK53%2ByrcA2B6mFO6agIm5NxOPzi%2Bmr1ZdIQlziTdMdwX%2FyT56hRxrRiaRxrlTDtij38cjLeeHCEZt2LPYZL1vxzXdgofKwyJTIA2iCZconbP9QtmhxKgZT1QU53Pfu3%2BLjWmz9gEj345Nwbr5cKI8Ynye3P6QPkwPNcjurbdkHZwHgFt1d4MdLgdf%2FphWQqe1FxnIxiJpvM9SUrzmzTK%2BQCR269yxSoNoYweJLouXfaGn%2BhBdfQzQeFrbymL3FsLeO2If8ZalMkZ%2BV85eeUfjSiLJJHCxreCHBQ%2BkVnlV3ShA%2FOCohXOn%2BQbDrw1trvYFlH7%2B6w%2BPUF0FLgN0ft%2FhqNYjlri9fGjRGvjljFtPLqKWTZTOOL3wdDfbgRvzeasDrRVY1HV4WkAUoGYqM90wYfKVcbi90ohf79XVDClJNNUkRkmPo4yPhk9X9vX%2BF%2Bd6xHWmFujudWjV9PwHTToJBEl2TT%2BErSvMMHYEeCMP2jmXSFHXb9ZlNc71H25lHjtCiAFdxJm3iOgloyynMkUKxUZmn0vPjT0lzsr2c41UKRsYgatHXCPsQOfOBH%2BBb66URxPMme4%2FM99%2FPhnmgebNPdYTO%2F1k4TjW0es%2B2L1olWvK7VPDNP6KWTmmb8oNMGm%2FxpDMLOC9dgGOqUBRgapR0p2cG6YnEuVYdkw6sfeRDqWTWIUwAf1NloMhS5I74qnUXmtUWrDdw0LGas5kIZ14AD45MToffmUheeqTm42ThN3Go1s%2Bc6UKi%2B6kxIVgowhVnf%2FDe67tJrhC21JKlokzGeKCR1PblpSDn12NJsqYsdEDf1azdE11XJ5qHS1fes6stEeCFcuR97lDjcVg1JnsUc62dUNDvEBRo1f6UlvWbP8&X-Amz-Signature=d2257a360d9326fe4e46e50511330e0671951b9db7b4516054622407310cbc15&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=cbbcc82a634b9558&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RBDVAQDQ%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T125729Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHUaCXVzLXdlc3QtMiJHMEUCIQC2gCv8ykHaTV5wV4UBlaJmvs8XjzYZkbN8dWuSv%2Fn38QIgCcB%2BRhn3k9BhJJG%2BuKjeUP6zCkd4Ll6D5lokd57wqVoq%2FwMIPRAAGgw2Mzc0MjMxODM4MDUiDGyMVVE9sf7DGK53%2ByrcA2B6mFO6agIm5NxOPzi%2Bmr1ZdIQlziTdMdwX%2FyT56hRxrRiaRxrlTDtij38cjLeeHCEZt2LPYZL1vxzXdgofKwyJTIA2iCZconbP9QtmhxKgZT1QU53Pfu3%2BLjWmz9gEj345Nwbr5cKI8Ynye3P6QPkwPNcjurbdkHZwHgFt1d4MdLgdf%2FphWQqe1FxnIxiJpvM9SUrzmzTK%2BQCR269yxSoNoYweJLouXfaGn%2BhBdfQzQeFrbymL3FsLeO2If8ZalMkZ%2BV85eeUfjSiLJJHCxreCHBQ%2BkVnlV3ShA%2FOCohXOn%2BQbDrw1trvYFlH7%2B6w%2BPUF0FLgN0ft%2FhqNYjlri9fGjRGvjljFtPLqKWTZTOOL3wdDfbgRvzeasDrRVY1HV4WkAUoGYqM90wYfKVcbi90ohf79XVDClJNNUkRkmPo4yPhk9X9vX%2BF%2Bd6xHWmFujudWjV9PwHTToJBEl2TT%2BErSvMMHYEeCMP2jmXSFHXb9ZlNc71H25lHjtCiAFdxJm3iOgloyynMkUKxUZmn0vPjT0lzsr2c41UKRsYgatHXCPsQOfOBH%2BBb66URxPMme4%2FM99%2FPhnmgebNPdYTO%2F1k4TjW0es%2B2L1olWvK7VPDNP6KWTmmb8oNMGm%2FxpDMLOC9dgGOqUBRgapR0p2cG6YnEuVYdkw6sfeRDqWTWIUwAf1NloMhS5I74qnUXmtUWrDdw0LGas5kIZ14AD45MToffmUheeqTm42ThN3Go1s%2Bc6UKi%2B6kxIVgowhVnf%2FDe67tJrhC21JKlokzGeKCR1PblpSDn12NJsqYsdEDf1azdE11XJ5qHS1fes6stEeCFcuR97lDjcVg1JnsUc62dUNDvEBRo1f6UlvWbP8&X-Amz-Signature=cc6b7d23738ef789038e398b784c004b4ac9125095b38510cbf0491d9f09c795&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=64877b39735dea63&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RBDVAQDQ%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T125729Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHUaCXVzLXdlc3QtMiJHMEUCIQC2gCv8ykHaTV5wV4UBlaJmvs8XjzYZkbN8dWuSv%2Fn38QIgCcB%2BRhn3k9BhJJG%2BuKjeUP6zCkd4Ll6D5lokd57wqVoq%2FwMIPRAAGgw2Mzc0MjMxODM4MDUiDGyMVVE9sf7DGK53%2ByrcA2B6mFO6agIm5NxOPzi%2Bmr1ZdIQlziTdMdwX%2FyT56hRxrRiaRxrlTDtij38cjLeeHCEZt2LPYZL1vxzXdgofKwyJTIA2iCZconbP9QtmhxKgZT1QU53Pfu3%2BLjWmz9gEj345Nwbr5cKI8Ynye3P6QPkwPNcjurbdkHZwHgFt1d4MdLgdf%2FphWQqe1FxnIxiJpvM9SUrzmzTK%2BQCR269yxSoNoYweJLouXfaGn%2BhBdfQzQeFrbymL3FsLeO2If8ZalMkZ%2BV85eeUfjSiLJJHCxreCHBQ%2BkVnlV3ShA%2FOCohXOn%2BQbDrw1trvYFlH7%2B6w%2BPUF0FLgN0ft%2FhqNYjlri9fGjRGvjljFtPLqKWTZTOOL3wdDfbgRvzeasDrRVY1HV4WkAUoGYqM90wYfKVcbi90ohf79XVDClJNNUkRkmPo4yPhk9X9vX%2BF%2Bd6xHWmFujudWjV9PwHTToJBEl2TT%2BErSvMMHYEeCMP2jmXSFHXb9ZlNc71H25lHjtCiAFdxJm3iOgloyynMkUKxUZmn0vPjT0lzsr2c41UKRsYgatHXCPsQOfOBH%2BBb66URxPMme4%2FM99%2FPhnmgebNPdYTO%2F1k4TjW0es%2B2L1olWvK7VPDNP6KWTmmb8oNMGm%2FxpDMLOC9dgGOqUBRgapR0p2cG6YnEuVYdkw6sfeRDqWTWIUwAf1NloMhS5I74qnUXmtUWrDdw0LGas5kIZ14AD45MToffmUheeqTm42ThN3Go1s%2Bc6UKi%2B6kxIVgowhVnf%2FDe67tJrhC21JKlokzGeKCR1PblpSDn12NJsqYsdEDf1azdE11XJ5qHS1fes6stEeCFcuR97lDjcVg1JnsUc62dUNDvEBRo1f6UlvWbP8&X-Amz-Signature=56dbb020211b6bd3c117081f8462d3ad1ca8dddd97ecd79bd68ae197cc611b3e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0a0b2011ad856505&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RBDVAQDQ%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T125729Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHUaCXVzLXdlc3QtMiJHMEUCIQC2gCv8ykHaTV5wV4UBlaJmvs8XjzYZkbN8dWuSv%2Fn38QIgCcB%2BRhn3k9BhJJG%2BuKjeUP6zCkd4Ll6D5lokd57wqVoq%2FwMIPRAAGgw2Mzc0MjMxODM4MDUiDGyMVVE9sf7DGK53%2ByrcA2B6mFO6agIm5NxOPzi%2Bmr1ZdIQlziTdMdwX%2FyT56hRxrRiaRxrlTDtij38cjLeeHCEZt2LPYZL1vxzXdgofKwyJTIA2iCZconbP9QtmhxKgZT1QU53Pfu3%2BLjWmz9gEj345Nwbr5cKI8Ynye3P6QPkwPNcjurbdkHZwHgFt1d4MdLgdf%2FphWQqe1FxnIxiJpvM9SUrzmzTK%2BQCR269yxSoNoYweJLouXfaGn%2BhBdfQzQeFrbymL3FsLeO2If8ZalMkZ%2BV85eeUfjSiLJJHCxreCHBQ%2BkVnlV3ShA%2FOCohXOn%2BQbDrw1trvYFlH7%2B6w%2BPUF0FLgN0ft%2FhqNYjlri9fGjRGvjljFtPLqKWTZTOOL3wdDfbgRvzeasDrRVY1HV4WkAUoGYqM90wYfKVcbi90ohf79XVDClJNNUkRkmPo4yPhk9X9vX%2BF%2Bd6xHWmFujudWjV9PwHTToJBEl2TT%2BErSvMMHYEeCMP2jmXSFHXb9ZlNc71H25lHjtCiAFdxJm3iOgloyynMkUKxUZmn0vPjT0lzsr2c41UKRsYgatHXCPsQOfOBH%2BBb66URxPMme4%2FM99%2FPhnmgebNPdYTO%2F1k4TjW0es%2B2L1olWvK7VPDNP6KWTmmb8oNMGm%2FxpDMLOC9dgGOqUBRgapR0p2cG6YnEuVYdkw6sfeRDqWTWIUwAf1NloMhS5I74qnUXmtUWrDdw0LGas5kIZ14AD45MToffmUheeqTm42ThN3Go1s%2Bc6UKi%2B6kxIVgowhVnf%2FDe67tJrhC21JKlokzGeKCR1PblpSDn12NJsqYsdEDf1azdE11XJ5qHS1fes6stEeCFcuR97lDjcVg1JnsUc62dUNDvEBRo1f6UlvWbP8&X-Amz-Signature=48ca1e528d3ffddf586d4e10d1515c766b4cbc5e9bd60492daf667dd04c8b457&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=75b1de6d0368ef3b&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RBDVAQDQ%2F20261212%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261212T125729Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHUaCXVzLXdlc3QtMiJHMEUCIQC2gCv8ykHaTV5wV4UBlaJmvs8XjzYZkbN8dWuSv%2Fn38QIgCcB%2BRhn3k9BhJJG%2BuKjeUP6zCkd4Ll6D5lokd57wqVoq%2FwMIPRAAGgw2Mzc0MjMxODM4MDUiDGyMVVE9sf7DGK53%2ByrcA2B6mFO6agIm5NxOPzi%2Bmr1ZdIQlziTdMdwX%2FyT56hRxrRiaRxrlTDtij38cjLeeHCEZt2LPYZL1vxzXdgofKwyJTIA2iCZconbP9QtmhxKgZT1QU53Pfu3%2BLjWmz9gEj345Nwbr5cKI8Ynye3P6QPkwPNcjurbdkHZwHgFt1d4MdLgdf%2FphWQqe1FxnIxiJpvM9SUrzmzTK%2BQCR269yxSoNoYweJLouXfaGn%2BhBdfQzQeFrbymL3FsLeO2If8ZalMkZ%2BV85eeUfjSiLJJHCxreCHBQ%2BkVnlV3ShA%2FOCohXOn%2BQbDrw1trvYFlH7%2B6w%2BPUF0FLgN0ft%2FhqNYjlri9fGjRGvjljFtPLqKWTZTOOL3wdDfbgRvzeasDrRVY1HV4WkAUoGYqM90wYfKVcbi90ohf79XVDClJNNUkRkmPo4yPhk9X9vX%2BF%2Bd6xHWmFujudWjV9PwHTToJBEl2TT%2BErSvMMHYEeCMP2jmXSFHXb9ZlNc71H25lHjtCiAFdxJm3iOgloyynMkUKxUZmn0vPjT0lzsr2c41UKRsYgatHXCPsQOfOBH%2BBb66URxPMme4%2FM99%2FPhnmgebNPdYTO%2F1k4TjW0es%2B2L1olWvK7VPDNP6KWTmmb8oNMGm%2FxpDMLOC9dgGOqUBRgapR0p2cG6YnEuVYdkw6sfeRDqWTWIUwAf1NloMhS5I74qnUXmtUWrDdw0LGas5kIZ14AD45MToffmUheeqTm42ThN3Go1s%2Bc6UKi%2B6kxIVgowhVnf%2FDe67tJrhC21JKlokzGeKCR1PblpSDn12NJsqYsdEDf1azdE11XJ5qHS1fes6stEeCFcuR97lDjcVg1JnsUc62dUNDvEBRo1f6UlvWbP8&X-Amz-Signature=8afa0435a20cc99fcbe0571527a64a535ec2005b77b0e1bba1828628f2c5e5fb&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ad99934f57b274ca&x-notion-source=api)
