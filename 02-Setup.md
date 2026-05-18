### 1. API Key
* First get the API key for any LLM e.g openAI/Gemini etc
* Here we can use cohere's API key
* In the project root create a `.env` file and have the API key
```console
COHERE_API_KEY="sdjfhsdfsd8745837847"
```


### 2. Setup Python
* Use `uv` to manage python
* For windows use the below code
```console
//start the powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
* For mac and others refer the [docs](https://docs.astral.sh/uv/getting-started/installation/#standalone-installer)
* For windows the installation directory will be at `C:\Users\<user>\.local\bin`
* Add this to `PATH` if not already
* Check the version `uv --version`