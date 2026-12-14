---
notion_id: 3c24fa76-9938-8029-85bd-c56966a1b3ac
notion_url: https://app.notion.com/p/Langchain-3c24fa769938802985bdc56966a1b3ac
title: Langchain
source_file: /home/runner/work/HDFC_Life_Internship/HDFC_Life_Internship/python_learning/.notion.txt
source_line: 1
last_edited_time: '2026-08-22T11:37:00.000Z'
notion_parent:
  type: page_id
  page_id: 3b74fa76-9938-8028-a9a9-db4ca8197e34
fetched_at: '2026-12-14T11:31:48.075Z'
source_ref: https://app.notion.com/p/HDFC-Life-Intern-HUB-3b74fa7699388028a9a9db4ca8197e34?source=copy_link
---

it is an open source framework that helps in building llm based applications. it provides modular components and end to end tools that help developers build complex ai applications, such as chatbots, question-answering system, rag, autonomous agents and more.

- supports all major LLMs
- simplifies developing LLM based applications
- integrations available for all major tools
- open source/free/actively developed
- supports all major GenAI use cases

## LLM API


in early 2015 there was a problem of semantic search which included NLU and Context Awareness Generation, what is semantic search and how does is it work:-

- its used to extract the output from a pdf or any file corresponding to the  user query
- first vectors are created for every chunk and they are stored in databases
- then a vector is created for the user query and a similarity score is generated between the user query and all the vectors and supposedly top five vector are chosen
- they are then combined with the user query and the whole combination is called system query which is then passed onto the brain(LLM API) which will give us the output

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/76214e1a-ac00-421d-8344-60afac4e32ba/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664JICEZL5%2F20261214%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261214T113138Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEKL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIDvtjFCSFfAl%2FY5VtdAQzFsZ%2F%2FGj4T2E%2BM7OveCeX09OAiEAglWCPDYMT3%2Ff1RHEit1VoxvIhkPz0Ghin1I75mPB2NQq%2FwMIaxAAGgw2Mzc0MjMxODM4MDUiDNYX6%2FJ6BxNMEyfi4CrcA1CD5JlhTYX8naLQz%2F5Jrrjqn7KTY36Q0GdB%2BQP4uvB2hx7TeoPhmDjVEcKmvLyzYdsmBMv5TR3grQ7%2FqfOPXQT%2BPgHk8%2Bzfhliw8xy45ZlD%2BSe51ao4G0e8%2F2YT6bF9UF3hC5m8kNal71PMkYcs1SEajsjxCjzss%2BXZLM2RQ6F15%2FBCdDCRynU%2BK5GTeh%2FCOMKelOt9BSwaoEkgj4YYbx2AifBR2fNL1yZE1TVOEUq%2F9WtiCFUhrRl%2Bvo7s60gIYv8Tg%2Fwtm0klwascj1F1cY9ys0X7Lo3X%2Bu5GxbC21H8p47JVy%2FpUQHrShyhQoG8xVe0MDvJFZyZLMQ0EFdPqWmTpL4a%2FaNr7EHlDj%2FwEi5E3XGR4p1N7Qzf2RQFt4o4DO70x2C3ulwH9PQHm5NtznkVwd19D4qsAMrZ39RBnY%2BxTtOrRBDHwD%2FQxdk25JP3bjb2YF9JI9uOzYy1W6zEaPMRtIupOZtweMbfTqPc85fms69EITm%2BoZgleGl5JASc97ZuglK1o5Y%2B13QZvd5118t1iWhJ6fBmzUDRZFD8%2FSG%2B2kLIw3H1A%2FFtv4ac24nc8%2B1UNAJKPazw6g5hVW4o4q0kQ3aoDq1TQz%2BC%2BhTwUs7MufLcnWp8ayAcqdpy%2BMI7%2F%2FtgGOqUBBwKV7nIjAesL5llEdFPKn0qR4cBOwbmmciAXN3rMmmYbEKZDM9sfdf2cMOyWguU0LbdfKDDNk6%2BxyGktfkNqROlyqS6xREk%2FYQfAYTBOxXDVRi0B%2FFXkPLDjY9SUQURjpAnMKZB8ktziJNSdX8mhy21pB%2FUiAxFiWfYYZkGTdlL0I9Kr3C4hOGrrGcQRF4hgJZb%2FfEyK1LJZGSlQ9F1Z9dO%2Bv8%2FD&X-Amz-Signature=1e8106b79a0e8467cefb8fd73fdb95c775de00f1cf39ca21f983697204cfc63e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3ec3f7fc81a5cf24&x-notion-source=api)


so first challenge was of creating the brain but it was solved when the Transformers paper was established or understanding the query and relevant text generation(BERT and GPT)  , 


second was of using those LLMs (either use open source or create your own foundational models) which is again a tedious task on the servers either from the engineer point of view or computational point of view so LLM APIs came which are LLMs hosted on the companies servers like google, openAI, anthropic and the users pay to use those apis, 


third was the orchestration meaning it was difficult to move so many components together like AWS and then text splitter and so on, so LangChain comes in to picture that handles all the orchestration and the interfacing


Langchain benefits:-

- Concept of chains
- Model Agnostic Development
- Complete ecosystem
- Memory and state handling

What can you build:-

- Conversational Chatbots
- AI knowledge Assitants
- AI Agents
- Workflow Automation
- Summarization/Research Helpers

## Components

- Models
    - They are the core interfaces through which you interact with AI models(any company) to standardize the code

    ```python
    #openai
    
    from langchain_openai import ChatOpenAI
    from dotenv import load_dotenv
    load_dotenv()
    
    model=ChatOpenAI(model="gpt-4",temperature=0)
    result=model.invoke("hi how are you")
    print(result.content)
    
    
    #anthropic
    
    from langchain_anthropic import ChatAnthropic
    from dotenv import load_dotenv
    load_dotenv()
    
    model=ChatAnthropic(model="claude-3-opus-20240229")
    result=model.invoke("hi how are you")
    print(result.invoke)
    ```

    - there are two types of models in langchain →language models(LLMs → text in text out) and embedding models(text in vector out (semantic search))
- Prompts
    - They are inputs provided to LLMs
    - They are of types
        - Dynamic and Reusable Prompts

        ```python
        from langchain_core.prompts import PromptTemplate
        prompt=PrompTemplate.from_tempplate('Summarize {topic} in {motion} tone')
        print(prompt.format(topic='Cricket',length='fun')
        ```

        - Role-Based Prompts

        ```python
        chat_prompt=ChartPromptTemplate.from_template([
        	('system',"Hi you are a experienced {professiom}"),
        	('user',"Tell me about {topic}"),
        ])
        
        formatted_messages=chat_prompt.format_messages(profession="doctor",topic="Viral Fever")
        ```

        - Few Shot Prompting

        ```python
        #step 1 example prompts
        examples=[
        	{"input":"I was charged twice for my subscription this month.","output":"Billing Issue"},
        	{"input":"The app crashes every time I try to log in.","output":"Technical Problem"}
        ]
        
        #step 2 create an example template
        example_template="""
        Ticket:{input}
        Category:{output}
        """
        
        #step 3 Build the few shot prompts template
        few_shot_template=FewShotPromptTemplate(
        	examples=examples,
        	example_prompt=PromptTemplate(input_variables=["input","output"],
        	template=example_template), 
        	prefix="Classify the following customer support tickets into one of the 
        	categories: 'Billing Issue','Technical Problem',or'General Inquiry'.\n\n",
        	suffix="\nTicket:{user_input}\nCategory:",
        	input_variables=["user_input"],
        )
        ```

- Chains
- Memory
- Indexes
    - Doc loader
    - Text Splitter
    - Vector store
    - Retrievers
- Agents
