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
fetched_at: '2026-12-24T04:04:41.761Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664WL2RGXL%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040436Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCe3g%2BzWX1jxIitHwgDAn8abiQK9p0pa8SfdrbN%2FMlN6wIhAIeY9RQVWakl3XkzbHt3sxsL%2B1g%2FpxHk5FH4hKGfvZedKo4ECFQQABoMNjM3NDIzMTgzODA1IgxE7rqm4APqchVdz4Qq6wPrGrNERjizptOmh4TqHoUveGM%2FTIZI4u8eoEAsaT3N353CIji9Bdg0gcJjVi8naqUZNrhRz4YDLZ9YL1mFphbWBdDDGcoxRQ0AZzAPiyK54BR0B8AH8y1565%2Bs7JoIlw7lGqUH6vZHYqa39cPcKePVjD8QO82FU4BAC84gTFgvds%2BV2h91e12CsbRkKvfBEmciOCfUOy%2BaKsVEA5P9mntzD6WJIvxeTKwDoZbuM3g59YreRB2Yc6M0lBk3gndTCs97a6VqGTxodkSMDsAZk9oNFfDGaZTDEaudsL1GCuY05shwfXfIKaOb3wymgXyzFwgPFFG7M2v4jjEpY7%2BwWvk8QtvbgPMc1gYHb09KQUzEtfV7PPkcRqtgFSAqPqcsdNXVPuDBa0ky%2Bji0GF2lN9EWcaH4Oi9mgPgETBEzhWNYq65J4bT393fusFhqh3a44RhYoUuOlfTanIR00xyBOD3csoIVLMJsPqvrVCV%2FXLYxhO0qo7pHJ0ebSBbDsG2cpXCPoKGAzQ2rwRhUnmuE40dnLAaOGdmIM%2Fbd47acD%2F6IUUPFYGVcaqwTPyuBNOPmV%2Bol0H2htHEHG%2BoeuEv3iL4uii%2BEB9TSUkBdSEmMTD3bJqCSbDTdIW17pk9P4O8SXilscVO0E5r%2F1iqC7DCml7LZBjqVAZMedY%2FebiNROYFEPnHsvkdnF3K2Mn%2B5AgJjnsrh5jBVd8YMBx5YMrUANTQjUTVCVfUZ8Sq%2FpedH2gB9upjct5dPpiekbC785f4ne8ogTvFjO2sAqI23bHRS5Q18ETj6ee%2BaqPbE3y0Qcw99Vv%2B0wfrqp3mlwraJxAPhww60bw42fBelzcJvJEfed%2F5BP%2BI%2Fhrh5KmaT&X-Amz-Signature=5b361ef0083de6bf89d72d5e59d932ddbbf74b3209bc74299b7333eb70f03736&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d10669b84c897e08&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664WL2RGXL%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040436Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCe3g%2BzWX1jxIitHwgDAn8abiQK9p0pa8SfdrbN%2FMlN6wIhAIeY9RQVWakl3XkzbHt3sxsL%2B1g%2FpxHk5FH4hKGfvZedKo4ECFQQABoMNjM3NDIzMTgzODA1IgxE7rqm4APqchVdz4Qq6wPrGrNERjizptOmh4TqHoUveGM%2FTIZI4u8eoEAsaT3N353CIji9Bdg0gcJjVi8naqUZNrhRz4YDLZ9YL1mFphbWBdDDGcoxRQ0AZzAPiyK54BR0B8AH8y1565%2Bs7JoIlw7lGqUH6vZHYqa39cPcKePVjD8QO82FU4BAC84gTFgvds%2BV2h91e12CsbRkKvfBEmciOCfUOy%2BaKsVEA5P9mntzD6WJIvxeTKwDoZbuM3g59YreRB2Yc6M0lBk3gndTCs97a6VqGTxodkSMDsAZk9oNFfDGaZTDEaudsL1GCuY05shwfXfIKaOb3wymgXyzFwgPFFG7M2v4jjEpY7%2BwWvk8QtvbgPMc1gYHb09KQUzEtfV7PPkcRqtgFSAqPqcsdNXVPuDBa0ky%2Bji0GF2lN9EWcaH4Oi9mgPgETBEzhWNYq65J4bT393fusFhqh3a44RhYoUuOlfTanIR00xyBOD3csoIVLMJsPqvrVCV%2FXLYxhO0qo7pHJ0ebSBbDsG2cpXCPoKGAzQ2rwRhUnmuE40dnLAaOGdmIM%2Fbd47acD%2F6IUUPFYGVcaqwTPyuBNOPmV%2Bol0H2htHEHG%2BoeuEv3iL4uii%2BEB9TSUkBdSEmMTD3bJqCSbDTdIW17pk9P4O8SXilscVO0E5r%2F1iqC7DCml7LZBjqVAZMedY%2FebiNROYFEPnHsvkdnF3K2Mn%2B5AgJjnsrh5jBVd8YMBx5YMrUANTQjUTVCVfUZ8Sq%2FpedH2gB9upjct5dPpiekbC785f4ne8ogTvFjO2sAqI23bHRS5Q18ETj6ee%2BaqPbE3y0Qcw99Vv%2B0wfrqp3mlwraJxAPhww60bw42fBelzcJvJEfed%2F5BP%2BI%2Fhrh5KmaT&X-Amz-Signature=1b75672fe0801005afde547e230e930b6121f75524deb3bce077e7a12b8372ca&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e47c1dcb8105d392&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664WL2RGXL%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040436Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCe3g%2BzWX1jxIitHwgDAn8abiQK9p0pa8SfdrbN%2FMlN6wIhAIeY9RQVWakl3XkzbHt3sxsL%2B1g%2FpxHk5FH4hKGfvZedKo4ECFQQABoMNjM3NDIzMTgzODA1IgxE7rqm4APqchVdz4Qq6wPrGrNERjizptOmh4TqHoUveGM%2FTIZI4u8eoEAsaT3N353CIji9Bdg0gcJjVi8naqUZNrhRz4YDLZ9YL1mFphbWBdDDGcoxRQ0AZzAPiyK54BR0B8AH8y1565%2Bs7JoIlw7lGqUH6vZHYqa39cPcKePVjD8QO82FU4BAC84gTFgvds%2BV2h91e12CsbRkKvfBEmciOCfUOy%2BaKsVEA5P9mntzD6WJIvxeTKwDoZbuM3g59YreRB2Yc6M0lBk3gndTCs97a6VqGTxodkSMDsAZk9oNFfDGaZTDEaudsL1GCuY05shwfXfIKaOb3wymgXyzFwgPFFG7M2v4jjEpY7%2BwWvk8QtvbgPMc1gYHb09KQUzEtfV7PPkcRqtgFSAqPqcsdNXVPuDBa0ky%2Bji0GF2lN9EWcaH4Oi9mgPgETBEzhWNYq65J4bT393fusFhqh3a44RhYoUuOlfTanIR00xyBOD3csoIVLMJsPqvrVCV%2FXLYxhO0qo7pHJ0ebSBbDsG2cpXCPoKGAzQ2rwRhUnmuE40dnLAaOGdmIM%2Fbd47acD%2F6IUUPFYGVcaqwTPyuBNOPmV%2Bol0H2htHEHG%2BoeuEv3iL4uii%2BEB9TSUkBdSEmMTD3bJqCSbDTdIW17pk9P4O8SXilscVO0E5r%2F1iqC7DCml7LZBjqVAZMedY%2FebiNROYFEPnHsvkdnF3K2Mn%2B5AgJjnsrh5jBVd8YMBx5YMrUANTQjUTVCVfUZ8Sq%2FpedH2gB9upjct5dPpiekbC785f4ne8ogTvFjO2sAqI23bHRS5Q18ETj6ee%2BaqPbE3y0Qcw99Vv%2B0wfrqp3mlwraJxAPhww60bw42fBelzcJvJEfed%2F5BP%2BI%2Fhrh5KmaT&X-Amz-Signature=e2e02bab7e38a9756a39447ccd9eaee6a49bf3474c05624a894d976f365b13ae&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=46f0b7368393909d&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664WL2RGXL%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040436Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCe3g%2BzWX1jxIitHwgDAn8abiQK9p0pa8SfdrbN%2FMlN6wIhAIeY9RQVWakl3XkzbHt3sxsL%2B1g%2FpxHk5FH4hKGfvZedKo4ECFQQABoMNjM3NDIzMTgzODA1IgxE7rqm4APqchVdz4Qq6wPrGrNERjizptOmh4TqHoUveGM%2FTIZI4u8eoEAsaT3N353CIji9Bdg0gcJjVi8naqUZNrhRz4YDLZ9YL1mFphbWBdDDGcoxRQ0AZzAPiyK54BR0B8AH8y1565%2Bs7JoIlw7lGqUH6vZHYqa39cPcKePVjD8QO82FU4BAC84gTFgvds%2BV2h91e12CsbRkKvfBEmciOCfUOy%2BaKsVEA5P9mntzD6WJIvxeTKwDoZbuM3g59YreRB2Yc6M0lBk3gndTCs97a6VqGTxodkSMDsAZk9oNFfDGaZTDEaudsL1GCuY05shwfXfIKaOb3wymgXyzFwgPFFG7M2v4jjEpY7%2BwWvk8QtvbgPMc1gYHb09KQUzEtfV7PPkcRqtgFSAqPqcsdNXVPuDBa0ky%2Bji0GF2lN9EWcaH4Oi9mgPgETBEzhWNYq65J4bT393fusFhqh3a44RhYoUuOlfTanIR00xyBOD3csoIVLMJsPqvrVCV%2FXLYxhO0qo7pHJ0ebSBbDsG2cpXCPoKGAzQ2rwRhUnmuE40dnLAaOGdmIM%2Fbd47acD%2F6IUUPFYGVcaqwTPyuBNOPmV%2Bol0H2htHEHG%2BoeuEv3iL4uii%2BEB9TSUkBdSEmMTD3bJqCSbDTdIW17pk9P4O8SXilscVO0E5r%2F1iqC7DCml7LZBjqVAZMedY%2FebiNROYFEPnHsvkdnF3K2Mn%2B5AgJjnsrh5jBVd8YMBx5YMrUANTQjUTVCVfUZ8Sq%2FpedH2gB9upjct5dPpiekbC785f4ne8ogTvFjO2sAqI23bHRS5Q18ETj6ee%2BaqPbE3y0Qcw99Vv%2B0wfrqp3mlwraJxAPhww60bw42fBelzcJvJEfed%2F5BP%2BI%2Fhrh5KmaT&X-Amz-Signature=59ab04ccf92769aaee10bc600811649b716b7a3a8515964b01dccff429373d2d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9cb6d0a71c77d646&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664WL2RGXL%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040436Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCe3g%2BzWX1jxIitHwgDAn8abiQK9p0pa8SfdrbN%2FMlN6wIhAIeY9RQVWakl3XkzbHt3sxsL%2B1g%2FpxHk5FH4hKGfvZedKo4ECFQQABoMNjM3NDIzMTgzODA1IgxE7rqm4APqchVdz4Qq6wPrGrNERjizptOmh4TqHoUveGM%2FTIZI4u8eoEAsaT3N353CIji9Bdg0gcJjVi8naqUZNrhRz4YDLZ9YL1mFphbWBdDDGcoxRQ0AZzAPiyK54BR0B8AH8y1565%2Bs7JoIlw7lGqUH6vZHYqa39cPcKePVjD8QO82FU4BAC84gTFgvds%2BV2h91e12CsbRkKvfBEmciOCfUOy%2BaKsVEA5P9mntzD6WJIvxeTKwDoZbuM3g59YreRB2Yc6M0lBk3gndTCs97a6VqGTxodkSMDsAZk9oNFfDGaZTDEaudsL1GCuY05shwfXfIKaOb3wymgXyzFwgPFFG7M2v4jjEpY7%2BwWvk8QtvbgPMc1gYHb09KQUzEtfV7PPkcRqtgFSAqPqcsdNXVPuDBa0ky%2Bji0GF2lN9EWcaH4Oi9mgPgETBEzhWNYq65J4bT393fusFhqh3a44RhYoUuOlfTanIR00xyBOD3csoIVLMJsPqvrVCV%2FXLYxhO0qo7pHJ0ebSBbDsG2cpXCPoKGAzQ2rwRhUnmuE40dnLAaOGdmIM%2Fbd47acD%2F6IUUPFYGVcaqwTPyuBNOPmV%2Bol0H2htHEHG%2BoeuEv3iL4uii%2BEB9TSUkBdSEmMTD3bJqCSbDTdIW17pk9P4O8SXilscVO0E5r%2F1iqC7DCml7LZBjqVAZMedY%2FebiNROYFEPnHsvkdnF3K2Mn%2B5AgJjnsrh5jBVd8YMBx5YMrUANTQjUTVCVfUZ8Sq%2FpedH2gB9upjct5dPpiekbC785f4ne8ogTvFjO2sAqI23bHRS5Q18ETj6ee%2BaqPbE3y0Qcw99Vv%2B0wfrqp3mlwraJxAPhww60bw42fBelzcJvJEfed%2F5BP%2BI%2Fhrh5KmaT&X-Amz-Signature=0acd2ffbd122d11599f7e9fbe31fb19cd99ec28dfc779b96629ef1d38b44f5c4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=907ce5c4542e354f&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664WL2RGXL%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040436Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCe3g%2BzWX1jxIitHwgDAn8abiQK9p0pa8SfdrbN%2FMlN6wIhAIeY9RQVWakl3XkzbHt3sxsL%2B1g%2FpxHk5FH4hKGfvZedKo4ECFQQABoMNjM3NDIzMTgzODA1IgxE7rqm4APqchVdz4Qq6wPrGrNERjizptOmh4TqHoUveGM%2FTIZI4u8eoEAsaT3N353CIji9Bdg0gcJjVi8naqUZNrhRz4YDLZ9YL1mFphbWBdDDGcoxRQ0AZzAPiyK54BR0B8AH8y1565%2Bs7JoIlw7lGqUH6vZHYqa39cPcKePVjD8QO82FU4BAC84gTFgvds%2BV2h91e12CsbRkKvfBEmciOCfUOy%2BaKsVEA5P9mntzD6WJIvxeTKwDoZbuM3g59YreRB2Yc6M0lBk3gndTCs97a6VqGTxodkSMDsAZk9oNFfDGaZTDEaudsL1GCuY05shwfXfIKaOb3wymgXyzFwgPFFG7M2v4jjEpY7%2BwWvk8QtvbgPMc1gYHb09KQUzEtfV7PPkcRqtgFSAqPqcsdNXVPuDBa0ky%2Bji0GF2lN9EWcaH4Oi9mgPgETBEzhWNYq65J4bT393fusFhqh3a44RhYoUuOlfTanIR00xyBOD3csoIVLMJsPqvrVCV%2FXLYxhO0qo7pHJ0ebSBbDsG2cpXCPoKGAzQ2rwRhUnmuE40dnLAaOGdmIM%2Fbd47acD%2F6IUUPFYGVcaqwTPyuBNOPmV%2Bol0H2htHEHG%2BoeuEv3iL4uii%2BEB9TSUkBdSEmMTD3bJqCSbDTdIW17pk9P4O8SXilscVO0E5r%2F1iqC7DCml7LZBjqVAZMedY%2FebiNROYFEPnHsvkdnF3K2Mn%2B5AgJjnsrh5jBVd8YMBx5YMrUANTQjUTVCVfUZ8Sq%2FpedH2gB9upjct5dPpiekbC785f4ne8ogTvFjO2sAqI23bHRS5Q18ETj6ee%2BaqPbE3y0Qcw99Vv%2B0wfrqp3mlwraJxAPhww60bw42fBelzcJvJEfed%2F5BP%2BI%2Fhrh5KmaT&X-Amz-Signature=5cb225584ef3b50756729bc1685e2acf97646633739f454d9bed94a4f3de3c7c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=12b38143ddd01f6e&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664WL2RGXL%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040436Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCe3g%2BzWX1jxIitHwgDAn8abiQK9p0pa8SfdrbN%2FMlN6wIhAIeY9RQVWakl3XkzbHt3sxsL%2B1g%2FpxHk5FH4hKGfvZedKo4ECFQQABoMNjM3NDIzMTgzODA1IgxE7rqm4APqchVdz4Qq6wPrGrNERjizptOmh4TqHoUveGM%2FTIZI4u8eoEAsaT3N353CIji9Bdg0gcJjVi8naqUZNrhRz4YDLZ9YL1mFphbWBdDDGcoxRQ0AZzAPiyK54BR0B8AH8y1565%2Bs7JoIlw7lGqUH6vZHYqa39cPcKePVjD8QO82FU4BAC84gTFgvds%2BV2h91e12CsbRkKvfBEmciOCfUOy%2BaKsVEA5P9mntzD6WJIvxeTKwDoZbuM3g59YreRB2Yc6M0lBk3gndTCs97a6VqGTxodkSMDsAZk9oNFfDGaZTDEaudsL1GCuY05shwfXfIKaOb3wymgXyzFwgPFFG7M2v4jjEpY7%2BwWvk8QtvbgPMc1gYHb09KQUzEtfV7PPkcRqtgFSAqPqcsdNXVPuDBa0ky%2Bji0GF2lN9EWcaH4Oi9mgPgETBEzhWNYq65J4bT393fusFhqh3a44RhYoUuOlfTanIR00xyBOD3csoIVLMJsPqvrVCV%2FXLYxhO0qo7pHJ0ebSBbDsG2cpXCPoKGAzQ2rwRhUnmuE40dnLAaOGdmIM%2Fbd47acD%2F6IUUPFYGVcaqwTPyuBNOPmV%2Bol0H2htHEHG%2BoeuEv3iL4uii%2BEB9TSUkBdSEmMTD3bJqCSbDTdIW17pk9P4O8SXilscVO0E5r%2F1iqC7DCml7LZBjqVAZMedY%2FebiNROYFEPnHsvkdnF3K2Mn%2B5AgJjnsrh5jBVd8YMBx5YMrUANTQjUTVCVfUZ8Sq%2FpedH2gB9upjct5dPpiekbC785f4ne8ogTvFjO2sAqI23bHRS5Q18ETj6ee%2BaqPbE3y0Qcw99Vv%2B0wfrqp3mlwraJxAPhww60bw42fBelzcJvJEfed%2F5BP%2BI%2Fhrh5KmaT&X-Amz-Signature=ca66aaa29ffcfe4236f8ad7e4a23ee1cfe48aadc60c1f48979261ee26fdc7eb9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=e79929d60cb98db7&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664WL2RGXL%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040436Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCe3g%2BzWX1jxIitHwgDAn8abiQK9p0pa8SfdrbN%2FMlN6wIhAIeY9RQVWakl3XkzbHt3sxsL%2B1g%2FpxHk5FH4hKGfvZedKo4ECFQQABoMNjM3NDIzMTgzODA1IgxE7rqm4APqchVdz4Qq6wPrGrNERjizptOmh4TqHoUveGM%2FTIZI4u8eoEAsaT3N353CIji9Bdg0gcJjVi8naqUZNrhRz4YDLZ9YL1mFphbWBdDDGcoxRQ0AZzAPiyK54BR0B8AH8y1565%2Bs7JoIlw7lGqUH6vZHYqa39cPcKePVjD8QO82FU4BAC84gTFgvds%2BV2h91e12CsbRkKvfBEmciOCfUOy%2BaKsVEA5P9mntzD6WJIvxeTKwDoZbuM3g59YreRB2Yc6M0lBk3gndTCs97a6VqGTxodkSMDsAZk9oNFfDGaZTDEaudsL1GCuY05shwfXfIKaOb3wymgXyzFwgPFFG7M2v4jjEpY7%2BwWvk8QtvbgPMc1gYHb09KQUzEtfV7PPkcRqtgFSAqPqcsdNXVPuDBa0ky%2Bji0GF2lN9EWcaH4Oi9mgPgETBEzhWNYq65J4bT393fusFhqh3a44RhYoUuOlfTanIR00xyBOD3csoIVLMJsPqvrVCV%2FXLYxhO0qo7pHJ0ebSBbDsG2cpXCPoKGAzQ2rwRhUnmuE40dnLAaOGdmIM%2Fbd47acD%2F6IUUPFYGVcaqwTPyuBNOPmV%2Bol0H2htHEHG%2BoeuEv3iL4uii%2BEB9TSUkBdSEmMTD3bJqCSbDTdIW17pk9P4O8SXilscVO0E5r%2F1iqC7DCml7LZBjqVAZMedY%2FebiNROYFEPnHsvkdnF3K2Mn%2B5AgJjnsrh5jBVd8YMBx5YMrUANTQjUTVCVfUZ8Sq%2FpedH2gB9upjct5dPpiekbC785f4ne8ogTvFjO2sAqI23bHRS5Q18ETj6ee%2BaqPbE3y0Qcw99Vv%2B0wfrqp3mlwraJxAPhww60bw42fBelzcJvJEfed%2F5BP%2BI%2Fhrh5KmaT&X-Amz-Signature=ed4c554a5ad4f47f121a70e397dbdea44ee3f2be6152704e33712324f0de2fa7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2a2a9358355ae32e&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664WL2RGXL%2F20261224%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261224T040436Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEIv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCe3g%2BzWX1jxIitHwgDAn8abiQK9p0pa8SfdrbN%2FMlN6wIhAIeY9RQVWakl3XkzbHt3sxsL%2B1g%2FpxHk5FH4hKGfvZedKo4ECFQQABoMNjM3NDIzMTgzODA1IgxE7rqm4APqchVdz4Qq6wPrGrNERjizptOmh4TqHoUveGM%2FTIZI4u8eoEAsaT3N353CIji9Bdg0gcJjVi8naqUZNrhRz4YDLZ9YL1mFphbWBdDDGcoxRQ0AZzAPiyK54BR0B8AH8y1565%2Bs7JoIlw7lGqUH6vZHYqa39cPcKePVjD8QO82FU4BAC84gTFgvds%2BV2h91e12CsbRkKvfBEmciOCfUOy%2BaKsVEA5P9mntzD6WJIvxeTKwDoZbuM3g59YreRB2Yc6M0lBk3gndTCs97a6VqGTxodkSMDsAZk9oNFfDGaZTDEaudsL1GCuY05shwfXfIKaOb3wymgXyzFwgPFFG7M2v4jjEpY7%2BwWvk8QtvbgPMc1gYHb09KQUzEtfV7PPkcRqtgFSAqPqcsdNXVPuDBa0ky%2Bji0GF2lN9EWcaH4Oi9mgPgETBEzhWNYq65J4bT393fusFhqh3a44RhYoUuOlfTanIR00xyBOD3csoIVLMJsPqvrVCV%2FXLYxhO0qo7pHJ0ebSBbDsG2cpXCPoKGAzQ2rwRhUnmuE40dnLAaOGdmIM%2Fbd47acD%2F6IUUPFYGVcaqwTPyuBNOPmV%2Bol0H2htHEHG%2BoeuEv3iL4uii%2BEB9TSUkBdSEmMTD3bJqCSbDTdIW17pk9P4O8SXilscVO0E5r%2F1iqC7DCml7LZBjqVAZMedY%2FebiNROYFEPnHsvkdnF3K2Mn%2B5AgJjnsrh5jBVd8YMBx5YMrUANTQjUTVCVfUZ8Sq%2FpedH2gB9upjct5dPpiekbC785f4ne8ogTvFjO2sAqI23bHRS5Q18ETj6ee%2BaqPbE3y0Qcw99Vv%2B0wfrqp3mlwraJxAPhww60bw42fBelzcJvJEfed%2F5BP%2BI%2Fhrh5KmaT&X-Amz-Signature=62e37109dc7492c4799202721af8b00a429a04f5ed35ae612349af899e82be4a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=aa67abcdcdd1aab7&x-notion-source=api)
