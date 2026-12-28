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
fetched_at: '2026-12-28T03:52:39.135Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SEELYZVG%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035232Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF1oN0e5zaHQftJmWjK8sYq8V28ATN%2FWEfDE45QjozoXAiEAiaiJ3zO7PSA0O5AbG3ovgGx8%2BEvA%2Fy7wmvr3LfZZbUEqlwQIsf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDE2adfQ9qt%2FRWjqTDyrrA4lCae2h%2FpKE4%2BREyhqQaQKrLTeLr7ZTsj8t4oS%2Fmx9nZark%2BpR%2B1G3PtQFpOW1E5WPkgIbk0EdM%2BRNWg52%2F%2F%2FHgiV%2BQfckVCR8a4kOnFeKKMlxctGzqKTQ1WtrEXyPH8gZ0hpeMLZ2PTccM053C1vynpqGxjWqpUjMJlolMfSw2KEpslp6ciVfNmb0KYe8N50xNb0NSaiiP8bgTnLAk0cufR0JZrOpEM%2FehGFg3KQnffAGdKIy8Raby1evYSy6G3domwq6AooNLJQ9MEcH8Mg4JHGHPpja%2FQSyMRJooUTo6750iUJm4gCIrAVffuZXOtlT0OozNkSlwsoCBv8sg3yhKR2JGR%2Fq%2BH5O5%2Bs%2FldZL9NPKtJNA7O4gj10sPYOCtgDyVwP9EP%2FN1YgV%2BusSL5b%2F4CckntB1xDQPxhDklJei1vz7Jla54P7GYAq4ZVjhN%2BCyfXuJ9bpakSMLa86SqCRma2cbAUdcPfyQSrX1EbCvJRlneADAtE2%2BMLYVn%2FGQCm%2B3YlxbFcp01kIJ45x1AF3cu%2FBlCFmj7TP0tYbpDYm5caKiQHN%2B3C3boRnCIQW3ujBn0r1a22%2BnJuFfJZZMnSrW%2BZLeMJDwfTFY2rTNrsKzlhW4tn%2FRvF0CEeo6kw%2BXFFb4RhRXRW7l85zfOMOnVxtkGOpYB5EQDl9hsG53PZq1fwL6aynhC8OUUAfywYMC8EX%2FR9mBDYLnGUhF5wZ4R%2BRb8%2FnKCGVpj6LyinxSfsR1EnEzpmQuojBAACKUTnVOkudloTaxDrDg9qwu%2FcYLNjTEBaHOw2IM5Uajh8yid2vDsik81eAD0IIRs%2FX3UXzmcB05wef%2F5TFcvpRzsYzSLeDqSweW5H2GBZj45&X-Amz-Signature=fc6e4520bf09bf9a081275937fd951555e349d476a8a6156fc2f052d355c21ba&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=26eb722cd1315115&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SEELYZVG%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035232Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF1oN0e5zaHQftJmWjK8sYq8V28ATN%2FWEfDE45QjozoXAiEAiaiJ3zO7PSA0O5AbG3ovgGx8%2BEvA%2Fy7wmvr3LfZZbUEqlwQIsf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDE2adfQ9qt%2FRWjqTDyrrA4lCae2h%2FpKE4%2BREyhqQaQKrLTeLr7ZTsj8t4oS%2Fmx9nZark%2BpR%2B1G3PtQFpOW1E5WPkgIbk0EdM%2BRNWg52%2F%2F%2FHgiV%2BQfckVCR8a4kOnFeKKMlxctGzqKTQ1WtrEXyPH8gZ0hpeMLZ2PTccM053C1vynpqGxjWqpUjMJlolMfSw2KEpslp6ciVfNmb0KYe8N50xNb0NSaiiP8bgTnLAk0cufR0JZrOpEM%2FehGFg3KQnffAGdKIy8Raby1evYSy6G3domwq6AooNLJQ9MEcH8Mg4JHGHPpja%2FQSyMRJooUTo6750iUJm4gCIrAVffuZXOtlT0OozNkSlwsoCBv8sg3yhKR2JGR%2Fq%2BH5O5%2Bs%2FldZL9NPKtJNA7O4gj10sPYOCtgDyVwP9EP%2FN1YgV%2BusSL5b%2F4CckntB1xDQPxhDklJei1vz7Jla54P7GYAq4ZVjhN%2BCyfXuJ9bpakSMLa86SqCRma2cbAUdcPfyQSrX1EbCvJRlneADAtE2%2BMLYVn%2FGQCm%2B3YlxbFcp01kIJ45x1AF3cu%2FBlCFmj7TP0tYbpDYm5caKiQHN%2B3C3boRnCIQW3ujBn0r1a22%2BnJuFfJZZMnSrW%2BZLeMJDwfTFY2rTNrsKzlhW4tn%2FRvF0CEeo6kw%2BXFFb4RhRXRW7l85zfOMOnVxtkGOpYB5EQDl9hsG53PZq1fwL6aynhC8OUUAfywYMC8EX%2FR9mBDYLnGUhF5wZ4R%2BRb8%2FnKCGVpj6LyinxSfsR1EnEzpmQuojBAACKUTnVOkudloTaxDrDg9qwu%2FcYLNjTEBaHOw2IM5Uajh8yid2vDsik81eAD0IIRs%2FX3UXzmcB05wef%2F5TFcvpRzsYzSLeDqSweW5H2GBZj45&X-Amz-Signature=71aad7f3a52adb74e25f1eada5c1ec5217fba76d2a6725d4358e30969a72cf20&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=fce67990df577e59&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SEELYZVG%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035232Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF1oN0e5zaHQftJmWjK8sYq8V28ATN%2FWEfDE45QjozoXAiEAiaiJ3zO7PSA0O5AbG3ovgGx8%2BEvA%2Fy7wmvr3LfZZbUEqlwQIsf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDE2adfQ9qt%2FRWjqTDyrrA4lCae2h%2FpKE4%2BREyhqQaQKrLTeLr7ZTsj8t4oS%2Fmx9nZark%2BpR%2B1G3PtQFpOW1E5WPkgIbk0EdM%2BRNWg52%2F%2F%2FHgiV%2BQfckVCR8a4kOnFeKKMlxctGzqKTQ1WtrEXyPH8gZ0hpeMLZ2PTccM053C1vynpqGxjWqpUjMJlolMfSw2KEpslp6ciVfNmb0KYe8N50xNb0NSaiiP8bgTnLAk0cufR0JZrOpEM%2FehGFg3KQnffAGdKIy8Raby1evYSy6G3domwq6AooNLJQ9MEcH8Mg4JHGHPpja%2FQSyMRJooUTo6750iUJm4gCIrAVffuZXOtlT0OozNkSlwsoCBv8sg3yhKR2JGR%2Fq%2BH5O5%2Bs%2FldZL9NPKtJNA7O4gj10sPYOCtgDyVwP9EP%2FN1YgV%2BusSL5b%2F4CckntB1xDQPxhDklJei1vz7Jla54P7GYAq4ZVjhN%2BCyfXuJ9bpakSMLa86SqCRma2cbAUdcPfyQSrX1EbCvJRlneADAtE2%2BMLYVn%2FGQCm%2B3YlxbFcp01kIJ45x1AF3cu%2FBlCFmj7TP0tYbpDYm5caKiQHN%2B3C3boRnCIQW3ujBn0r1a22%2BnJuFfJZZMnSrW%2BZLeMJDwfTFY2rTNrsKzlhW4tn%2FRvF0CEeo6kw%2BXFFb4RhRXRW7l85zfOMOnVxtkGOpYB5EQDl9hsG53PZq1fwL6aynhC8OUUAfywYMC8EX%2FR9mBDYLnGUhF5wZ4R%2BRb8%2FnKCGVpj6LyinxSfsR1EnEzpmQuojBAACKUTnVOkudloTaxDrDg9qwu%2FcYLNjTEBaHOw2IM5Uajh8yid2vDsik81eAD0IIRs%2FX3UXzmcB05wef%2F5TFcvpRzsYzSLeDqSweW5H2GBZj45&X-Amz-Signature=47fcbc27e647e03c506e3161e88e0368f87166cb34c1a32fea188f5537e60e15&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=bde08ceaa2f555d0&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SEELYZVG%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035232Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF1oN0e5zaHQftJmWjK8sYq8V28ATN%2FWEfDE45QjozoXAiEAiaiJ3zO7PSA0O5AbG3ovgGx8%2BEvA%2Fy7wmvr3LfZZbUEqlwQIsf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDE2adfQ9qt%2FRWjqTDyrrA4lCae2h%2FpKE4%2BREyhqQaQKrLTeLr7ZTsj8t4oS%2Fmx9nZark%2BpR%2B1G3PtQFpOW1E5WPkgIbk0EdM%2BRNWg52%2F%2F%2FHgiV%2BQfckVCR8a4kOnFeKKMlxctGzqKTQ1WtrEXyPH8gZ0hpeMLZ2PTccM053C1vynpqGxjWqpUjMJlolMfSw2KEpslp6ciVfNmb0KYe8N50xNb0NSaiiP8bgTnLAk0cufR0JZrOpEM%2FehGFg3KQnffAGdKIy8Raby1evYSy6G3domwq6AooNLJQ9MEcH8Mg4JHGHPpja%2FQSyMRJooUTo6750iUJm4gCIrAVffuZXOtlT0OozNkSlwsoCBv8sg3yhKR2JGR%2Fq%2BH5O5%2Bs%2FldZL9NPKtJNA7O4gj10sPYOCtgDyVwP9EP%2FN1YgV%2BusSL5b%2F4CckntB1xDQPxhDklJei1vz7Jla54P7GYAq4ZVjhN%2BCyfXuJ9bpakSMLa86SqCRma2cbAUdcPfyQSrX1EbCvJRlneADAtE2%2BMLYVn%2FGQCm%2B3YlxbFcp01kIJ45x1AF3cu%2FBlCFmj7TP0tYbpDYm5caKiQHN%2B3C3boRnCIQW3ujBn0r1a22%2BnJuFfJZZMnSrW%2BZLeMJDwfTFY2rTNrsKzlhW4tn%2FRvF0CEeo6kw%2BXFFb4RhRXRW7l85zfOMOnVxtkGOpYB5EQDl9hsG53PZq1fwL6aynhC8OUUAfywYMC8EX%2FR9mBDYLnGUhF5wZ4R%2BRb8%2FnKCGVpj6LyinxSfsR1EnEzpmQuojBAACKUTnVOkudloTaxDrDg9qwu%2FcYLNjTEBaHOw2IM5Uajh8yid2vDsik81eAD0IIRs%2FX3UXzmcB05wef%2F5TFcvpRzsYzSLeDqSweW5H2GBZj45&X-Amz-Signature=9745e8168962c7e194e43dd13c43f4ca22de5f0ea86e1bf258017f5b72812add&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ea10f2a00ed37b23&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SEELYZVG%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035232Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF1oN0e5zaHQftJmWjK8sYq8V28ATN%2FWEfDE45QjozoXAiEAiaiJ3zO7PSA0O5AbG3ovgGx8%2BEvA%2Fy7wmvr3LfZZbUEqlwQIsf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDE2adfQ9qt%2FRWjqTDyrrA4lCae2h%2FpKE4%2BREyhqQaQKrLTeLr7ZTsj8t4oS%2Fmx9nZark%2BpR%2B1G3PtQFpOW1E5WPkgIbk0EdM%2BRNWg52%2F%2F%2FHgiV%2BQfckVCR8a4kOnFeKKMlxctGzqKTQ1WtrEXyPH8gZ0hpeMLZ2PTccM053C1vynpqGxjWqpUjMJlolMfSw2KEpslp6ciVfNmb0KYe8N50xNb0NSaiiP8bgTnLAk0cufR0JZrOpEM%2FehGFg3KQnffAGdKIy8Raby1evYSy6G3domwq6AooNLJQ9MEcH8Mg4JHGHPpja%2FQSyMRJooUTo6750iUJm4gCIrAVffuZXOtlT0OozNkSlwsoCBv8sg3yhKR2JGR%2Fq%2BH5O5%2Bs%2FldZL9NPKtJNA7O4gj10sPYOCtgDyVwP9EP%2FN1YgV%2BusSL5b%2F4CckntB1xDQPxhDklJei1vz7Jla54P7GYAq4ZVjhN%2BCyfXuJ9bpakSMLa86SqCRma2cbAUdcPfyQSrX1EbCvJRlneADAtE2%2BMLYVn%2FGQCm%2B3YlxbFcp01kIJ45x1AF3cu%2FBlCFmj7TP0tYbpDYm5caKiQHN%2B3C3boRnCIQW3ujBn0r1a22%2BnJuFfJZZMnSrW%2BZLeMJDwfTFY2rTNrsKzlhW4tn%2FRvF0CEeo6kw%2BXFFb4RhRXRW7l85zfOMOnVxtkGOpYB5EQDl9hsG53PZq1fwL6aynhC8OUUAfywYMC8EX%2FR9mBDYLnGUhF5wZ4R%2BRb8%2FnKCGVpj6LyinxSfsR1EnEzpmQuojBAACKUTnVOkudloTaxDrDg9qwu%2FcYLNjTEBaHOw2IM5Uajh8yid2vDsik81eAD0IIRs%2FX3UXzmcB05wef%2F5TFcvpRzsYzSLeDqSweW5H2GBZj45&X-Amz-Signature=6881601cab956f169d41fcb97e6f69695dc5bbb30114b36d65210b2309c777c9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=41d7c7c66a315c6c&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SEELYZVG%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035232Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF1oN0e5zaHQftJmWjK8sYq8V28ATN%2FWEfDE45QjozoXAiEAiaiJ3zO7PSA0O5AbG3ovgGx8%2BEvA%2Fy7wmvr3LfZZbUEqlwQIsf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDE2adfQ9qt%2FRWjqTDyrrA4lCae2h%2FpKE4%2BREyhqQaQKrLTeLr7ZTsj8t4oS%2Fmx9nZark%2BpR%2B1G3PtQFpOW1E5WPkgIbk0EdM%2BRNWg52%2F%2F%2FHgiV%2BQfckVCR8a4kOnFeKKMlxctGzqKTQ1WtrEXyPH8gZ0hpeMLZ2PTccM053C1vynpqGxjWqpUjMJlolMfSw2KEpslp6ciVfNmb0KYe8N50xNb0NSaiiP8bgTnLAk0cufR0JZrOpEM%2FehGFg3KQnffAGdKIy8Raby1evYSy6G3domwq6AooNLJQ9MEcH8Mg4JHGHPpja%2FQSyMRJooUTo6750iUJm4gCIrAVffuZXOtlT0OozNkSlwsoCBv8sg3yhKR2JGR%2Fq%2BH5O5%2Bs%2FldZL9NPKtJNA7O4gj10sPYOCtgDyVwP9EP%2FN1YgV%2BusSL5b%2F4CckntB1xDQPxhDklJei1vz7Jla54P7GYAq4ZVjhN%2BCyfXuJ9bpakSMLa86SqCRma2cbAUdcPfyQSrX1EbCvJRlneADAtE2%2BMLYVn%2FGQCm%2B3YlxbFcp01kIJ45x1AF3cu%2FBlCFmj7TP0tYbpDYm5caKiQHN%2B3C3boRnCIQW3ujBn0r1a22%2BnJuFfJZZMnSrW%2BZLeMJDwfTFY2rTNrsKzlhW4tn%2FRvF0CEeo6kw%2BXFFb4RhRXRW7l85zfOMOnVxtkGOpYB5EQDl9hsG53PZq1fwL6aynhC8OUUAfywYMC8EX%2FR9mBDYLnGUhF5wZ4R%2BRb8%2FnKCGVpj6LyinxSfsR1EnEzpmQuojBAACKUTnVOkudloTaxDrDg9qwu%2FcYLNjTEBaHOw2IM5Uajh8yid2vDsik81eAD0IIRs%2FX3UXzmcB05wef%2F5TFcvpRzsYzSLeDqSweW5H2GBZj45&X-Amz-Signature=6a159dc21ed9d3ff58af50141e905e16db3854683e2e0eb1708d1877545c14e9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a12adf6413f70aea&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SEELYZVG%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035232Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF1oN0e5zaHQftJmWjK8sYq8V28ATN%2FWEfDE45QjozoXAiEAiaiJ3zO7PSA0O5AbG3ovgGx8%2BEvA%2Fy7wmvr3LfZZbUEqlwQIsf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDE2adfQ9qt%2FRWjqTDyrrA4lCae2h%2FpKE4%2BREyhqQaQKrLTeLr7ZTsj8t4oS%2Fmx9nZark%2BpR%2B1G3PtQFpOW1E5WPkgIbk0EdM%2BRNWg52%2F%2F%2FHgiV%2BQfckVCR8a4kOnFeKKMlxctGzqKTQ1WtrEXyPH8gZ0hpeMLZ2PTccM053C1vynpqGxjWqpUjMJlolMfSw2KEpslp6ciVfNmb0KYe8N50xNb0NSaiiP8bgTnLAk0cufR0JZrOpEM%2FehGFg3KQnffAGdKIy8Raby1evYSy6G3domwq6AooNLJQ9MEcH8Mg4JHGHPpja%2FQSyMRJooUTo6750iUJm4gCIrAVffuZXOtlT0OozNkSlwsoCBv8sg3yhKR2JGR%2Fq%2BH5O5%2Bs%2FldZL9NPKtJNA7O4gj10sPYOCtgDyVwP9EP%2FN1YgV%2BusSL5b%2F4CckntB1xDQPxhDklJei1vz7Jla54P7GYAq4ZVjhN%2BCyfXuJ9bpakSMLa86SqCRma2cbAUdcPfyQSrX1EbCvJRlneADAtE2%2BMLYVn%2FGQCm%2B3YlxbFcp01kIJ45x1AF3cu%2FBlCFmj7TP0tYbpDYm5caKiQHN%2B3C3boRnCIQW3ujBn0r1a22%2BnJuFfJZZMnSrW%2BZLeMJDwfTFY2rTNrsKzlhW4tn%2FRvF0CEeo6kw%2BXFFb4RhRXRW7l85zfOMOnVxtkGOpYB5EQDl9hsG53PZq1fwL6aynhC8OUUAfywYMC8EX%2FR9mBDYLnGUhF5wZ4R%2BRb8%2FnKCGVpj6LyinxSfsR1EnEzpmQuojBAACKUTnVOkudloTaxDrDg9qwu%2FcYLNjTEBaHOw2IM5Uajh8yid2vDsik81eAD0IIRs%2FX3UXzmcB05wef%2F5TFcvpRzsYzSLeDqSweW5H2GBZj45&X-Amz-Signature=15e0f841807aff31e4239894c74a1db4d762466aabebfec59f8b6cbc76c09ced&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=48c5c1ec2fcec624&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SEELYZVG%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035232Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF1oN0e5zaHQftJmWjK8sYq8V28ATN%2FWEfDE45QjozoXAiEAiaiJ3zO7PSA0O5AbG3ovgGx8%2BEvA%2Fy7wmvr3LfZZbUEqlwQIsf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDE2adfQ9qt%2FRWjqTDyrrA4lCae2h%2FpKE4%2BREyhqQaQKrLTeLr7ZTsj8t4oS%2Fmx9nZark%2BpR%2B1G3PtQFpOW1E5WPkgIbk0EdM%2BRNWg52%2F%2F%2FHgiV%2BQfckVCR8a4kOnFeKKMlxctGzqKTQ1WtrEXyPH8gZ0hpeMLZ2PTccM053C1vynpqGxjWqpUjMJlolMfSw2KEpslp6ciVfNmb0KYe8N50xNb0NSaiiP8bgTnLAk0cufR0JZrOpEM%2FehGFg3KQnffAGdKIy8Raby1evYSy6G3domwq6AooNLJQ9MEcH8Mg4JHGHPpja%2FQSyMRJooUTo6750iUJm4gCIrAVffuZXOtlT0OozNkSlwsoCBv8sg3yhKR2JGR%2Fq%2BH5O5%2Bs%2FldZL9NPKtJNA7O4gj10sPYOCtgDyVwP9EP%2FN1YgV%2BusSL5b%2F4CckntB1xDQPxhDklJei1vz7Jla54P7GYAq4ZVjhN%2BCyfXuJ9bpakSMLa86SqCRma2cbAUdcPfyQSrX1EbCvJRlneADAtE2%2BMLYVn%2FGQCm%2B3YlxbFcp01kIJ45x1AF3cu%2FBlCFmj7TP0tYbpDYm5caKiQHN%2B3C3boRnCIQW3ujBn0r1a22%2BnJuFfJZZMnSrW%2BZLeMJDwfTFY2rTNrsKzlhW4tn%2FRvF0CEeo6kw%2BXFFb4RhRXRW7l85zfOMOnVxtkGOpYB5EQDl9hsG53PZq1fwL6aynhC8OUUAfywYMC8EX%2FR9mBDYLnGUhF5wZ4R%2BRb8%2FnKCGVpj6LyinxSfsR1EnEzpmQuojBAACKUTnVOkudloTaxDrDg9qwu%2FcYLNjTEBaHOw2IM5Uajh8yid2vDsik81eAD0IIRs%2FX3UXzmcB05wef%2F5TFcvpRzsYzSLeDqSweW5H2GBZj45&X-Amz-Signature=59ccb1f68f64d04322ff929b62b61a87c046d4e67abb5f08816a6498551603b8&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=af5c94fc20c63717&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SEELYZVG%2F20261228%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261228T035232Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEOn%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIF1oN0e5zaHQftJmWjK8sYq8V28ATN%2FWEfDE45QjozoXAiEAiaiJ3zO7PSA0O5AbG3ovgGx8%2BEvA%2Fy7wmvr3LfZZbUEqlwQIsf%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDE2adfQ9qt%2FRWjqTDyrrA4lCae2h%2FpKE4%2BREyhqQaQKrLTeLr7ZTsj8t4oS%2Fmx9nZark%2BpR%2B1G3PtQFpOW1E5WPkgIbk0EdM%2BRNWg52%2F%2F%2FHgiV%2BQfckVCR8a4kOnFeKKMlxctGzqKTQ1WtrEXyPH8gZ0hpeMLZ2PTccM053C1vynpqGxjWqpUjMJlolMfSw2KEpslp6ciVfNmb0KYe8N50xNb0NSaiiP8bgTnLAk0cufR0JZrOpEM%2FehGFg3KQnffAGdKIy8Raby1evYSy6G3domwq6AooNLJQ9MEcH8Mg4JHGHPpja%2FQSyMRJooUTo6750iUJm4gCIrAVffuZXOtlT0OozNkSlwsoCBv8sg3yhKR2JGR%2Fq%2BH5O5%2Bs%2FldZL9NPKtJNA7O4gj10sPYOCtgDyVwP9EP%2FN1YgV%2BusSL5b%2F4CckntB1xDQPxhDklJei1vz7Jla54P7GYAq4ZVjhN%2BCyfXuJ9bpakSMLa86SqCRma2cbAUdcPfyQSrX1EbCvJRlneADAtE2%2BMLYVn%2FGQCm%2B3YlxbFcp01kIJ45x1AF3cu%2FBlCFmj7TP0tYbpDYm5caKiQHN%2B3C3boRnCIQW3ujBn0r1a22%2BnJuFfJZZMnSrW%2BZLeMJDwfTFY2rTNrsKzlhW4tn%2FRvF0CEeo6kw%2BXFFb4RhRXRW7l85zfOMOnVxtkGOpYB5EQDl9hsG53PZq1fwL6aynhC8OUUAfywYMC8EX%2FR9mBDYLnGUhF5wZ4R%2BRb8%2FnKCGVpj6LyinxSfsR1EnEzpmQuojBAACKUTnVOkudloTaxDrDg9qwu%2FcYLNjTEBaHOw2IM5Uajh8yid2vDsik81eAD0IIRs%2FX3UXzmcB05wef%2F5TFcvpRzsYzSLeDqSweW5H2GBZj45&X-Amz-Signature=1544a90f3a4ba6b80a1f8be8cb64f9cb1eaccc9dbd464307df1c9c2529d1a575&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4a9d506414b2b773&x-notion-source=api)
