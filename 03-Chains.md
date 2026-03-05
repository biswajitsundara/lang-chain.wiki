A Chain is a sequence of steps where the output of one step becomes the input of the next step.

* It connects multiple components like prompts, LLMs, tools, or retrievers.
* Used to build workflows for AI applications.
* Helps organize complex tasks into smaller steps.
* Example flow:
     * User Input → Prompt Template → LLM → Output
* Improves reusability and modularity in AI pipelines.
* Chain = Step-by-step pipeline for LLM tasks.

## 1. Basic Example
* **Without a chain**: You must manually format the prompt, call the API, parse the JSON response, and extract the result.
* **With a chain**: All these steps are wrapped into one reusable workflow, making the code simpler and cleaner.
* **StrOutputParser**: By default, LLMs return complex objects. This "link" in the chain extracts just the text string for you.
* **The | Operator**: Enables chaining by passing the output of one step directly as the input to the next step.

```python
from dotenv import load_dotenv
from langchain_cohere import ChatCohere
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser


load_dotenv()
model = ChatCohere(model="command-r-plus-08-2024")

prompt = ChatPromptTemplate.from_template("Tell me a short, witty joke about {topic}.")


# Define the Chain using the pipe (|) operator
# This flow is: Input -> Prompt -> Model -> String Output

chain = prompt | model | StrOutputParser()


# Run the Chain
response = chain.invoke({"topic": "programming"})

print(response)
```