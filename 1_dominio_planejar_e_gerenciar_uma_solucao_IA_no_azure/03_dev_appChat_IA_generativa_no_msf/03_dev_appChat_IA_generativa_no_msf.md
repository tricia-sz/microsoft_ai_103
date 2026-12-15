1- Coletar na MSF a string de conexão Ponto de extremidade do OpenAI do Azure

2 - Validar se a conta no VSCode está sincronizada com a conta do Azure

3 - Clonar o app do chat para realizar a implatação.

```
  git clone https://github.com/MicrosoftLearning/mslearn-ai-studio.git
```

4 - Ao clonar o repo, ATIVE O AMBIENTE para rodar o app.
No python sselect interpreter, criar o instalador recomendado. (Quick Create .venve)

5 - No explorador, na pasta chatpAPP 
`mslearn-ai-studio/labfiles/foundry-chat/python/chat-app/.env`
 no terminal integrado, acesse a .env e insira as strings de conexão que foi coletado no passo 1. 
 
 exemplo:
  
```
AZURE_OPENAI_ENDPOINT="https://lab-dio-resource.openai.azure.com/openai/v1"
MODEL_DEPLOYMENT="gpt-4.1-mini"
```

6 - No codigo existente, adicione o SKD.No arquivo `chat-app.py`, localize `#import namespaces`,  `# Initialize the OpenAI client` e `# Get a response`

- Importar as credenciais do azure e token
```py

# import namespaces
from openai import load_dotenv
from azure.identity import DefaultAzureCredential, get_bearer_token_provider
``` 

- Inicialização do Openai, adcionar o Azure como defaut para apontar diereto patra assinatura com credito.

```py
  # Initialize the OpenAI client
  token_provider = get_bearer_token_provider(
      DefaultAzureCredential(), "https://ai.azure.com/.default"
  )

  openai_client = OpenAI(
      base_url=zaure_openai_endpoints,
      api_key=token_provider
  )
```

- Em getresponse:
```py
# Get a response
completion = openai_client.chat.completions.create(
    model=model_deployment,
    messages=[
        {
            "role": "system",
            "content": "You are a helpful AI assistant that answers questions."
        },
        {
            "role": "user",
            "content": input_text
        }
    ]
)

print(completion.choices[0].message.content)

``` 

