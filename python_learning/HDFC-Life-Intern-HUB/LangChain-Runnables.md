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
fetched_at: '2026-11-29T04:35:01.413Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WV3QRAW5%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T043456Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJHMEUCIQDuvg8ab9U33V0Qobmy9LEq7mbPDHEkOhJIxCuD8A8LFQIgdU34rH3c6c7jAkbdEPyrmC8HpZEzlyELEXhOxVF%2BeegqiAQI%2Bf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDHi3cQ4x0ZLF9YDxMyrcAwBNZSyHUjWSDZvyDlIg5glMXXWLPW1iXGE4xp6Uz2zwsJ%2B1GiuHdFCjYJPVFCUjyIbbyl6TVzduMb4JPlvxuhXCGdisWA6%2FBxYzw5b9sE7fUMtMr%2BGTr0IM8TlF42vd5%2BNSlcBqv2QFSPX%2B2htnmdcpQaAqPbCmsqp0Uc8Fq3VKTasG%2FecmW%2FhrmGbWY055GmI8g0ArbZPYKsPe7%2F42I0KtKNfOqy2h%2Brs77Gq9Krv0II0IadrQl5Z%2FCLqBwutTEMKRnDJWz%2FkHSejbIvv0GN69NofTzOA6xFwwwCVBRuH9trPCxNZyWIKvOhmq5prV04bX5iZ%2Ff8u%2B67RJ47IOKBLXHrUclZTu2ANnvw%2BgCcW2Mv4NUpp7CBkO9cefn7w7nq8cd1x1kKF4oAeiAT%2BziUJfAQEEmNMMFxyRt32F%2BZefBvkFh9ED%2BNdtMjWn8wwlJx4OSUKLH8zj0M4NtiGvwFwAq%2Fq9ceSvNrOwNr0USlYf0ZRq7HDW%2F4YygOYTa76CKRPORj%2B0bsa4iFVOyOTinoO6XcjS%2FiNL%2Bx9xx4bnT7RW%2FCSbbEL20Q3snTCj3QU%2Buph2AYqKmlUMNiSaAXvghN0QVGSAaR0Q4bSVg2WNz%2FNAM4hq9aQvcK0lnN2GMObOrdgGOqUBh%2BOneSlfWIUp7LzB2gDJIhSzUjxnNEXq3jRjylE4cKh3xenFIhAVN%2FvEG6n248S37gd6o4abYFeNPVg1xDfx07SkfbhVs3SEjPgogSZObEhMgMjRW7QJvo39g2lIp3KNEDQy1dyPEfumQrBH7Y5uQj%2FCEfKZBBKnbTen1L9WfoUYNifvYEVJ2yqu6836vXy%2BhW7anHyz2HeA5s7ArBD1Bud4DgNz&X-Amz-Signature=a8d1ae5b7b134a2c462e04a7f9183177b46f6aba87556c6fa0b1108fd2cf8ff3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WV3QRAW5%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T043456Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJHMEUCIQDuvg8ab9U33V0Qobmy9LEq7mbPDHEkOhJIxCuD8A8LFQIgdU34rH3c6c7jAkbdEPyrmC8HpZEzlyELEXhOxVF%2BeegqiAQI%2Bf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDHi3cQ4x0ZLF9YDxMyrcAwBNZSyHUjWSDZvyDlIg5glMXXWLPW1iXGE4xp6Uz2zwsJ%2B1GiuHdFCjYJPVFCUjyIbbyl6TVzduMb4JPlvxuhXCGdisWA6%2FBxYzw5b9sE7fUMtMr%2BGTr0IM8TlF42vd5%2BNSlcBqv2QFSPX%2B2htnmdcpQaAqPbCmsqp0Uc8Fq3VKTasG%2FecmW%2FhrmGbWY055GmI8g0ArbZPYKsPe7%2F42I0KtKNfOqy2h%2Brs77Gq9Krv0II0IadrQl5Z%2FCLqBwutTEMKRnDJWz%2FkHSejbIvv0GN69NofTzOA6xFwwwCVBRuH9trPCxNZyWIKvOhmq5prV04bX5iZ%2Ff8u%2B67RJ47IOKBLXHrUclZTu2ANnvw%2BgCcW2Mv4NUpp7CBkO9cefn7w7nq8cd1x1kKF4oAeiAT%2BziUJfAQEEmNMMFxyRt32F%2BZefBvkFh9ED%2BNdtMjWn8wwlJx4OSUKLH8zj0M4NtiGvwFwAq%2Fq9ceSvNrOwNr0USlYf0ZRq7HDW%2F4YygOYTa76CKRPORj%2B0bsa4iFVOyOTinoO6XcjS%2FiNL%2Bx9xx4bnT7RW%2FCSbbEL20Q3snTCj3QU%2Buph2AYqKmlUMNiSaAXvghN0QVGSAaR0Q4bSVg2WNz%2FNAM4hq9aQvcK0lnN2GMObOrdgGOqUBh%2BOneSlfWIUp7LzB2gDJIhSzUjxnNEXq3jRjylE4cKh3xenFIhAVN%2FvEG6n248S37gd6o4abYFeNPVg1xDfx07SkfbhVs3SEjPgogSZObEhMgMjRW7QJvo39g2lIp3KNEDQy1dyPEfumQrBH7Y5uQj%2FCEfKZBBKnbTen1L9WfoUYNifvYEVJ2yqu6836vXy%2BhW7anHyz2HeA5s7ArBD1Bud4DgNz&X-Amz-Signature=5dde232190026e6d11257b5b6853cfb698c80b11a0f91442cd4cc2e4869ffd3a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WV3QRAW5%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T043456Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJHMEUCIQDuvg8ab9U33V0Qobmy9LEq7mbPDHEkOhJIxCuD8A8LFQIgdU34rH3c6c7jAkbdEPyrmC8HpZEzlyELEXhOxVF%2BeegqiAQI%2Bf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDHi3cQ4x0ZLF9YDxMyrcAwBNZSyHUjWSDZvyDlIg5glMXXWLPW1iXGE4xp6Uz2zwsJ%2B1GiuHdFCjYJPVFCUjyIbbyl6TVzduMb4JPlvxuhXCGdisWA6%2FBxYzw5b9sE7fUMtMr%2BGTr0IM8TlF42vd5%2BNSlcBqv2QFSPX%2B2htnmdcpQaAqPbCmsqp0Uc8Fq3VKTasG%2FecmW%2FhrmGbWY055GmI8g0ArbZPYKsPe7%2F42I0KtKNfOqy2h%2Brs77Gq9Krv0II0IadrQl5Z%2FCLqBwutTEMKRnDJWz%2FkHSejbIvv0GN69NofTzOA6xFwwwCVBRuH9trPCxNZyWIKvOhmq5prV04bX5iZ%2Ff8u%2B67RJ47IOKBLXHrUclZTu2ANnvw%2BgCcW2Mv4NUpp7CBkO9cefn7w7nq8cd1x1kKF4oAeiAT%2BziUJfAQEEmNMMFxyRt32F%2BZefBvkFh9ED%2BNdtMjWn8wwlJx4OSUKLH8zj0M4NtiGvwFwAq%2Fq9ceSvNrOwNr0USlYf0ZRq7HDW%2F4YygOYTa76CKRPORj%2B0bsa4iFVOyOTinoO6XcjS%2FiNL%2Bx9xx4bnT7RW%2FCSbbEL20Q3snTCj3QU%2Buph2AYqKmlUMNiSaAXvghN0QVGSAaR0Q4bSVg2WNz%2FNAM4hq9aQvcK0lnN2GMObOrdgGOqUBh%2BOneSlfWIUp7LzB2gDJIhSzUjxnNEXq3jRjylE4cKh3xenFIhAVN%2FvEG6n248S37gd6o4abYFeNPVg1xDfx07SkfbhVs3SEjPgogSZObEhMgMjRW7QJvo39g2lIp3KNEDQy1dyPEfumQrBH7Y5uQj%2FCEfKZBBKnbTen1L9WfoUYNifvYEVJ2yqu6836vXy%2BhW7anHyz2HeA5s7ArBD1Bud4DgNz&X-Amz-Signature=1c8ca537daeabd686997d5d89623d30c0e087c2e8323cf1e1ca4f0aa97fbafab&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WV3QRAW5%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T043456Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJHMEUCIQDuvg8ab9U33V0Qobmy9LEq7mbPDHEkOhJIxCuD8A8LFQIgdU34rH3c6c7jAkbdEPyrmC8HpZEzlyELEXhOxVF%2BeegqiAQI%2Bf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDHi3cQ4x0ZLF9YDxMyrcAwBNZSyHUjWSDZvyDlIg5glMXXWLPW1iXGE4xp6Uz2zwsJ%2B1GiuHdFCjYJPVFCUjyIbbyl6TVzduMb4JPlvxuhXCGdisWA6%2FBxYzw5b9sE7fUMtMr%2BGTr0IM8TlF42vd5%2BNSlcBqv2QFSPX%2B2htnmdcpQaAqPbCmsqp0Uc8Fq3VKTasG%2FecmW%2FhrmGbWY055GmI8g0ArbZPYKsPe7%2F42I0KtKNfOqy2h%2Brs77Gq9Krv0II0IadrQl5Z%2FCLqBwutTEMKRnDJWz%2FkHSejbIvv0GN69NofTzOA6xFwwwCVBRuH9trPCxNZyWIKvOhmq5prV04bX5iZ%2Ff8u%2B67RJ47IOKBLXHrUclZTu2ANnvw%2BgCcW2Mv4NUpp7CBkO9cefn7w7nq8cd1x1kKF4oAeiAT%2BziUJfAQEEmNMMFxyRt32F%2BZefBvkFh9ED%2BNdtMjWn8wwlJx4OSUKLH8zj0M4NtiGvwFwAq%2Fq9ceSvNrOwNr0USlYf0ZRq7HDW%2F4YygOYTa76CKRPORj%2B0bsa4iFVOyOTinoO6XcjS%2FiNL%2Bx9xx4bnT7RW%2FCSbbEL20Q3snTCj3QU%2Buph2AYqKmlUMNiSaAXvghN0QVGSAaR0Q4bSVg2WNz%2FNAM4hq9aQvcK0lnN2GMObOrdgGOqUBh%2BOneSlfWIUp7LzB2gDJIhSzUjxnNEXq3jRjylE4cKh3xenFIhAVN%2FvEG6n248S37gd6o4abYFeNPVg1xDfx07SkfbhVs3SEjPgogSZObEhMgMjRW7QJvo39g2lIp3KNEDQy1dyPEfumQrBH7Y5uQj%2FCEfKZBBKnbTen1L9WfoUYNifvYEVJ2yqu6836vXy%2BhW7anHyz2HeA5s7ArBD1Bud4DgNz&X-Amz-Signature=b4d837eadd6e15af84e97d23498d282e47034d8c6ccb7c523ed93b1e0678dd36&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WV3QRAW5%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T043456Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJHMEUCIQDuvg8ab9U33V0Qobmy9LEq7mbPDHEkOhJIxCuD8A8LFQIgdU34rH3c6c7jAkbdEPyrmC8HpZEzlyELEXhOxVF%2BeegqiAQI%2Bf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDHi3cQ4x0ZLF9YDxMyrcAwBNZSyHUjWSDZvyDlIg5glMXXWLPW1iXGE4xp6Uz2zwsJ%2B1GiuHdFCjYJPVFCUjyIbbyl6TVzduMb4JPlvxuhXCGdisWA6%2FBxYzw5b9sE7fUMtMr%2BGTr0IM8TlF42vd5%2BNSlcBqv2QFSPX%2B2htnmdcpQaAqPbCmsqp0Uc8Fq3VKTasG%2FecmW%2FhrmGbWY055GmI8g0ArbZPYKsPe7%2F42I0KtKNfOqy2h%2Brs77Gq9Krv0II0IadrQl5Z%2FCLqBwutTEMKRnDJWz%2FkHSejbIvv0GN69NofTzOA6xFwwwCVBRuH9trPCxNZyWIKvOhmq5prV04bX5iZ%2Ff8u%2B67RJ47IOKBLXHrUclZTu2ANnvw%2BgCcW2Mv4NUpp7CBkO9cefn7w7nq8cd1x1kKF4oAeiAT%2BziUJfAQEEmNMMFxyRt32F%2BZefBvkFh9ED%2BNdtMjWn8wwlJx4OSUKLH8zj0M4NtiGvwFwAq%2Fq9ceSvNrOwNr0USlYf0ZRq7HDW%2F4YygOYTa76CKRPORj%2B0bsa4iFVOyOTinoO6XcjS%2FiNL%2Bx9xx4bnT7RW%2FCSbbEL20Q3snTCj3QU%2Buph2AYqKmlUMNiSaAXvghN0QVGSAaR0Q4bSVg2WNz%2FNAM4hq9aQvcK0lnN2GMObOrdgGOqUBh%2BOneSlfWIUp7LzB2gDJIhSzUjxnNEXq3jRjylE4cKh3xenFIhAVN%2FvEG6n248S37gd6o4abYFeNPVg1xDfx07SkfbhVs3SEjPgogSZObEhMgMjRW7QJvo39g2lIp3KNEDQy1dyPEfumQrBH7Y5uQj%2FCEfKZBBKnbTen1L9WfoUYNifvYEVJ2yqu6836vXy%2BhW7anHyz2HeA5s7ArBD1Bud4DgNz&X-Amz-Signature=ff3584bbf9645c464505a3f2c56d6767693266ed429567c0c5487cd73de85f40&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WV3QRAW5%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T043456Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJHMEUCIQDuvg8ab9U33V0Qobmy9LEq7mbPDHEkOhJIxCuD8A8LFQIgdU34rH3c6c7jAkbdEPyrmC8HpZEzlyELEXhOxVF%2BeegqiAQI%2Bf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDHi3cQ4x0ZLF9YDxMyrcAwBNZSyHUjWSDZvyDlIg5glMXXWLPW1iXGE4xp6Uz2zwsJ%2B1GiuHdFCjYJPVFCUjyIbbyl6TVzduMb4JPlvxuhXCGdisWA6%2FBxYzw5b9sE7fUMtMr%2BGTr0IM8TlF42vd5%2BNSlcBqv2QFSPX%2B2htnmdcpQaAqPbCmsqp0Uc8Fq3VKTasG%2FecmW%2FhrmGbWY055GmI8g0ArbZPYKsPe7%2F42I0KtKNfOqy2h%2Brs77Gq9Krv0II0IadrQl5Z%2FCLqBwutTEMKRnDJWz%2FkHSejbIvv0GN69NofTzOA6xFwwwCVBRuH9trPCxNZyWIKvOhmq5prV04bX5iZ%2Ff8u%2B67RJ47IOKBLXHrUclZTu2ANnvw%2BgCcW2Mv4NUpp7CBkO9cefn7w7nq8cd1x1kKF4oAeiAT%2BziUJfAQEEmNMMFxyRt32F%2BZefBvkFh9ED%2BNdtMjWn8wwlJx4OSUKLH8zj0M4NtiGvwFwAq%2Fq9ceSvNrOwNr0USlYf0ZRq7HDW%2F4YygOYTa76CKRPORj%2B0bsa4iFVOyOTinoO6XcjS%2FiNL%2Bx9xx4bnT7RW%2FCSbbEL20Q3snTCj3QU%2Buph2AYqKmlUMNiSaAXvghN0QVGSAaR0Q4bSVg2WNz%2FNAM4hq9aQvcK0lnN2GMObOrdgGOqUBh%2BOneSlfWIUp7LzB2gDJIhSzUjxnNEXq3jRjylE4cKh3xenFIhAVN%2FvEG6n248S37gd6o4abYFeNPVg1xDfx07SkfbhVs3SEjPgogSZObEhMgMjRW7QJvo39g2lIp3KNEDQy1dyPEfumQrBH7Y5uQj%2FCEfKZBBKnbTen1L9WfoUYNifvYEVJ2yqu6836vXy%2BhW7anHyz2HeA5s7ArBD1Bud4DgNz&X-Amz-Signature=8685b9af2b7d8abf135f6610288da9cc28a0b66dba089e3f9f5d8edfdf7b2b6b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WV3QRAW5%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T043456Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJHMEUCIQDuvg8ab9U33V0Qobmy9LEq7mbPDHEkOhJIxCuD8A8LFQIgdU34rH3c6c7jAkbdEPyrmC8HpZEzlyELEXhOxVF%2BeegqiAQI%2Bf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDHi3cQ4x0ZLF9YDxMyrcAwBNZSyHUjWSDZvyDlIg5glMXXWLPW1iXGE4xp6Uz2zwsJ%2B1GiuHdFCjYJPVFCUjyIbbyl6TVzduMb4JPlvxuhXCGdisWA6%2FBxYzw5b9sE7fUMtMr%2BGTr0IM8TlF42vd5%2BNSlcBqv2QFSPX%2B2htnmdcpQaAqPbCmsqp0Uc8Fq3VKTasG%2FecmW%2FhrmGbWY055GmI8g0ArbZPYKsPe7%2F42I0KtKNfOqy2h%2Brs77Gq9Krv0II0IadrQl5Z%2FCLqBwutTEMKRnDJWz%2FkHSejbIvv0GN69NofTzOA6xFwwwCVBRuH9trPCxNZyWIKvOhmq5prV04bX5iZ%2Ff8u%2B67RJ47IOKBLXHrUclZTu2ANnvw%2BgCcW2Mv4NUpp7CBkO9cefn7w7nq8cd1x1kKF4oAeiAT%2BziUJfAQEEmNMMFxyRt32F%2BZefBvkFh9ED%2BNdtMjWn8wwlJx4OSUKLH8zj0M4NtiGvwFwAq%2Fq9ceSvNrOwNr0USlYf0ZRq7HDW%2F4YygOYTa76CKRPORj%2B0bsa4iFVOyOTinoO6XcjS%2FiNL%2Bx9xx4bnT7RW%2FCSbbEL20Q3snTCj3QU%2Buph2AYqKmlUMNiSaAXvghN0QVGSAaR0Q4bSVg2WNz%2FNAM4hq9aQvcK0lnN2GMObOrdgGOqUBh%2BOneSlfWIUp7LzB2gDJIhSzUjxnNEXq3jRjylE4cKh3xenFIhAVN%2FvEG6n248S37gd6o4abYFeNPVg1xDfx07SkfbhVs3SEjPgogSZObEhMgMjRW7QJvo39g2lIp3KNEDQy1dyPEfumQrBH7Y5uQj%2FCEfKZBBKnbTen1L9WfoUYNifvYEVJ2yqu6836vXy%2BhW7anHyz2HeA5s7ArBD1Bud4DgNz&X-Amz-Signature=646a26fa9290cbbe9cb3e5374fea98399505333fb0482b697f065e7d41f64a7c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WV3QRAW5%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T043456Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJHMEUCIQDuvg8ab9U33V0Qobmy9LEq7mbPDHEkOhJIxCuD8A8LFQIgdU34rH3c6c7jAkbdEPyrmC8HpZEzlyELEXhOxVF%2BeegqiAQI%2Bf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDHi3cQ4x0ZLF9YDxMyrcAwBNZSyHUjWSDZvyDlIg5glMXXWLPW1iXGE4xp6Uz2zwsJ%2B1GiuHdFCjYJPVFCUjyIbbyl6TVzduMb4JPlvxuhXCGdisWA6%2FBxYzw5b9sE7fUMtMr%2BGTr0IM8TlF42vd5%2BNSlcBqv2QFSPX%2B2htnmdcpQaAqPbCmsqp0Uc8Fq3VKTasG%2FecmW%2FhrmGbWY055GmI8g0ArbZPYKsPe7%2F42I0KtKNfOqy2h%2Brs77Gq9Krv0II0IadrQl5Z%2FCLqBwutTEMKRnDJWz%2FkHSejbIvv0GN69NofTzOA6xFwwwCVBRuH9trPCxNZyWIKvOhmq5prV04bX5iZ%2Ff8u%2B67RJ47IOKBLXHrUclZTu2ANnvw%2BgCcW2Mv4NUpp7CBkO9cefn7w7nq8cd1x1kKF4oAeiAT%2BziUJfAQEEmNMMFxyRt32F%2BZefBvkFh9ED%2BNdtMjWn8wwlJx4OSUKLH8zj0M4NtiGvwFwAq%2Fq9ceSvNrOwNr0USlYf0ZRq7HDW%2F4YygOYTa76CKRPORj%2B0bsa4iFVOyOTinoO6XcjS%2FiNL%2Bx9xx4bnT7RW%2FCSbbEL20Q3snTCj3QU%2Buph2AYqKmlUMNiSaAXvghN0QVGSAaR0Q4bSVg2WNz%2FNAM4hq9aQvcK0lnN2GMObOrdgGOqUBh%2BOneSlfWIUp7LzB2gDJIhSzUjxnNEXq3jRjylE4cKh3xenFIhAVN%2FvEG6n248S37gd6o4abYFeNPVg1xDfx07SkfbhVs3SEjPgogSZObEhMgMjRW7QJvo39g2lIp3KNEDQy1dyPEfumQrBH7Y5uQj%2FCEfKZBBKnbTen1L9WfoUYNifvYEVJ2yqu6836vXy%2BhW7anHyz2HeA5s7ArBD1Bud4DgNz&X-Amz-Signature=c840770fe888eff1b118ff3a1cef4a0069b00b357f78816248a14aab8ac47345&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WV3QRAW5%2F20261129%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261129T043456Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJHMEUCIQDuvg8ab9U33V0Qobmy9LEq7mbPDHEkOhJIxCuD8A8LFQIgdU34rH3c6c7jAkbdEPyrmC8HpZEzlyELEXhOxVF%2BeegqiAQI%2Bf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDHi3cQ4x0ZLF9YDxMyrcAwBNZSyHUjWSDZvyDlIg5glMXXWLPW1iXGE4xp6Uz2zwsJ%2B1GiuHdFCjYJPVFCUjyIbbyl6TVzduMb4JPlvxuhXCGdisWA6%2FBxYzw5b9sE7fUMtMr%2BGTr0IM8TlF42vd5%2BNSlcBqv2QFSPX%2B2htnmdcpQaAqPbCmsqp0Uc8Fq3VKTasG%2FecmW%2FhrmGbWY055GmI8g0ArbZPYKsPe7%2F42I0KtKNfOqy2h%2Brs77Gq9Krv0II0IadrQl5Z%2FCLqBwutTEMKRnDJWz%2FkHSejbIvv0GN69NofTzOA6xFwwwCVBRuH9trPCxNZyWIKvOhmq5prV04bX5iZ%2Ff8u%2B67RJ47IOKBLXHrUclZTu2ANnvw%2BgCcW2Mv4NUpp7CBkO9cefn7w7nq8cd1x1kKF4oAeiAT%2BziUJfAQEEmNMMFxyRt32F%2BZefBvkFh9ED%2BNdtMjWn8wwlJx4OSUKLH8zj0M4NtiGvwFwAq%2Fq9ceSvNrOwNr0USlYf0ZRq7HDW%2F4YygOYTa76CKRPORj%2B0bsa4iFVOyOTinoO6XcjS%2FiNL%2Bx9xx4bnT7RW%2FCSbbEL20Q3snTCj3QU%2Buph2AYqKmlUMNiSaAXvghN0QVGSAaR0Q4bSVg2WNz%2FNAM4hq9aQvcK0lnN2GMObOrdgGOqUBh%2BOneSlfWIUp7LzB2gDJIhSzUjxnNEXq3jRjylE4cKh3xenFIhAVN%2FvEG6n248S37gd6o4abYFeNPVg1xDfx07SkfbhVs3SEjPgogSZObEhMgMjRW7QJvo39g2lIp3KNEDQy1dyPEfumQrBH7Y5uQj%2FCEfKZBBKnbTen1L9WfoUYNifvYEVJ2yqu6836vXy%2BhW7anHyz2HeA5s7ArBD1Bud4DgNz&X-Amz-Signature=4b66358db1e6429e42712da0065df182c7e480343777a0f14f5b4506f26b4a28&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)
