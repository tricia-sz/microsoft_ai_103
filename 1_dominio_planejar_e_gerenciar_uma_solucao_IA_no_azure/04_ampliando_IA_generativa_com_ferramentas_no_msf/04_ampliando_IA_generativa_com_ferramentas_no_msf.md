### Ferramentas

#### Modelos usam ferramentas para
 - Acessar infortmações em tempo real
 - Executar ações 
 - Fundamentar respostas em fatos
 - Entender fluxos de trabalhos inteligentes

### Ferramentas comuns
 - **code_interpreter** : Gerar e executar código


 - **web_search** : Encontrar informações atuais na internet
 - **file_search** : Pesquisar arquivos e fundamentar respostas em conhecimento específico
 - **function** : Chamar funções personalizadas no código.



### LAB
- clonar repo
- Abrir terminal integrado de chatAPP 
- Instalar o SDK (Identidade do Azure)

- Instalar o arquivo requiriments.txt 

- No arquivo tools-app:
 - Importar os namespaces dos modelos
 ```py
 # Import namespaces
from openai import OpenAI
from azure.identity import DefaultAzureCredential, get_bearer_token_provider

 ``` 

2 - Inicializar o client

```py

  # Create vector store and upload files
  print("Criando vector_store e fazendo upload de arquivos...")
  vector_store = openai_client.vector_stores.create(
    name="travel-brochures"
  )

  file_streams = [open(f, "rb") for f in glob.glob("brochures/*.pdf")]
  if not file_streams:
    print("PDF não localizado nesta pasta!")
    return
  file_betch = openai_client.vector_stores.file_batches.upload_and_poll(
    vector_store_id=vector_store.id,
    files=file_streams
  )

  for f in file_streams:
    f.close()
    print(f"vector_store criado com {file_betch.file_counts.completed} arquivos.")

``` 