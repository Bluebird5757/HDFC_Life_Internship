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
fetched_at: '2026-12-23T03:59:29.793Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46675TAOFR7%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T035923Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIQDpZr53EtixjBRaY%2BWze3ZDmU5ZLQ1Da8jIgc52hIV9HQIgDvvI8N%2FF0XG%2Fk70Xo1kiTU9obxidRiLMHL9wHi0gsRAqjgQIPBAAGgw2Mzc0MjMxODM4MDUiDAX0M%2BAyhf4lFr%2F%2BxCrrA5IYeE2sxUA6yKv4KvphcANdfLDuqGdCPmUmpmZcISYOrhOcZJQk7S3mC78DHIJeEUrjJQMDy2V2dN5w3kW7rd1rTuS%2FHW0%2B97CrKqDnIrU%2BSmJoF7LXvzm%2BbnA%2Bou2j%2FA3z3T%2BsQ0xh8n%2FqOKHqWEDX7LtKMpbIEDrizmE1PV3CikkwVNm18nvXOwhMRpps3lgY48FWkdMusxrWqKPd8K99xjUw3c%2FnA%2FCCwlALIrI%2FniF6ovIYj8264Io0ysxMdKDi7pYJTXgYB05LN3oHNMpkqnekHXnQlmvjClKBtWrKpumV%2BMwD5NLzGKrTOCGVCvxPthYXcrO2Nnrrf7qVzEIkPFqjpP7WCPY%2FgsODal6NZz9uGVHqDiQSb1Wu%2F9pSjLbY9%2FugDRUTugj2V1FciSVBIWJd0GosK9iKxdXCwdiqgW%2BLer7O87%2FgVHGdgtWuMo5V7ZhBhZQvtpVgSlN0R67qydL3ErKF%2FEmKVwjuetDnti%2BZuk4KxfEnXaZNcCrzYJvhgwfHfFsd%2BIWsNVA5qa%2BMPyS46Hkwr%2BloiY2M72Pxo%2BCBzoo4Mt%2FtMhqUuPF1ZI%2BSGyKA9XFxqv1UWOU0sf99AZrLSajbqT1q67pWEeg0H25kbicZus80L8DRwE7baABrjjrVtmQe9sw6MNyJrdkGOpYBYxlGP9aMJhUhi7dxLvtpdHW2fTwtZFBeCtViWZdOZgDT7nu0rr0%2FWWU2wVTWkM17ZXqlL1oxadX2F7xzHnUq7oe%2Fil5yBZBALuuduhZ%2BK8AwfnNUk8oKj5IAVVG4i2OauVq5ED6EQRYMKthnowkykHT40v%2BzrcwoMQxhWDFnu02zCyL3SNDKiO%2Fl2G47URSol9ND3PmE&X-Amz-Signature=fb66555d0c793117a438a548ba971ba47d0466e96dea7ed2253e3109a2638e3d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=739e660b56f71599&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46675TAOFR7%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T035923Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIQDpZr53EtixjBRaY%2BWze3ZDmU5ZLQ1Da8jIgc52hIV9HQIgDvvI8N%2FF0XG%2Fk70Xo1kiTU9obxidRiLMHL9wHi0gsRAqjgQIPBAAGgw2Mzc0MjMxODM4MDUiDAX0M%2BAyhf4lFr%2F%2BxCrrA5IYeE2sxUA6yKv4KvphcANdfLDuqGdCPmUmpmZcISYOrhOcZJQk7S3mC78DHIJeEUrjJQMDy2V2dN5w3kW7rd1rTuS%2FHW0%2B97CrKqDnIrU%2BSmJoF7LXvzm%2BbnA%2Bou2j%2FA3z3T%2BsQ0xh8n%2FqOKHqWEDX7LtKMpbIEDrizmE1PV3CikkwVNm18nvXOwhMRpps3lgY48FWkdMusxrWqKPd8K99xjUw3c%2FnA%2FCCwlALIrI%2FniF6ovIYj8264Io0ysxMdKDi7pYJTXgYB05LN3oHNMpkqnekHXnQlmvjClKBtWrKpumV%2BMwD5NLzGKrTOCGVCvxPthYXcrO2Nnrrf7qVzEIkPFqjpP7WCPY%2FgsODal6NZz9uGVHqDiQSb1Wu%2F9pSjLbY9%2FugDRUTugj2V1FciSVBIWJd0GosK9iKxdXCwdiqgW%2BLer7O87%2FgVHGdgtWuMo5V7ZhBhZQvtpVgSlN0R67qydL3ErKF%2FEmKVwjuetDnti%2BZuk4KxfEnXaZNcCrzYJvhgwfHfFsd%2BIWsNVA5qa%2BMPyS46Hkwr%2BloiY2M72Pxo%2BCBzoo4Mt%2FtMhqUuPF1ZI%2BSGyKA9XFxqv1UWOU0sf99AZrLSajbqT1q67pWEeg0H25kbicZus80L8DRwE7baABrjjrVtmQe9sw6MNyJrdkGOpYBYxlGP9aMJhUhi7dxLvtpdHW2fTwtZFBeCtViWZdOZgDT7nu0rr0%2FWWU2wVTWkM17ZXqlL1oxadX2F7xzHnUq7oe%2Fil5yBZBALuuduhZ%2BK8AwfnNUk8oKj5IAVVG4i2OauVq5ED6EQRYMKthnowkykHT40v%2BzrcwoMQxhWDFnu02zCyL3SNDKiO%2Fl2G47URSol9ND3PmE&X-Amz-Signature=00c03d0f52050100b08adc90caea16a575868eac5d8b7b4e07429ee6f4771464&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3bc263d83c47d645&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46675TAOFR7%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T035923Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIQDpZr53EtixjBRaY%2BWze3ZDmU5ZLQ1Da8jIgc52hIV9HQIgDvvI8N%2FF0XG%2Fk70Xo1kiTU9obxidRiLMHL9wHi0gsRAqjgQIPBAAGgw2Mzc0MjMxODM4MDUiDAX0M%2BAyhf4lFr%2F%2BxCrrA5IYeE2sxUA6yKv4KvphcANdfLDuqGdCPmUmpmZcISYOrhOcZJQk7S3mC78DHIJeEUrjJQMDy2V2dN5w3kW7rd1rTuS%2FHW0%2B97CrKqDnIrU%2BSmJoF7LXvzm%2BbnA%2Bou2j%2FA3z3T%2BsQ0xh8n%2FqOKHqWEDX7LtKMpbIEDrizmE1PV3CikkwVNm18nvXOwhMRpps3lgY48FWkdMusxrWqKPd8K99xjUw3c%2FnA%2FCCwlALIrI%2FniF6ovIYj8264Io0ysxMdKDi7pYJTXgYB05LN3oHNMpkqnekHXnQlmvjClKBtWrKpumV%2BMwD5NLzGKrTOCGVCvxPthYXcrO2Nnrrf7qVzEIkPFqjpP7WCPY%2FgsODal6NZz9uGVHqDiQSb1Wu%2F9pSjLbY9%2FugDRUTugj2V1FciSVBIWJd0GosK9iKxdXCwdiqgW%2BLer7O87%2FgVHGdgtWuMo5V7ZhBhZQvtpVgSlN0R67qydL3ErKF%2FEmKVwjuetDnti%2BZuk4KxfEnXaZNcCrzYJvhgwfHfFsd%2BIWsNVA5qa%2BMPyS46Hkwr%2BloiY2M72Pxo%2BCBzoo4Mt%2FtMhqUuPF1ZI%2BSGyKA9XFxqv1UWOU0sf99AZrLSajbqT1q67pWEeg0H25kbicZus80L8DRwE7baABrjjrVtmQe9sw6MNyJrdkGOpYBYxlGP9aMJhUhi7dxLvtpdHW2fTwtZFBeCtViWZdOZgDT7nu0rr0%2FWWU2wVTWkM17ZXqlL1oxadX2F7xzHnUq7oe%2Fil5yBZBALuuduhZ%2BK8AwfnNUk8oKj5IAVVG4i2OauVq5ED6EQRYMKthnowkykHT40v%2BzrcwoMQxhWDFnu02zCyL3SNDKiO%2Fl2G47URSol9ND3PmE&X-Amz-Signature=3c69ab9f81e567eea54f77325f7067085389668c3950dd82f3ff400266bd2d3f&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=35c4c961f26a62a4&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46675TAOFR7%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T035923Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIQDpZr53EtixjBRaY%2BWze3ZDmU5ZLQ1Da8jIgc52hIV9HQIgDvvI8N%2FF0XG%2Fk70Xo1kiTU9obxidRiLMHL9wHi0gsRAqjgQIPBAAGgw2Mzc0MjMxODM4MDUiDAX0M%2BAyhf4lFr%2F%2BxCrrA5IYeE2sxUA6yKv4KvphcANdfLDuqGdCPmUmpmZcISYOrhOcZJQk7S3mC78DHIJeEUrjJQMDy2V2dN5w3kW7rd1rTuS%2FHW0%2B97CrKqDnIrU%2BSmJoF7LXvzm%2BbnA%2Bou2j%2FA3z3T%2BsQ0xh8n%2FqOKHqWEDX7LtKMpbIEDrizmE1PV3CikkwVNm18nvXOwhMRpps3lgY48FWkdMusxrWqKPd8K99xjUw3c%2FnA%2FCCwlALIrI%2FniF6ovIYj8264Io0ysxMdKDi7pYJTXgYB05LN3oHNMpkqnekHXnQlmvjClKBtWrKpumV%2BMwD5NLzGKrTOCGVCvxPthYXcrO2Nnrrf7qVzEIkPFqjpP7WCPY%2FgsODal6NZz9uGVHqDiQSb1Wu%2F9pSjLbY9%2FugDRUTugj2V1FciSVBIWJd0GosK9iKxdXCwdiqgW%2BLer7O87%2FgVHGdgtWuMo5V7ZhBhZQvtpVgSlN0R67qydL3ErKF%2FEmKVwjuetDnti%2BZuk4KxfEnXaZNcCrzYJvhgwfHfFsd%2BIWsNVA5qa%2BMPyS46Hkwr%2BloiY2M72Pxo%2BCBzoo4Mt%2FtMhqUuPF1ZI%2BSGyKA9XFxqv1UWOU0sf99AZrLSajbqT1q67pWEeg0H25kbicZus80L8DRwE7baABrjjrVtmQe9sw6MNyJrdkGOpYBYxlGP9aMJhUhi7dxLvtpdHW2fTwtZFBeCtViWZdOZgDT7nu0rr0%2FWWU2wVTWkM17ZXqlL1oxadX2F7xzHnUq7oe%2Fil5yBZBALuuduhZ%2BK8AwfnNUk8oKj5IAVVG4i2OauVq5ED6EQRYMKthnowkykHT40v%2BzrcwoMQxhWDFnu02zCyL3SNDKiO%2Fl2G47URSol9ND3PmE&X-Amz-Signature=951152e34f840e7d5a5cb7500b256bc4b6660de8579a2fbe9d3c35b1f3ebffc8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6bd00979deb0cf33&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46675TAOFR7%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T035923Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIQDpZr53EtixjBRaY%2BWze3ZDmU5ZLQ1Da8jIgc52hIV9HQIgDvvI8N%2FF0XG%2Fk70Xo1kiTU9obxidRiLMHL9wHi0gsRAqjgQIPBAAGgw2Mzc0MjMxODM4MDUiDAX0M%2BAyhf4lFr%2F%2BxCrrA5IYeE2sxUA6yKv4KvphcANdfLDuqGdCPmUmpmZcISYOrhOcZJQk7S3mC78DHIJeEUrjJQMDy2V2dN5w3kW7rd1rTuS%2FHW0%2B97CrKqDnIrU%2BSmJoF7LXvzm%2BbnA%2Bou2j%2FA3z3T%2BsQ0xh8n%2FqOKHqWEDX7LtKMpbIEDrizmE1PV3CikkwVNm18nvXOwhMRpps3lgY48FWkdMusxrWqKPd8K99xjUw3c%2FnA%2FCCwlALIrI%2FniF6ovIYj8264Io0ysxMdKDi7pYJTXgYB05LN3oHNMpkqnekHXnQlmvjClKBtWrKpumV%2BMwD5NLzGKrTOCGVCvxPthYXcrO2Nnrrf7qVzEIkPFqjpP7WCPY%2FgsODal6NZz9uGVHqDiQSb1Wu%2F9pSjLbY9%2FugDRUTugj2V1FciSVBIWJd0GosK9iKxdXCwdiqgW%2BLer7O87%2FgVHGdgtWuMo5V7ZhBhZQvtpVgSlN0R67qydL3ErKF%2FEmKVwjuetDnti%2BZuk4KxfEnXaZNcCrzYJvhgwfHfFsd%2BIWsNVA5qa%2BMPyS46Hkwr%2BloiY2M72Pxo%2BCBzoo4Mt%2FtMhqUuPF1ZI%2BSGyKA9XFxqv1UWOU0sf99AZrLSajbqT1q67pWEeg0H25kbicZus80L8DRwE7baABrjjrVtmQe9sw6MNyJrdkGOpYBYxlGP9aMJhUhi7dxLvtpdHW2fTwtZFBeCtViWZdOZgDT7nu0rr0%2FWWU2wVTWkM17ZXqlL1oxadX2F7xzHnUq7oe%2Fil5yBZBALuuduhZ%2BK8AwfnNUk8oKj5IAVVG4i2OauVq5ED6EQRYMKthnowkykHT40v%2BzrcwoMQxhWDFnu02zCyL3SNDKiO%2Fl2G47URSol9ND3PmE&X-Amz-Signature=37819c38b310b01b8eb60fcbb07292e02534fd81f0726883e1e80bb25e07e6ff&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fd1c59ab3ff06740&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46675TAOFR7%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T035923Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIQDpZr53EtixjBRaY%2BWze3ZDmU5ZLQ1Da8jIgc52hIV9HQIgDvvI8N%2FF0XG%2Fk70Xo1kiTU9obxidRiLMHL9wHi0gsRAqjgQIPBAAGgw2Mzc0MjMxODM4MDUiDAX0M%2BAyhf4lFr%2F%2BxCrrA5IYeE2sxUA6yKv4KvphcANdfLDuqGdCPmUmpmZcISYOrhOcZJQk7S3mC78DHIJeEUrjJQMDy2V2dN5w3kW7rd1rTuS%2FHW0%2B97CrKqDnIrU%2BSmJoF7LXvzm%2BbnA%2Bou2j%2FA3z3T%2BsQ0xh8n%2FqOKHqWEDX7LtKMpbIEDrizmE1PV3CikkwVNm18nvXOwhMRpps3lgY48FWkdMusxrWqKPd8K99xjUw3c%2FnA%2FCCwlALIrI%2FniF6ovIYj8264Io0ysxMdKDi7pYJTXgYB05LN3oHNMpkqnekHXnQlmvjClKBtWrKpumV%2BMwD5NLzGKrTOCGVCvxPthYXcrO2Nnrrf7qVzEIkPFqjpP7WCPY%2FgsODal6NZz9uGVHqDiQSb1Wu%2F9pSjLbY9%2FugDRUTugj2V1FciSVBIWJd0GosK9iKxdXCwdiqgW%2BLer7O87%2FgVHGdgtWuMo5V7ZhBhZQvtpVgSlN0R67qydL3ErKF%2FEmKVwjuetDnti%2BZuk4KxfEnXaZNcCrzYJvhgwfHfFsd%2BIWsNVA5qa%2BMPyS46Hkwr%2BloiY2M72Pxo%2BCBzoo4Mt%2FtMhqUuPF1ZI%2BSGyKA9XFxqv1UWOU0sf99AZrLSajbqT1q67pWEeg0H25kbicZus80L8DRwE7baABrjjrVtmQe9sw6MNyJrdkGOpYBYxlGP9aMJhUhi7dxLvtpdHW2fTwtZFBeCtViWZdOZgDT7nu0rr0%2FWWU2wVTWkM17ZXqlL1oxadX2F7xzHnUq7oe%2Fil5yBZBALuuduhZ%2BK8AwfnNUk8oKj5IAVVG4i2OauVq5ED6EQRYMKthnowkykHT40v%2BzrcwoMQxhWDFnu02zCyL3SNDKiO%2Fl2G47URSol9ND3PmE&X-Amz-Signature=533f937c9c4b7a46ee5458f698edc8e2836c2c916f67e09fe30abc80771ba0f3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b9f637955c19d5f3&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46675TAOFR7%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T035923Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIQDpZr53EtixjBRaY%2BWze3ZDmU5ZLQ1Da8jIgc52hIV9HQIgDvvI8N%2FF0XG%2Fk70Xo1kiTU9obxidRiLMHL9wHi0gsRAqjgQIPBAAGgw2Mzc0MjMxODM4MDUiDAX0M%2BAyhf4lFr%2F%2BxCrrA5IYeE2sxUA6yKv4KvphcANdfLDuqGdCPmUmpmZcISYOrhOcZJQk7S3mC78DHIJeEUrjJQMDy2V2dN5w3kW7rd1rTuS%2FHW0%2B97CrKqDnIrU%2BSmJoF7LXvzm%2BbnA%2Bou2j%2FA3z3T%2BsQ0xh8n%2FqOKHqWEDX7LtKMpbIEDrizmE1PV3CikkwVNm18nvXOwhMRpps3lgY48FWkdMusxrWqKPd8K99xjUw3c%2FnA%2FCCwlALIrI%2FniF6ovIYj8264Io0ysxMdKDi7pYJTXgYB05LN3oHNMpkqnekHXnQlmvjClKBtWrKpumV%2BMwD5NLzGKrTOCGVCvxPthYXcrO2Nnrrf7qVzEIkPFqjpP7WCPY%2FgsODal6NZz9uGVHqDiQSb1Wu%2F9pSjLbY9%2FugDRUTugj2V1FciSVBIWJd0GosK9iKxdXCwdiqgW%2BLer7O87%2FgVHGdgtWuMo5V7ZhBhZQvtpVgSlN0R67qydL3ErKF%2FEmKVwjuetDnti%2BZuk4KxfEnXaZNcCrzYJvhgwfHfFsd%2BIWsNVA5qa%2BMPyS46Hkwr%2BloiY2M72Pxo%2BCBzoo4Mt%2FtMhqUuPF1ZI%2BSGyKA9XFxqv1UWOU0sf99AZrLSajbqT1q67pWEeg0H25kbicZus80L8DRwE7baABrjjrVtmQe9sw6MNyJrdkGOpYBYxlGP9aMJhUhi7dxLvtpdHW2fTwtZFBeCtViWZdOZgDT7nu0rr0%2FWWU2wVTWkM17ZXqlL1oxadX2F7xzHnUq7oe%2Fil5yBZBALuuduhZ%2BK8AwfnNUk8oKj5IAVVG4i2OauVq5ED6EQRYMKthnowkykHT40v%2BzrcwoMQxhWDFnu02zCyL3SNDKiO%2Fl2G47URSol9ND3PmE&X-Amz-Signature=9894fcee389f36ede07110919c06c0dae3258f35548fd11f2bac0fb0b88057d9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=55ca27aeebfbd8d0&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46675TAOFR7%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T035923Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIQDpZr53EtixjBRaY%2BWze3ZDmU5ZLQ1Da8jIgc52hIV9HQIgDvvI8N%2FF0XG%2Fk70Xo1kiTU9obxidRiLMHL9wHi0gsRAqjgQIPBAAGgw2Mzc0MjMxODM4MDUiDAX0M%2BAyhf4lFr%2F%2BxCrrA5IYeE2sxUA6yKv4KvphcANdfLDuqGdCPmUmpmZcISYOrhOcZJQk7S3mC78DHIJeEUrjJQMDy2V2dN5w3kW7rd1rTuS%2FHW0%2B97CrKqDnIrU%2BSmJoF7LXvzm%2BbnA%2Bou2j%2FA3z3T%2BsQ0xh8n%2FqOKHqWEDX7LtKMpbIEDrizmE1PV3CikkwVNm18nvXOwhMRpps3lgY48FWkdMusxrWqKPd8K99xjUw3c%2FnA%2FCCwlALIrI%2FniF6ovIYj8264Io0ysxMdKDi7pYJTXgYB05LN3oHNMpkqnekHXnQlmvjClKBtWrKpumV%2BMwD5NLzGKrTOCGVCvxPthYXcrO2Nnrrf7qVzEIkPFqjpP7WCPY%2FgsODal6NZz9uGVHqDiQSb1Wu%2F9pSjLbY9%2FugDRUTugj2V1FciSVBIWJd0GosK9iKxdXCwdiqgW%2BLer7O87%2FgVHGdgtWuMo5V7ZhBhZQvtpVgSlN0R67qydL3ErKF%2FEmKVwjuetDnti%2BZuk4KxfEnXaZNcCrzYJvhgwfHfFsd%2BIWsNVA5qa%2BMPyS46Hkwr%2BloiY2M72Pxo%2BCBzoo4Mt%2FtMhqUuPF1ZI%2BSGyKA9XFxqv1UWOU0sf99AZrLSajbqT1q67pWEeg0H25kbicZus80L8DRwE7baABrjjrVtmQe9sw6MNyJrdkGOpYBYxlGP9aMJhUhi7dxLvtpdHW2fTwtZFBeCtViWZdOZgDT7nu0rr0%2FWWU2wVTWkM17ZXqlL1oxadX2F7xzHnUq7oe%2Fil5yBZBALuuduhZ%2BK8AwfnNUk8oKj5IAVVG4i2OauVq5ED6EQRYMKthnowkykHT40v%2BzrcwoMQxhWDFnu02zCyL3SNDKiO%2Fl2G47URSol9ND3PmE&X-Amz-Signature=bb7fb5aa65e65c8b9248b66bc8948bd431afaf860d5e6447d3ed09a767e51fdd&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d74806ba55d4df6e&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46675TAOFR7%2F20261223%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261223T035923Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHQaCXVzLXdlc3QtMiJHMEUCIQDpZr53EtixjBRaY%2BWze3ZDmU5ZLQ1Da8jIgc52hIV9HQIgDvvI8N%2FF0XG%2Fk70Xo1kiTU9obxidRiLMHL9wHi0gsRAqjgQIPBAAGgw2Mzc0MjMxODM4MDUiDAX0M%2BAyhf4lFr%2F%2BxCrrA5IYeE2sxUA6yKv4KvphcANdfLDuqGdCPmUmpmZcISYOrhOcZJQk7S3mC78DHIJeEUrjJQMDy2V2dN5w3kW7rd1rTuS%2FHW0%2B97CrKqDnIrU%2BSmJoF7LXvzm%2BbnA%2Bou2j%2FA3z3T%2BsQ0xh8n%2FqOKHqWEDX7LtKMpbIEDrizmE1PV3CikkwVNm18nvXOwhMRpps3lgY48FWkdMusxrWqKPd8K99xjUw3c%2FnA%2FCCwlALIrI%2FniF6ovIYj8264Io0ysxMdKDi7pYJTXgYB05LN3oHNMpkqnekHXnQlmvjClKBtWrKpumV%2BMwD5NLzGKrTOCGVCvxPthYXcrO2Nnrrf7qVzEIkPFqjpP7WCPY%2FgsODal6NZz9uGVHqDiQSb1Wu%2F9pSjLbY9%2FugDRUTugj2V1FciSVBIWJd0GosK9iKxdXCwdiqgW%2BLer7O87%2FgVHGdgtWuMo5V7ZhBhZQvtpVgSlN0R67qydL3ErKF%2FEmKVwjuetDnti%2BZuk4KxfEnXaZNcCrzYJvhgwfHfFsd%2BIWsNVA5qa%2BMPyS46Hkwr%2BloiY2M72Pxo%2BCBzoo4Mt%2FtMhqUuPF1ZI%2BSGyKA9XFxqv1UWOU0sf99AZrLSajbqT1q67pWEeg0H25kbicZus80L8DRwE7baABrjjrVtmQe9sw6MNyJrdkGOpYBYxlGP9aMJhUhi7dxLvtpdHW2fTwtZFBeCtViWZdOZgDT7nu0rr0%2FWWU2wVTWkM17ZXqlL1oxadX2F7xzHnUq7oe%2Fil5yBZBALuuduhZ%2BK8AwfnNUk8oKj5IAVVG4i2OauVq5ED6EQRYMKthnowkykHT40v%2BzrcwoMQxhWDFnu02zCyL3SNDKiO%2Fl2G47URSol9ND3PmE&X-Amz-Signature=9c3c67e36db3139bc974fecc6fe2d1a3449f704c31a081a6e0da9cf50f39441e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=48dd39571ed78376&x-notion-source=api)
