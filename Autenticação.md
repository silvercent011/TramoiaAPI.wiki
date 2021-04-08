# Autenticação
Endpoint responsável por receber informações do usuário (email e senha) referentes ao strateegia.digital, transforma os dados fornecidos pelo usuário em um tipo basic e faz uma requisição à API do strateegia, ao obter os dados é feita a verificação se o usuário já existe no nosso banco de dados modificando os campos first_login e last_login, realizando o cadastro se não houver, após tudo isso é retornado os dados do nosso banco à aplicação.
## URL
```
/auth/
```
## Method || Método
```
POST
```
## Params || Parâmetros
#### Required || Obrigatórios
* username=[string]
* password=[string]

## Response || Resposta
#### Success || Sucesso
* Code: 200
* Content: ```{
  "_id": "",
  "bio": null,
  "plan_type": "",
  "avatar_url": null,
  "first_login": {
    "$date": ""
  },
  "last_login": {
    "$date": ""
  },
  "name": "",
  "email": "",
  "language": "",
  "__v": 0```