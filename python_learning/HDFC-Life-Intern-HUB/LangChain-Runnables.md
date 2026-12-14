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
fetched_at: '2026-12-14T11:31:49.212Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664N5SG5TP%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T113141Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGn%2Bk2fkcmMZVzQVTNID8jaEtu5evNHgi1h2WFYTS3YsAiEAl2ZdLLo0TlrSSLxCKu%2BSbS5nIx%2BK8QngYv8hE%2BLE3JAq%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDHv3Ca%2FsPghoPJT0vyrcA6pecrXRfH0DxDVzwUccmCdOd60d%2F0gy%2F%2B3f1ErpyZ4W6RfT4%2FUB8q9ji9h5Hrr%2BqkOEoOygr1N%2BkreSXeDn5jZ7eJPfUMDkMbp3J1KYrd0uHE6y51oMv5F4Q6LGnS4gWSnxWroh2372fYj%2FzkDLroW%2Bn1%2FQpqSclwii0f4Jy5%2FCDchzmVit1PcOAasOnLjisERNMu0ftvgrFeIyBBmMBTAgVSJkkPaY45vdRMpcl7U5OZYZ2fKEi8vsPqW0HhZTiC2PLFyDOospsnJZL6%2F6FLPf7GauZnPQr%2FPgH5xKSR%2FVlnMjPfag7411ULFAvQys%2BCtFPF5DQ3IZkmNj0suXyRHloh1mpNys5nOZ62PDY7tWhjG5phQ33FGgsUfFvNJw3j8L%2Fd9qXSM8Src880fCyzTqLt030gH8%2FxiO%2FmX34juOY6pm%2F%2B1fp3GFKMQbTvHKkKllJwZGcrtbtf%2BEgdXgphhQw25NHpJpUOr1rWNcwabgtYR0GqxYJ3w9pZFsiXXx8HYu9pNDCLrQJhBhR8pjoKEJ9jplDzZ5cNI9MUV9l7RIxBob5bGeEwzRc4le9oY7BIzWdhgKYT3Z1kVUCyjey1fmeSi%2B1s9e8ZmJDJ1xRHfEgzvwOtrtjUpVmIF1MLT%2F%2FtgGOqUBnfIJnbuqrTOZNcDXiyNBFcyjdjuPFBIxdWBTBIhtdKtJKiBTrHaBSsHmMzpOmX%2FQ9rthSIXMGSc95XtUjfSB3ByYBGelR7sGlFyc%2FSqZTq5lFog38chZM%2B6P%2BY470oBvtdfcDiVtGPjPYSKBiUy1S8Pl3gxINuaBkCn1bsS7oz04b3GTFcgCyGB1h5aglewCGYQsKs6rTkBAscxydES3QSTUiI2M&X-Amz-Signature=f9e60815eb281b9906c6d5e9cb3bfe8980fcffa63c045753dcc1d494d8ea0770&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=281f45185857ffac&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664N5SG5TP%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T113141Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGn%2Bk2fkcmMZVzQVTNID8jaEtu5evNHgi1h2WFYTS3YsAiEAl2ZdLLo0TlrSSLxCKu%2BSbS5nIx%2BK8QngYv8hE%2BLE3JAq%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDHv3Ca%2FsPghoPJT0vyrcA6pecrXRfH0DxDVzwUccmCdOd60d%2F0gy%2F%2B3f1ErpyZ4W6RfT4%2FUB8q9ji9h5Hrr%2BqkOEoOygr1N%2BkreSXeDn5jZ7eJPfUMDkMbp3J1KYrd0uHE6y51oMv5F4Q6LGnS4gWSnxWroh2372fYj%2FzkDLroW%2Bn1%2FQpqSclwii0f4Jy5%2FCDchzmVit1PcOAasOnLjisERNMu0ftvgrFeIyBBmMBTAgVSJkkPaY45vdRMpcl7U5OZYZ2fKEi8vsPqW0HhZTiC2PLFyDOospsnJZL6%2F6FLPf7GauZnPQr%2FPgH5xKSR%2FVlnMjPfag7411ULFAvQys%2BCtFPF5DQ3IZkmNj0suXyRHloh1mpNys5nOZ62PDY7tWhjG5phQ33FGgsUfFvNJw3j8L%2Fd9qXSM8Src880fCyzTqLt030gH8%2FxiO%2FmX34juOY6pm%2F%2B1fp3GFKMQbTvHKkKllJwZGcrtbtf%2BEgdXgphhQw25NHpJpUOr1rWNcwabgtYR0GqxYJ3w9pZFsiXXx8HYu9pNDCLrQJhBhR8pjoKEJ9jplDzZ5cNI9MUV9l7RIxBob5bGeEwzRc4le9oY7BIzWdhgKYT3Z1kVUCyjey1fmeSi%2B1s9e8ZmJDJ1xRHfEgzvwOtrtjUpVmIF1MLT%2F%2FtgGOqUBnfIJnbuqrTOZNcDXiyNBFcyjdjuPFBIxdWBTBIhtdKtJKiBTrHaBSsHmMzpOmX%2FQ9rthSIXMGSc95XtUjfSB3ByYBGelR7sGlFyc%2FSqZTq5lFog38chZM%2B6P%2BY470oBvtdfcDiVtGPjPYSKBiUy1S8Pl3gxINuaBkCn1bsS7oz04b3GTFcgCyGB1h5aglewCGYQsKs6rTkBAscxydES3QSTUiI2M&X-Amz-Signature=f06dc49b4b973195e6b2c76a755ce2b9e1a8db3657a367cffe09f42ea02b9995&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8038f1f3c0980d26&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664N5SG5TP%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T113141Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGn%2Bk2fkcmMZVzQVTNID8jaEtu5evNHgi1h2WFYTS3YsAiEAl2ZdLLo0TlrSSLxCKu%2BSbS5nIx%2BK8QngYv8hE%2BLE3JAq%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDHv3Ca%2FsPghoPJT0vyrcA6pecrXRfH0DxDVzwUccmCdOd60d%2F0gy%2F%2B3f1ErpyZ4W6RfT4%2FUB8q9ji9h5Hrr%2BqkOEoOygr1N%2BkreSXeDn5jZ7eJPfUMDkMbp3J1KYrd0uHE6y51oMv5F4Q6LGnS4gWSnxWroh2372fYj%2FzkDLroW%2Bn1%2FQpqSclwii0f4Jy5%2FCDchzmVit1PcOAasOnLjisERNMu0ftvgrFeIyBBmMBTAgVSJkkPaY45vdRMpcl7U5OZYZ2fKEi8vsPqW0HhZTiC2PLFyDOospsnJZL6%2F6FLPf7GauZnPQr%2FPgH5xKSR%2FVlnMjPfag7411ULFAvQys%2BCtFPF5DQ3IZkmNj0suXyRHloh1mpNys5nOZ62PDY7tWhjG5phQ33FGgsUfFvNJw3j8L%2Fd9qXSM8Src880fCyzTqLt030gH8%2FxiO%2FmX34juOY6pm%2F%2B1fp3GFKMQbTvHKkKllJwZGcrtbtf%2BEgdXgphhQw25NHpJpUOr1rWNcwabgtYR0GqxYJ3w9pZFsiXXx8HYu9pNDCLrQJhBhR8pjoKEJ9jplDzZ5cNI9MUV9l7RIxBob5bGeEwzRc4le9oY7BIzWdhgKYT3Z1kVUCyjey1fmeSi%2B1s9e8ZmJDJ1xRHfEgzvwOtrtjUpVmIF1MLT%2F%2FtgGOqUBnfIJnbuqrTOZNcDXiyNBFcyjdjuPFBIxdWBTBIhtdKtJKiBTrHaBSsHmMzpOmX%2FQ9rthSIXMGSc95XtUjfSB3ByYBGelR7sGlFyc%2FSqZTq5lFog38chZM%2B6P%2BY470oBvtdfcDiVtGPjPYSKBiUy1S8Pl3gxINuaBkCn1bsS7oz04b3GTFcgCyGB1h5aglewCGYQsKs6rTkBAscxydES3QSTUiI2M&X-Amz-Signature=7b7299572b3714720a94c3def94f4b569844b70f1310eeef5f7fc6ecfb996022&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=4827c75ecc47e589&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664N5SG5TP%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T113141Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGn%2Bk2fkcmMZVzQVTNID8jaEtu5evNHgi1h2WFYTS3YsAiEAl2ZdLLo0TlrSSLxCKu%2BSbS5nIx%2BK8QngYv8hE%2BLE3JAq%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDHv3Ca%2FsPghoPJT0vyrcA6pecrXRfH0DxDVzwUccmCdOd60d%2F0gy%2F%2B3f1ErpyZ4W6RfT4%2FUB8q9ji9h5Hrr%2BqkOEoOygr1N%2BkreSXeDn5jZ7eJPfUMDkMbp3J1KYrd0uHE6y51oMv5F4Q6LGnS4gWSnxWroh2372fYj%2FzkDLroW%2Bn1%2FQpqSclwii0f4Jy5%2FCDchzmVit1PcOAasOnLjisERNMu0ftvgrFeIyBBmMBTAgVSJkkPaY45vdRMpcl7U5OZYZ2fKEi8vsPqW0HhZTiC2PLFyDOospsnJZL6%2F6FLPf7GauZnPQr%2FPgH5xKSR%2FVlnMjPfag7411ULFAvQys%2BCtFPF5DQ3IZkmNj0suXyRHloh1mpNys5nOZ62PDY7tWhjG5phQ33FGgsUfFvNJw3j8L%2Fd9qXSM8Src880fCyzTqLt030gH8%2FxiO%2FmX34juOY6pm%2F%2B1fp3GFKMQbTvHKkKllJwZGcrtbtf%2BEgdXgphhQw25NHpJpUOr1rWNcwabgtYR0GqxYJ3w9pZFsiXXx8HYu9pNDCLrQJhBhR8pjoKEJ9jplDzZ5cNI9MUV9l7RIxBob5bGeEwzRc4le9oY7BIzWdhgKYT3Z1kVUCyjey1fmeSi%2B1s9e8ZmJDJ1xRHfEgzvwOtrtjUpVmIF1MLT%2F%2FtgGOqUBnfIJnbuqrTOZNcDXiyNBFcyjdjuPFBIxdWBTBIhtdKtJKiBTrHaBSsHmMzpOmX%2FQ9rthSIXMGSc95XtUjfSB3ByYBGelR7sGlFyc%2FSqZTq5lFog38chZM%2B6P%2BY470oBvtdfcDiVtGPjPYSKBiUy1S8Pl3gxINuaBkCn1bsS7oz04b3GTFcgCyGB1h5aglewCGYQsKs6rTkBAscxydES3QSTUiI2M&X-Amz-Signature=7fafb6cd31f9bbe4b1a7b8535c7e07612f6e1e877a8c4a9014b7442ff9d5afad&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3bb69d8ec8aadeac&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664N5SG5TP%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T113141Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGn%2Bk2fkcmMZVzQVTNID8jaEtu5evNHgi1h2WFYTS3YsAiEAl2ZdLLo0TlrSSLxCKu%2BSbS5nIx%2BK8QngYv8hE%2BLE3JAq%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDHv3Ca%2FsPghoPJT0vyrcA6pecrXRfH0DxDVzwUccmCdOd60d%2F0gy%2F%2B3f1ErpyZ4W6RfT4%2FUB8q9ji9h5Hrr%2BqkOEoOygr1N%2BkreSXeDn5jZ7eJPfUMDkMbp3J1KYrd0uHE6y51oMv5F4Q6LGnS4gWSnxWroh2372fYj%2FzkDLroW%2Bn1%2FQpqSclwii0f4Jy5%2FCDchzmVit1PcOAasOnLjisERNMu0ftvgrFeIyBBmMBTAgVSJkkPaY45vdRMpcl7U5OZYZ2fKEi8vsPqW0HhZTiC2PLFyDOospsnJZL6%2F6FLPf7GauZnPQr%2FPgH5xKSR%2FVlnMjPfag7411ULFAvQys%2BCtFPF5DQ3IZkmNj0suXyRHloh1mpNys5nOZ62PDY7tWhjG5phQ33FGgsUfFvNJw3j8L%2Fd9qXSM8Src880fCyzTqLt030gH8%2FxiO%2FmX34juOY6pm%2F%2B1fp3GFKMQbTvHKkKllJwZGcrtbtf%2BEgdXgphhQw25NHpJpUOr1rWNcwabgtYR0GqxYJ3w9pZFsiXXx8HYu9pNDCLrQJhBhR8pjoKEJ9jplDzZ5cNI9MUV9l7RIxBob5bGeEwzRc4le9oY7BIzWdhgKYT3Z1kVUCyjey1fmeSi%2B1s9e8ZmJDJ1xRHfEgzvwOtrtjUpVmIF1MLT%2F%2FtgGOqUBnfIJnbuqrTOZNcDXiyNBFcyjdjuPFBIxdWBTBIhtdKtJKiBTrHaBSsHmMzpOmX%2FQ9rthSIXMGSc95XtUjfSB3ByYBGelR7sGlFyc%2FSqZTq5lFog38chZM%2B6P%2BY470oBvtdfcDiVtGPjPYSKBiUy1S8Pl3gxINuaBkCn1bsS7oz04b3GTFcgCyGB1h5aglewCGYQsKs6rTkBAscxydES3QSTUiI2M&X-Amz-Signature=804b510c84b58114c077a9069cbbf151d6a66d0588c7441e9abe7d94b15e2d59&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=52debaf6ebc11529&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664N5SG5TP%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T113141Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGn%2Bk2fkcmMZVzQVTNID8jaEtu5evNHgi1h2WFYTS3YsAiEAl2ZdLLo0TlrSSLxCKu%2BSbS5nIx%2BK8QngYv8hE%2BLE3JAq%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDHv3Ca%2FsPghoPJT0vyrcA6pecrXRfH0DxDVzwUccmCdOd60d%2F0gy%2F%2B3f1ErpyZ4W6RfT4%2FUB8q9ji9h5Hrr%2BqkOEoOygr1N%2BkreSXeDn5jZ7eJPfUMDkMbp3J1KYrd0uHE6y51oMv5F4Q6LGnS4gWSnxWroh2372fYj%2FzkDLroW%2Bn1%2FQpqSclwii0f4Jy5%2FCDchzmVit1PcOAasOnLjisERNMu0ftvgrFeIyBBmMBTAgVSJkkPaY45vdRMpcl7U5OZYZ2fKEi8vsPqW0HhZTiC2PLFyDOospsnJZL6%2F6FLPf7GauZnPQr%2FPgH5xKSR%2FVlnMjPfag7411ULFAvQys%2BCtFPF5DQ3IZkmNj0suXyRHloh1mpNys5nOZ62PDY7tWhjG5phQ33FGgsUfFvNJw3j8L%2Fd9qXSM8Src880fCyzTqLt030gH8%2FxiO%2FmX34juOY6pm%2F%2B1fp3GFKMQbTvHKkKllJwZGcrtbtf%2BEgdXgphhQw25NHpJpUOr1rWNcwabgtYR0GqxYJ3w9pZFsiXXx8HYu9pNDCLrQJhBhR8pjoKEJ9jplDzZ5cNI9MUV9l7RIxBob5bGeEwzRc4le9oY7BIzWdhgKYT3Z1kVUCyjey1fmeSi%2B1s9e8ZmJDJ1xRHfEgzvwOtrtjUpVmIF1MLT%2F%2FtgGOqUBnfIJnbuqrTOZNcDXiyNBFcyjdjuPFBIxdWBTBIhtdKtJKiBTrHaBSsHmMzpOmX%2FQ9rthSIXMGSc95XtUjfSB3ByYBGelR7sGlFyc%2FSqZTq5lFog38chZM%2B6P%2BY470oBvtdfcDiVtGPjPYSKBiUy1S8Pl3gxINuaBkCn1bsS7oz04b3GTFcgCyGB1h5aglewCGYQsKs6rTkBAscxydES3QSTUiI2M&X-Amz-Signature=0340141b49aac6171deef41ec6771e1f7e9ca3b488706e7fbeda56c862b7b6b3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=223b17e9cba52466&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664N5SG5TP%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T113141Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGn%2Bk2fkcmMZVzQVTNID8jaEtu5evNHgi1h2WFYTS3YsAiEAl2ZdLLo0TlrSSLxCKu%2BSbS5nIx%2BK8QngYv8hE%2BLE3JAq%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDHv3Ca%2FsPghoPJT0vyrcA6pecrXRfH0DxDVzwUccmCdOd60d%2F0gy%2F%2B3f1ErpyZ4W6RfT4%2FUB8q9ji9h5Hrr%2BqkOEoOygr1N%2BkreSXeDn5jZ7eJPfUMDkMbp3J1KYrd0uHE6y51oMv5F4Q6LGnS4gWSnxWroh2372fYj%2FzkDLroW%2Bn1%2FQpqSclwii0f4Jy5%2FCDchzmVit1PcOAasOnLjisERNMu0ftvgrFeIyBBmMBTAgVSJkkPaY45vdRMpcl7U5OZYZ2fKEi8vsPqW0HhZTiC2PLFyDOospsnJZL6%2F6FLPf7GauZnPQr%2FPgH5xKSR%2FVlnMjPfag7411ULFAvQys%2BCtFPF5DQ3IZkmNj0suXyRHloh1mpNys5nOZ62PDY7tWhjG5phQ33FGgsUfFvNJw3j8L%2Fd9qXSM8Src880fCyzTqLt030gH8%2FxiO%2FmX34juOY6pm%2F%2B1fp3GFKMQbTvHKkKllJwZGcrtbtf%2BEgdXgphhQw25NHpJpUOr1rWNcwabgtYR0GqxYJ3w9pZFsiXXx8HYu9pNDCLrQJhBhR8pjoKEJ9jplDzZ5cNI9MUV9l7RIxBob5bGeEwzRc4le9oY7BIzWdhgKYT3Z1kVUCyjey1fmeSi%2B1s9e8ZmJDJ1xRHfEgzvwOtrtjUpVmIF1MLT%2F%2FtgGOqUBnfIJnbuqrTOZNcDXiyNBFcyjdjuPFBIxdWBTBIhtdKtJKiBTrHaBSsHmMzpOmX%2FQ9rthSIXMGSc95XtUjfSB3ByYBGelR7sGlFyc%2FSqZTq5lFog38chZM%2B6P%2BY470oBvtdfcDiVtGPjPYSKBiUy1S8Pl3gxINuaBkCn1bsS7oz04b3GTFcgCyGB1h5aglewCGYQsKs6rTkBAscxydES3QSTUiI2M&X-Amz-Signature=a54099c864a7a873b51abb321e240e52e3ec76458a21c0432b6923fa56ff0998&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=da699bbbe863fe67&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664N5SG5TP%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T113141Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGn%2Bk2fkcmMZVzQVTNID8jaEtu5evNHgi1h2WFYTS3YsAiEAl2ZdLLo0TlrSSLxCKu%2BSbS5nIx%2BK8QngYv8hE%2BLE3JAq%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDHv3Ca%2FsPghoPJT0vyrcA6pecrXRfH0DxDVzwUccmCdOd60d%2F0gy%2F%2B3f1ErpyZ4W6RfT4%2FUB8q9ji9h5Hrr%2BqkOEoOygr1N%2BkreSXeDn5jZ7eJPfUMDkMbp3J1KYrd0uHE6y51oMv5F4Q6LGnS4gWSnxWroh2372fYj%2FzkDLroW%2Bn1%2FQpqSclwii0f4Jy5%2FCDchzmVit1PcOAasOnLjisERNMu0ftvgrFeIyBBmMBTAgVSJkkPaY45vdRMpcl7U5OZYZ2fKEi8vsPqW0HhZTiC2PLFyDOospsnJZL6%2F6FLPf7GauZnPQr%2FPgH5xKSR%2FVlnMjPfag7411ULFAvQys%2BCtFPF5DQ3IZkmNj0suXyRHloh1mpNys5nOZ62PDY7tWhjG5phQ33FGgsUfFvNJw3j8L%2Fd9qXSM8Src880fCyzTqLt030gH8%2FxiO%2FmX34juOY6pm%2F%2B1fp3GFKMQbTvHKkKllJwZGcrtbtf%2BEgdXgphhQw25NHpJpUOr1rWNcwabgtYR0GqxYJ3w9pZFsiXXx8HYu9pNDCLrQJhBhR8pjoKEJ9jplDzZ5cNI9MUV9l7RIxBob5bGeEwzRc4le9oY7BIzWdhgKYT3Z1kVUCyjey1fmeSi%2B1s9e8ZmJDJ1xRHfEgzvwOtrtjUpVmIF1MLT%2F%2FtgGOqUBnfIJnbuqrTOZNcDXiyNBFcyjdjuPFBIxdWBTBIhtdKtJKiBTrHaBSsHmMzpOmX%2FQ9rthSIXMGSc95XtUjfSB3ByYBGelR7sGlFyc%2FSqZTq5lFog38chZM%2B6P%2BY470oBvtdfcDiVtGPjPYSKBiUy1S8Pl3gxINuaBkCn1bsS7oz04b3GTFcgCyGB1h5aglewCGYQsKs6rTkBAscxydES3QSTUiI2M&X-Amz-Signature=d71bfa862da1b9722bffd7ee44579abf03d3798254ab0473e5543d0ef842f603&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d5bfbfe30aff9d22&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664N5SG5TP%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T113141Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIGn%2Bk2fkcmMZVzQVTNID8jaEtu5evNHgi1h2WFYTS3YsAiEAl2ZdLLo0TlrSSLxCKu%2BSbS5nIx%2BK8QngYv8hE%2BLE3JAq%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDHv3Ca%2FsPghoPJT0vyrcA6pecrXRfH0DxDVzwUccmCdOd60d%2F0gy%2F%2B3f1ErpyZ4W6RfT4%2FUB8q9ji9h5Hrr%2BqkOEoOygr1N%2BkreSXeDn5jZ7eJPfUMDkMbp3J1KYrd0uHE6y51oMv5F4Q6LGnS4gWSnxWroh2372fYj%2FzkDLroW%2Bn1%2FQpqSclwii0f4Jy5%2FCDchzmVit1PcOAasOnLjisERNMu0ftvgrFeIyBBmMBTAgVSJkkPaY45vdRMpcl7U5OZYZ2fKEi8vsPqW0HhZTiC2PLFyDOospsnJZL6%2F6FLPf7GauZnPQr%2FPgH5xKSR%2FVlnMjPfag7411ULFAvQys%2BCtFPF5DQ3IZkmNj0suXyRHloh1mpNys5nOZ62PDY7tWhjG5phQ33FGgsUfFvNJw3j8L%2Fd9qXSM8Src880fCyzTqLt030gH8%2FxiO%2FmX34juOY6pm%2F%2B1fp3GFKMQbTvHKkKllJwZGcrtbtf%2BEgdXgphhQw25NHpJpUOr1rWNcwabgtYR0GqxYJ3w9pZFsiXXx8HYu9pNDCLrQJhBhR8pjoKEJ9jplDzZ5cNI9MUV9l7RIxBob5bGeEwzRc4le9oY7BIzWdhgKYT3Z1kVUCyjey1fmeSi%2B1s9e8ZmJDJ1xRHfEgzvwOtrtjUpVmIF1MLT%2F%2FtgGOqUBnfIJnbuqrTOZNcDXiyNBFcyjdjuPFBIxdWBTBIhtdKtJKiBTrHaBSsHmMzpOmX%2FQ9rthSIXMGSc95XtUjfSB3ByYBGelR7sGlFyc%2FSqZTq5lFog38chZM%2B6P%2BY470oBvtdfcDiVtGPjPYSKBiUy1S8Pl3gxINuaBkCn1bsS7oz04b3GTFcgCyGB1h5aglewCGYQsKs6rTkBAscxydES3QSTUiI2M&X-Amz-Signature=4cd9d9ecd3a2d89d10d35369b25903a778b828a691836f3f3b6245fef4a790f9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8f44a3ad721f3f5e&x-notion-source=api)
