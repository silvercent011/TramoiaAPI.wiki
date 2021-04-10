# Projetos
A rota de autenticação sofreu algumas atualizações, onde implementamos a funcionalidade de recuperar todos os projetos do usuário. Para isso, o schema do usuário precisou ser modificado, adicionamos um Array que ficou responsável por armazenar todos os projetos que fazem relação com o usuário. Quando o login é feito, o token JWT gerado pelo strateegia.digital será recuperado pela nossa aplicação, assim, sendo crucial para recuperarmos os dados necessários para o bom funcionamento do app.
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