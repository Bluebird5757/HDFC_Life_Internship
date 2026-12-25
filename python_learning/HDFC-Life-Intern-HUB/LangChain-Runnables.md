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
fetched_at: '2026-12-25T03:50:49.729Z'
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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f594613c-b0e5-42cc-b2a7-c9612249366a/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WE2UYJOX%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T035045Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCdKo79Z0vjKNaeZ%2FK%2BXWn4gQjUwsbZXIc%2Bj6i1oqcTPAIgStTlJiLlmXA3VBbZHY%2BZb%2Ft%2FfmrWljGBLeyu5JAsRBYqjgQIZxAAGgw2Mzc0MjMxODM4MDUiDCvQH8%2B5f7DwVk2j7CrrA2joKpaHmfnwLRTDvcAHSuNvOcnZ3V4FIX5W8KhE477hkVFxjY4TJEgh4WH8Lc%2Fx%2B2Vk88ocDrzY07ZMRmMf1Z%2BPyHO5uBQvMZOivfCkGOT9W0CviAiiacq5G%2FCmGXCd8yZx115DRE%2F%2BGFLq8W2vVHULKOskCDWcMmD47w4Pe%2FGrTJ4XcoDSeLmG6Wv2mRxOFa9uj3mkPqGNXwfMyVXFItAxKcUBr2z9fLsIXgNVlmrji5NvRchYQVvEvDGUISvVRODvqv%2Bv8Fy4KMThEYWetltUrUhPuZnekqbS7PoKMpH3Skwb8nK6fsKFwJsEQ58433wbJ1kPBDx7b2sfinE2XiMV7j9D9m5aalQfzhD28GpN0Z9d404szCG4LzRPvTLwnsPmaTLw44UfrO2kWc%2B8QR%2BC4T6IkzMkaM7CV2YzWkzfLS0cC9J1zkVD2UKXkKIrwxwSA8Kq8PMy%2B%2F1ttZSw55rGVsLEEnfwf%2B%2B1xzx0u8dToyYOqXHa7BUsosFANAfRj81oMZrp4IkAdl0cuas5iDwhQxifjRd8Z0Acr%2Fmo%2FL7vjlILPvLtO3lih9lPsuGP%2BTigbF%2FawUBZntSNdA0DwHhoLmAKXx4Ibr0WJJXP%2FJLLTQHazU3Hs7EIWMg%2BWu%2BdRtB7dDpRJWJC4fpKMLG4ttkGOpYB1B4AkvmUMYbwH4zoH6x4LI0mhgGDus7R5Tc3UCKLLIkO3xXig2n1qQ16tH5Qxo4Lm1%2FUGC0eBTm%2Bn73VEQsgTNB8NZwsbEMm5pYdnPYFcSaIqhLJV%2FFWNtxnDFBQg2VQzr%2BsiXTb5M4UaX7dgB0fAVPr4W5e415EqAbuG%2FzJuz827kF0kmdtSE%2B7iKI4xIcWzY%2F8DBal&X-Amz-Signature=a2286803101e84f00775bfd35d596069c1270afb910d751b01c31fcf9bc08d77&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6f7efa21307b4efd&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/8764313f-ce9d-4009-a291-9c2ad9ecc998/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WE2UYJOX%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T035045Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCdKo79Z0vjKNaeZ%2FK%2BXWn4gQjUwsbZXIc%2Bj6i1oqcTPAIgStTlJiLlmXA3VBbZHY%2BZb%2Ft%2FfmrWljGBLeyu5JAsRBYqjgQIZxAAGgw2Mzc0MjMxODM4MDUiDCvQH8%2B5f7DwVk2j7CrrA2joKpaHmfnwLRTDvcAHSuNvOcnZ3V4FIX5W8KhE477hkVFxjY4TJEgh4WH8Lc%2Fx%2B2Vk88ocDrzY07ZMRmMf1Z%2BPyHO5uBQvMZOivfCkGOT9W0CviAiiacq5G%2FCmGXCd8yZx115DRE%2F%2BGFLq8W2vVHULKOskCDWcMmD47w4Pe%2FGrTJ4XcoDSeLmG6Wv2mRxOFa9uj3mkPqGNXwfMyVXFItAxKcUBr2z9fLsIXgNVlmrji5NvRchYQVvEvDGUISvVRODvqv%2Bv8Fy4KMThEYWetltUrUhPuZnekqbS7PoKMpH3Skwb8nK6fsKFwJsEQ58433wbJ1kPBDx7b2sfinE2XiMV7j9D9m5aalQfzhD28GpN0Z9d404szCG4LzRPvTLwnsPmaTLw44UfrO2kWc%2B8QR%2BC4T6IkzMkaM7CV2YzWkzfLS0cC9J1zkVD2UKXkKIrwxwSA8Kq8PMy%2B%2F1ttZSw55rGVsLEEnfwf%2B%2B1xzx0u8dToyYOqXHa7BUsosFANAfRj81oMZrp4IkAdl0cuas5iDwhQxifjRd8Z0Acr%2Fmo%2FL7vjlILPvLtO3lih9lPsuGP%2BTigbF%2FawUBZntSNdA0DwHhoLmAKXx4Ibr0WJJXP%2FJLLTQHazU3Hs7EIWMg%2BWu%2BdRtB7dDpRJWJC4fpKMLG4ttkGOpYB1B4AkvmUMYbwH4zoH6x4LI0mhgGDus7R5Tc3UCKLLIkO3xXig2n1qQ16tH5Qxo4Lm1%2FUGC0eBTm%2Bn73VEQsgTNB8NZwsbEMm5pYdnPYFcSaIqhLJV%2FFWNtxnDFBQg2VQzr%2BsiXTb5M4UaX7dgB0fAVPr4W5e415EqAbuG%2FzJuz827kF0kmdtSE%2B7iKI4xIcWzY%2F8DBal&X-Amz-Signature=3a253c226a9e263cf80a6542b9df1f93a2b00727e5cf560149fdda9b5317ed26&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9e9264bd2177f48e&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/53498049-019f-4c90-ac60-75e3dee65ea0/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WE2UYJOX%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T035045Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCdKo79Z0vjKNaeZ%2FK%2BXWn4gQjUwsbZXIc%2Bj6i1oqcTPAIgStTlJiLlmXA3VBbZHY%2BZb%2Ft%2FfmrWljGBLeyu5JAsRBYqjgQIZxAAGgw2Mzc0MjMxODM4MDUiDCvQH8%2B5f7DwVk2j7CrrA2joKpaHmfnwLRTDvcAHSuNvOcnZ3V4FIX5W8KhE477hkVFxjY4TJEgh4WH8Lc%2Fx%2B2Vk88ocDrzY07ZMRmMf1Z%2BPyHO5uBQvMZOivfCkGOT9W0CviAiiacq5G%2FCmGXCd8yZx115DRE%2F%2BGFLq8W2vVHULKOskCDWcMmD47w4Pe%2FGrTJ4XcoDSeLmG6Wv2mRxOFa9uj3mkPqGNXwfMyVXFItAxKcUBr2z9fLsIXgNVlmrji5NvRchYQVvEvDGUISvVRODvqv%2Bv8Fy4KMThEYWetltUrUhPuZnekqbS7PoKMpH3Skwb8nK6fsKFwJsEQ58433wbJ1kPBDx7b2sfinE2XiMV7j9D9m5aalQfzhD28GpN0Z9d404szCG4LzRPvTLwnsPmaTLw44UfrO2kWc%2B8QR%2BC4T6IkzMkaM7CV2YzWkzfLS0cC9J1zkVD2UKXkKIrwxwSA8Kq8PMy%2B%2F1ttZSw55rGVsLEEnfwf%2B%2B1xzx0u8dToyYOqXHa7BUsosFANAfRj81oMZrp4IkAdl0cuas5iDwhQxifjRd8Z0Acr%2Fmo%2FL7vjlILPvLtO3lih9lPsuGP%2BTigbF%2FawUBZntSNdA0DwHhoLmAKXx4Ibr0WJJXP%2FJLLTQHazU3Hs7EIWMg%2BWu%2BdRtB7dDpRJWJC4fpKMLG4ttkGOpYB1B4AkvmUMYbwH4zoH6x4LI0mhgGDus7R5Tc3UCKLLIkO3xXig2n1qQ16tH5Qxo4Lm1%2FUGC0eBTm%2Bn73VEQsgTNB8NZwsbEMm5pYdnPYFcSaIqhLJV%2FFWNtxnDFBQg2VQzr%2BsiXTb5M4UaX7dgB0fAVPr4W5e415EqAbuG%2FzJuz827kF0kmdtSE%2B7iKI4xIcWzY%2F8DBal&X-Amz-Signature=5f74eef0a38e1f870e045d4f83be4576fa53f9cd644e48ea32f2976d86b0dcf4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=9973538d4ba5db6b&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/f5d2802c-69e7-4aa3-8098-360e521dcfbf/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WE2UYJOX%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T035045Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCdKo79Z0vjKNaeZ%2FK%2BXWn4gQjUwsbZXIc%2Bj6i1oqcTPAIgStTlJiLlmXA3VBbZHY%2BZb%2Ft%2FfmrWljGBLeyu5JAsRBYqjgQIZxAAGgw2Mzc0MjMxODM4MDUiDCvQH8%2B5f7DwVk2j7CrrA2joKpaHmfnwLRTDvcAHSuNvOcnZ3V4FIX5W8KhE477hkVFxjY4TJEgh4WH8Lc%2Fx%2B2Vk88ocDrzY07ZMRmMf1Z%2BPyHO5uBQvMZOivfCkGOT9W0CviAiiacq5G%2FCmGXCd8yZx115DRE%2F%2BGFLq8W2vVHULKOskCDWcMmD47w4Pe%2FGrTJ4XcoDSeLmG6Wv2mRxOFa9uj3mkPqGNXwfMyVXFItAxKcUBr2z9fLsIXgNVlmrji5NvRchYQVvEvDGUISvVRODvqv%2Bv8Fy4KMThEYWetltUrUhPuZnekqbS7PoKMpH3Skwb8nK6fsKFwJsEQ58433wbJ1kPBDx7b2sfinE2XiMV7j9D9m5aalQfzhD28GpN0Z9d404szCG4LzRPvTLwnsPmaTLw44UfrO2kWc%2B8QR%2BC4T6IkzMkaM7CV2YzWkzfLS0cC9J1zkVD2UKXkKIrwxwSA8Kq8PMy%2B%2F1ttZSw55rGVsLEEnfwf%2B%2B1xzx0u8dToyYOqXHa7BUsosFANAfRj81oMZrp4IkAdl0cuas5iDwhQxifjRd8Z0Acr%2Fmo%2FL7vjlILPvLtO3lih9lPsuGP%2BTigbF%2FawUBZntSNdA0DwHhoLmAKXx4Ibr0WJJXP%2FJLLTQHazU3Hs7EIWMg%2BWu%2BdRtB7dDpRJWJC4fpKMLG4ttkGOpYB1B4AkvmUMYbwH4zoH6x4LI0mhgGDus7R5Tc3UCKLLIkO3xXig2n1qQ16tH5Qxo4Lm1%2FUGC0eBTm%2Bn73VEQsgTNB8NZwsbEMm5pYdnPYFcSaIqhLJV%2FFWNtxnDFBQg2VQzr%2BsiXTb5M4UaX7dgB0fAVPr4W5e415EqAbuG%2FzJuz827kF0kmdtSE%2B7iKI4xIcWzY%2F8DBal&X-Amz-Signature=5ef481fa4c07f1db4840f5496599275092e321fda81f66aeea83758ecc21e943&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=968d53fe2f0aa8a4&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/0937fb48-b760-420d-b65a-b46d547099f3/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WE2UYJOX%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T035045Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCdKo79Z0vjKNaeZ%2FK%2BXWn4gQjUwsbZXIc%2Bj6i1oqcTPAIgStTlJiLlmXA3VBbZHY%2BZb%2Ft%2FfmrWljGBLeyu5JAsRBYqjgQIZxAAGgw2Mzc0MjMxODM4MDUiDCvQH8%2B5f7DwVk2j7CrrA2joKpaHmfnwLRTDvcAHSuNvOcnZ3V4FIX5W8KhE477hkVFxjY4TJEgh4WH8Lc%2Fx%2B2Vk88ocDrzY07ZMRmMf1Z%2BPyHO5uBQvMZOivfCkGOT9W0CviAiiacq5G%2FCmGXCd8yZx115DRE%2F%2BGFLq8W2vVHULKOskCDWcMmD47w4Pe%2FGrTJ4XcoDSeLmG6Wv2mRxOFa9uj3mkPqGNXwfMyVXFItAxKcUBr2z9fLsIXgNVlmrji5NvRchYQVvEvDGUISvVRODvqv%2Bv8Fy4KMThEYWetltUrUhPuZnekqbS7PoKMpH3Skwb8nK6fsKFwJsEQ58433wbJ1kPBDx7b2sfinE2XiMV7j9D9m5aalQfzhD28GpN0Z9d404szCG4LzRPvTLwnsPmaTLw44UfrO2kWc%2B8QR%2BC4T6IkzMkaM7CV2YzWkzfLS0cC9J1zkVD2UKXkKIrwxwSA8Kq8PMy%2B%2F1ttZSw55rGVsLEEnfwf%2B%2B1xzx0u8dToyYOqXHa7BUsosFANAfRj81oMZrp4IkAdl0cuas5iDwhQxifjRd8Z0Acr%2Fmo%2FL7vjlILPvLtO3lih9lPsuGP%2BTigbF%2FawUBZntSNdA0DwHhoLmAKXx4Ibr0WJJXP%2FJLLTQHazU3Hs7EIWMg%2BWu%2BdRtB7dDpRJWJC4fpKMLG4ttkGOpYB1B4AkvmUMYbwH4zoH6x4LI0mhgGDus7R5Tc3UCKLLIkO3xXig2n1qQ16tH5Qxo4Lm1%2FUGC0eBTm%2Bn73VEQsgTNB8NZwsbEMm5pYdnPYFcSaIqhLJV%2FFWNtxnDFBQg2VQzr%2BsiXTb5M4UaX7dgB0fAVPr4W5e415EqAbuG%2FzJuz827kF0kmdtSE%2B7iKI4xIcWzY%2F8DBal&X-Amz-Signature=8a62d4a2e7312c6172ea71c00b6c2bee0f95c70e15923e4afdca2269b277c68c&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=dacdab454f78c41d&x-notion-source=api)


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


![Screenshot_2026-08-26_232834.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/069680cc-03b0-4eac-b9db-bcc4495e9b78/Screenshot_2026-08-26_232834.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WE2UYJOX%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T035045Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCdKo79Z0vjKNaeZ%2FK%2BXWn4gQjUwsbZXIc%2Bj6i1oqcTPAIgStTlJiLlmXA3VBbZHY%2BZb%2Ft%2FfmrWljGBLeyu5JAsRBYqjgQIZxAAGgw2Mzc0MjMxODM4MDUiDCvQH8%2B5f7DwVk2j7CrrA2joKpaHmfnwLRTDvcAHSuNvOcnZ3V4FIX5W8KhE477hkVFxjY4TJEgh4WH8Lc%2Fx%2B2Vk88ocDrzY07ZMRmMf1Z%2BPyHO5uBQvMZOivfCkGOT9W0CviAiiacq5G%2FCmGXCd8yZx115DRE%2F%2BGFLq8W2vVHULKOskCDWcMmD47w4Pe%2FGrTJ4XcoDSeLmG6Wv2mRxOFa9uj3mkPqGNXwfMyVXFItAxKcUBr2z9fLsIXgNVlmrji5NvRchYQVvEvDGUISvVRODvqv%2Bv8Fy4KMThEYWetltUrUhPuZnekqbS7PoKMpH3Skwb8nK6fsKFwJsEQ58433wbJ1kPBDx7b2sfinE2XiMV7j9D9m5aalQfzhD28GpN0Z9d404szCG4LzRPvTLwnsPmaTLw44UfrO2kWc%2B8QR%2BC4T6IkzMkaM7CV2YzWkzfLS0cC9J1zkVD2UKXkKIrwxwSA8Kq8PMy%2B%2F1ttZSw55rGVsLEEnfwf%2B%2B1xzx0u8dToyYOqXHa7BUsosFANAfRj81oMZrp4IkAdl0cuas5iDwhQxifjRd8Z0Acr%2Fmo%2FL7vjlILPvLtO3lih9lPsuGP%2BTigbF%2FawUBZntSNdA0DwHhoLmAKXx4Ibr0WJJXP%2FJLLTQHazU3Hs7EIWMg%2BWu%2BdRtB7dDpRJWJC4fpKMLG4ttkGOpYB1B4AkvmUMYbwH4zoH6x4LI0mhgGDus7R5Tc3UCKLLIkO3xXig2n1qQ16tH5Qxo4Lm1%2FUGC0eBTm%2Bn73VEQsgTNB8NZwsbEMm5pYdnPYFcSaIqhLJV%2FFWNtxnDFBQg2VQzr%2BsiXTb5M4UaX7dgB0fAVPr4W5e415EqAbuG%2FzJuz827kF0kmdtSE%2B7iKI4xIcWzY%2F8DBal&X-Amz-Signature=e7ca65cd20d16a986e17dabe6b43a522ffebefeeb6c0e620940e62710ee576da&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f22d8d85c0463c08&x-notion-source=api)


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


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/21da433f-e59b-4ef2-bd2e-5dcf5bf609fe/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WE2UYJOX%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T035045Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCdKo79Z0vjKNaeZ%2FK%2BXWn4gQjUwsbZXIc%2Bj6i1oqcTPAIgStTlJiLlmXA3VBbZHY%2BZb%2Ft%2FfmrWljGBLeyu5JAsRBYqjgQIZxAAGgw2Mzc0MjMxODM4MDUiDCvQH8%2B5f7DwVk2j7CrrA2joKpaHmfnwLRTDvcAHSuNvOcnZ3V4FIX5W8KhE477hkVFxjY4TJEgh4WH8Lc%2Fx%2B2Vk88ocDrzY07ZMRmMf1Z%2BPyHO5uBQvMZOivfCkGOT9W0CviAiiacq5G%2FCmGXCd8yZx115DRE%2F%2BGFLq8W2vVHULKOskCDWcMmD47w4Pe%2FGrTJ4XcoDSeLmG6Wv2mRxOFa9uj3mkPqGNXwfMyVXFItAxKcUBr2z9fLsIXgNVlmrji5NvRchYQVvEvDGUISvVRODvqv%2Bv8Fy4KMThEYWetltUrUhPuZnekqbS7PoKMpH3Skwb8nK6fsKFwJsEQ58433wbJ1kPBDx7b2sfinE2XiMV7j9D9m5aalQfzhD28GpN0Z9d404szCG4LzRPvTLwnsPmaTLw44UfrO2kWc%2B8QR%2BC4T6IkzMkaM7CV2YzWkzfLS0cC9J1zkVD2UKXkKIrwxwSA8Kq8PMy%2B%2F1ttZSw55rGVsLEEnfwf%2B%2B1xzx0u8dToyYOqXHa7BUsosFANAfRj81oMZrp4IkAdl0cuas5iDwhQxifjRd8Z0Acr%2Fmo%2FL7vjlILPvLtO3lih9lPsuGP%2BTigbF%2FawUBZntSNdA0DwHhoLmAKXx4Ibr0WJJXP%2FJLLTQHazU3Hs7EIWMg%2BWu%2BdRtB7dDpRJWJC4fpKMLG4ttkGOpYB1B4AkvmUMYbwH4zoH6x4LI0mhgGDus7R5Tc3UCKLLIkO3xXig2n1qQ16tH5Qxo4Lm1%2FUGC0eBTm%2Bn73VEQsgTNB8NZwsbEMm5pYdnPYFcSaIqhLJV%2FFWNtxnDFBQg2VQzr%2BsiXTb5M4UaX7dgB0fAVPr4W5e415EqAbuG%2FzJuz827kF0kmdtSE%2B7iKI4xIcWzY%2F8DBal&X-Amz-Signature=9cc3e9892adf1a8aa16c13b2295be8a1d1f4704dc0d2b0d2544b8e77f9e681ef&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=af9983991bce31e3&x-notion-source=api)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/16d6bc10-e7f3-4733-9980-c9ddf44d2c18/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WE2UYJOX%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T035045Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCdKo79Z0vjKNaeZ%2FK%2BXWn4gQjUwsbZXIc%2Bj6i1oqcTPAIgStTlJiLlmXA3VBbZHY%2BZb%2Ft%2FfmrWljGBLeyu5JAsRBYqjgQIZxAAGgw2Mzc0MjMxODM4MDUiDCvQH8%2B5f7DwVk2j7CrrA2joKpaHmfnwLRTDvcAHSuNvOcnZ3V4FIX5W8KhE477hkVFxjY4TJEgh4WH8Lc%2Fx%2B2Vk88ocDrzY07ZMRmMf1Z%2BPyHO5uBQvMZOivfCkGOT9W0CviAiiacq5G%2FCmGXCd8yZx115DRE%2F%2BGFLq8W2vVHULKOskCDWcMmD47w4Pe%2FGrTJ4XcoDSeLmG6Wv2mRxOFa9uj3mkPqGNXwfMyVXFItAxKcUBr2z9fLsIXgNVlmrji5NvRchYQVvEvDGUISvVRODvqv%2Bv8Fy4KMThEYWetltUrUhPuZnekqbS7PoKMpH3Skwb8nK6fsKFwJsEQ58433wbJ1kPBDx7b2sfinE2XiMV7j9D9m5aalQfzhD28GpN0Z9d404szCG4LzRPvTLwnsPmaTLw44UfrO2kWc%2B8QR%2BC4T6IkzMkaM7CV2YzWkzfLS0cC9J1zkVD2UKXkKIrwxwSA8Kq8PMy%2B%2F1ttZSw55rGVsLEEnfwf%2B%2B1xzx0u8dToyYOqXHa7BUsosFANAfRj81oMZrp4IkAdl0cuas5iDwhQxifjRd8Z0Acr%2Fmo%2FL7vjlILPvLtO3lih9lPsuGP%2BTigbF%2FawUBZntSNdA0DwHhoLmAKXx4Ibr0WJJXP%2FJLLTQHazU3Hs7EIWMg%2BWu%2BdRtB7dDpRJWJC4fpKMLG4ttkGOpYB1B4AkvmUMYbwH4zoH6x4LI0mhgGDus7R5Tc3UCKLLIkO3xXig2n1qQ16tH5Qxo4Lm1%2FUGC0eBTm%2Bn73VEQsgTNB8NZwsbEMm5pYdnPYFcSaIqhLJV%2FFWNtxnDFBQg2VQzr%2BsiXTb5M4UaX7dgB0fAVPr4W5e415EqAbuG%2FzJuz827kF0kmdtSE%2B7iKI4xIcWzY%2F8DBal&X-Amz-Signature=b934eeff2d8da24b5ac1492e710bbd22bc163bf4871db870492c5eeeaed8de56&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f7d39e5bc915b58d&x-notion-source=api)


here in runnable branch the syntax is:- 


```python
RunnableBranch(
	(condition,if true do this runnable),
	(condition,if true do this runnable),
	default behaviour
)
```


## LCEL (LangChain Expression Language)


![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/aa47ea71-89c7-41e4-9ef6-507c88a11a48/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WE2UYJOX%2F20261225%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261225T035045Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQCdKo79Z0vjKNaeZ%2FK%2BXWn4gQjUwsbZXIc%2Bj6i1oqcTPAIgStTlJiLlmXA3VBbZHY%2BZb%2Ft%2FfmrWljGBLeyu5JAsRBYqjgQIZxAAGgw2Mzc0MjMxODM4MDUiDCvQH8%2B5f7DwVk2j7CrrA2joKpaHmfnwLRTDvcAHSuNvOcnZ3V4FIX5W8KhE477hkVFxjY4TJEgh4WH8Lc%2Fx%2B2Vk88ocDrzY07ZMRmMf1Z%2BPyHO5uBQvMZOivfCkGOT9W0CviAiiacq5G%2FCmGXCd8yZx115DRE%2F%2BGFLq8W2vVHULKOskCDWcMmD47w4Pe%2FGrTJ4XcoDSeLmG6Wv2mRxOFa9uj3mkPqGNXwfMyVXFItAxKcUBr2z9fLsIXgNVlmrji5NvRchYQVvEvDGUISvVRODvqv%2Bv8Fy4KMThEYWetltUrUhPuZnekqbS7PoKMpH3Skwb8nK6fsKFwJsEQ58433wbJ1kPBDx7b2sfinE2XiMV7j9D9m5aalQfzhD28GpN0Z9d404szCG4LzRPvTLwnsPmaTLw44UfrO2kWc%2B8QR%2BC4T6IkzMkaM7CV2YzWkzfLS0cC9J1zkVD2UKXkKIrwxwSA8Kq8PMy%2B%2F1ttZSw55rGVsLEEnfwf%2B%2B1xzx0u8dToyYOqXHa7BUsosFANAfRj81oMZrp4IkAdl0cuas5iDwhQxifjRd8Z0Acr%2Fmo%2FL7vjlILPvLtO3lih9lPsuGP%2BTigbF%2FawUBZntSNdA0DwHhoLmAKXx4Ibr0WJJXP%2FJLLTQHazU3Hs7EIWMg%2BWu%2BdRtB7dDpRJWJC4fpKMLG4ttkGOpYB1B4AkvmUMYbwH4zoH6x4LI0mhgGDus7R5Tc3UCKLLIkO3xXig2n1qQ16tH5Qxo4Lm1%2FUGC0eBTm%2Bn73VEQsgTNB8NZwsbEMm5pYdnPYFcSaIqhLJV%2FFWNtxnDFBQg2VQzr%2BsiXTb5M4UaX7dgB0fAVPr4W5e415EqAbuG%2FzJuz827kF0kmdtSE%2B7iKI4xIcWzY%2F8DBal&X-Amz-Signature=5fc21b7a8535260b7cc9f72277d72a3eb49514974861156cd6a2bc5431f7be72&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=bb7bc72a6f711604&x-notion-source=api)
