# API de Usuários com AWS Lambda e DynamoDB

Este projeto implementa uma API CRUD de usuários por meio de uma função AWS Lambda escrita em Python. Os dados são armazenados na tabela DynamoDB `usuarios`, na região `us-east-1`.

O código foi desenvolvido para ser integrado ao Amazon API Gateway, recebendo eventos HTTP no formato de eventos de proxy e retornando respostas JSON padronizadas.

## Funcionalidades

- Listar usuários
- Buscar um usuário pelo `user_id`
- Criar um usuário
- Atualizar os campos de um usuário
- Excluir um usuário
- Tratar erros de JSON e falhas internas
- Retornar respostas com cabeçalhos CORS

## Estrutura do projeto

```text
.
├── src/
│   ├── __init__.py
│   └── lambda_function.py
├── .gitignore
├── LICENSE
└── README.md
```

## Tecnologias

- Python
- AWS Lambda
- Amazon DynamoDB
- Amazon API Gateway
- SDK AWS para Python (`boto3`)

## Pré-requisitos

- Conta AWS com permissões para Lambda e DynamoDB
- Uma tabela DynamoDB chamada `usuarios`
- Python 3 instalado
- Dependência `boto3`

No ambiente do AWS Lambda, o `boto3` já está disponível. Para execuções locais, instale-o com:

```bash
pip install boto3
```

## Configuração da tabela DynamoDB

Crie uma tabela chamada `usuarios` com a seguinte chave primária:

| Configuração | Valor |
|---|---|
| Nome da tabela | `usuarios` |
| Chave de partição | `user_id` |
| Tipo da chave | String |
| Região | `us-east-1` |

As demais informações do usuário são armazenadas como atributos do item DynamoDB.

## Permissões da função Lambda

A função precisa de uma role de execução com permissões de leitura e escrita na tabela `usuarios`, por exemplo:

- `dynamodb:GetItem`
- `dynamodb:PutItem`
- `dynamodb:UpdateItem`
- `dynamodb:DeleteItem`
- `dynamodb:Scan`

Também é necessário permitir a escrita de logs no CloudWatch.

## Implantação no AWS Lambda

1. Empacote os arquivos da pasta `src` ou crie uma função Lambda apontando para `lambda_function.lambda_handler`.
2. Configure o handler como `lambda_function.lambda_handler`.
3. Defina a região da função como `us-east-1`.
4. Associe uma role com as permissões descritas acima.
5. Configure os recursos da tabela e das rotas no API Gateway.

## Endpoints

Os exemplos pressupõem integração de proxy HTTP no API Gateway.

### Listar usuários

```http
GET /users
```

Parâmetro opcional de consulta:

- `limit`: quantidade máxima de itens solicitada ao DynamoDB

Exemplo:

```http
GET /users?limit=10
```

Resposta:

```json
{
  "users": [],
  "count": 0,
  "last_key": null
}
```

### Buscar um usuário

```http
GET /users/{user_id}
```

Exemplo:

```http
GET /users/user-123
```

### Criar usuário

```http
POST /users
Content-Type: application/json
```

Exemplo de corpo:

```json
{
  "user_id": "user-123",
  "nome": "Maria",
  "idade": 30,
  "email": "maria@example.com"
}
```

O campo `user_id` é obrigatório. Valores numéricos do campo `idade` são convertidos para `Decimal`, o formato usado pelo DynamoDB para números.

### Atualizar usuário

```http
PUT /users/{user_id}
Content-Type: application/json
```

Exemplo de corpo:

```json
{
  "nome": "Maria Silva",
  "idade": 31
}
```

O campo `user_id` não pode ser alterado.

### Excluir usuário

```http
DELETE /users/{user_id}
```

## Códigos de status

| Código | Significado |
|---|---|
| `200` | Operação realizada com sucesso |
| `201` | Usuário criado |
| `400` | Dados obrigatórios ausentes ou inválidos |
| `404` | Usuário não encontrado |
| `409` | Usuário já existe |
| `500` | Erro interno da aplicação ou da integração AWS |

Todas as respostas possuem os seguintes cabeçalhos:

```text
Content-Type: application/json
Access-Control-Allow-Origin: *
```

## Execução local

A função utiliza recursos reais da AWS e não possui emulador local configurado no projeto. Para testar a Lambda localmente, configure credenciais da AWS e uma região por meio do AWS CLI ou das variáveis de ambiente da AWS.

Exemplo básico de evento:

```python
from src.lambda_function import lambda_handler

event = {
    "httpMethod": "GET",
    "pathParameters": None,
    "queryStringParameters": {"limit": "10"},
    "body": None
}

print(lambda_handler(event, None))
```

## Observações

- A operação `GET /users` usa `Scan` e pode não ser eficiente para grandes volumes de dados.
- Não há paginação completa implementada: `last_key` é retornado quando o DynamoDB fornece uma chave de continuação, mas o código atual não utiliza essa chave em novas consultas.
- A implementação atual não cria a tabela DynamoDB automaticamente.
- O projeto não possui arquivos de pipeline CI/CD nem testes automatizados no estado atual.

## Licença

Este projeto é distribuído sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE).
