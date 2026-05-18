* Import the Chat model from lang chain
* Select the model
* Then invoke the query
```python
from dotenv import load_dotenv
load_dotenv()
from langchain_core import __version__ as core_version
from langchain_cohere import ChatCohere

print(f"langchain-core version: {core_version}")


def main():
    llm = ChatCohere(model="command-r-plus-08-2024", temperature=0)
    response = llm.invoke("What is the capital of France? in one word")
    print(f"Response from cohere: {response}")


if __name__ == "__main__":
    main()

```