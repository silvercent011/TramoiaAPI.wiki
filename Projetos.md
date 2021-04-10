# Projetos
Os projetos são retornados em conjunto com a requisição do usuário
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
###### Retorno atualizado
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
  "projects": [],
  "name": "",
  "email": "",
  "language": "",
  "__v": 0```