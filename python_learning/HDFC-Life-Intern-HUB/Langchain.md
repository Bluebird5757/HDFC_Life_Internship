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
fetched_at: '2026-12-10T12:00:27.397Z'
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

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/90e4fa76-9938-8198-89c0-0003c2ea03dc/76214e1a-ac00-421d-8344-60afac4e32ba/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466ULBZYD5A%2F20261210%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261210T120018Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEQaCXVzLXdlc3QtMiJGMEQCIB1%2BvEbfK5u8lNXW9iGjx%2BOGFX5UNBwsn9ZXEOTeU7S2AiB9LxeJa%2BofCbMyUDsRBIuTIRP2U8lwvMJnGqdAk5v8Gyr%2FAwgMEAAaDDYzNzQyMzE4MzgwNSIMyH8kpQYYo2%2BLiKfaKtwDeCZ6Wx2mRCCfVBftoW3V%2FzsNhKshm%2FqA7k90zUVzO06g%2Fh1ZzgOomWW4iXa0Pss1dJdjrR19AE5vwRcF7C3%2BcnvOvzDNUO0zQ9wnq%2BNkP5sStfikGwPsKKmFisRko4x2L3x83yTaFU%2F919UZ2u62CgIwt98qFO2KNJkOB8d4iAzm0%2BaHXXTKJX%2FMkOpb8tyM2p4cPVmmKcFpZHoMH6r07d%2FLwud4PoSh9hcIxw4m%2Bod8mbg9JiURigCRdpzvDDSSujFMTdbBgVwNkk17USEnkoWwRxjSUp9NId5nkEApArFiFS2f0q5otfsblqdrI1OFH7dJmaXP6gSe%2Fcm94jtbip8wYoasz83agnQ3VfdGigcHuLLuvgx0bOMkNjm5BtGX%2BsP2TIQHCrapgjzlVzK9I0Iok2mOKhqtelBVYH2F0R76ZBnbENGXw8BRa43OiQn1ob2U9tNQ4i8JoHPWu268rmmuXzo1tBYq0Sielx298E%2FmEhpgtteN%2B4gp2z3HHIc4x9C7Q3n03TZukrFCrISVM0qUN6WZ3FYu2%2FXfEby3f2znsmPhcsqtaEoPdsgQQDzBUq5wf46w8Z2mDX5WSpTU31YxEL92ixTx6F%2BHE%2Bb5FfN37ASjiZdXb%2FSuspYwqJXq2AY6pgEgRNAzKAn9SS5KO1JTNRHikbIwo%2B2tZEDKXI7ngQ3aIRJe%2Fe15uopZB4lkELiHdiGZHD1qfkRNsHJiKbHhoRe91pkZPm8CHvzJNtZfs0L9qh8HfPEFpmTdlLLXjMktvdNK47KDRIrL%2Flq3vNXvbIDGYMLlpwkuGd1Qb5bb30kgcqMlYAQEjGem3HrNb0graPjzjOHPpl%2FZI7uyTDxyf%2BUwUn0D6doW&X-Amz-Signature=9e92b7b021eb1c1a5464f5bad81541ea6b8be24e236b88396b985ee8bc1a16bf&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject)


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
