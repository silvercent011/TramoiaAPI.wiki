# Página de projetos
Endpoint responsável por obter a lista de projetos do usuário. Após o login, o usuário sera redirecionado para página principal que ficará responsável por servir a lista dos projetos, onde o usuário será capaz de acessar cada um deles individualmente e analisar suas informações mais relevantes.
## URL
```
/project/
```
## Method || Método
```
GET
```
## Response || Resposta
#### Success || Sucesso
###### Retorno
* Code: 200
* Content: 
```json

{
  "statistics": {
    "contents_count": 0,
    "total_comments_count": 0,
    "parent_comments_count": 0,
    "reply_comments_count": 0,
    "replied_parent_comments_count": 0,
    "question_count": 0
  },
  "engagement": [],
  "_id": "",
  "__v": 0
}
```

