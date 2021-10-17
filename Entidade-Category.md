## _Documentação dos Endpoints da Classe Category_ 

Validações : 
- Campo <code>name</code> **obrigatório**

## Endpoints 📍


### - POST ( Salvando uma Categoria )


https://brunolanches-webservice.herokuapp.com/categories/save

Exemplo de entrada  de dados : 

```
{
	"name":"PASTA"
}

```


### - PUT ( Atualizando uma Categoria )


https://brunolanches-webservice.herokuapp.com/categories/update/1

Obs : Informe um um <code>id</code> válido na request, caso contrário irá lançar uma Exception.

Exemplo de entrada  de dados : 

```
{
	"name":"PASTA ATUALIZADA"
}

```



### - GET ( Listando todas as Categorias )


https://brunolanches-webservice.herokuapp.com/categories

Exemplo de saída de dados : 

```
[
  {
    "id": 1,
    "name": "PASTA"
  },
  {
    "id": 2,
    "name": "PIZZA"
  },
  {
    "id": 3,
    "name": "SANDWICH"
  },
  {
    "id": 4,
    "name": "DRINK"
  },
  {
    "id": 5,
    "name": "VEGAN"
  }
]

```


### - GET ( Listando uma categoria específica pelo <code>ID </code>)


https://brunolanches-webservice.herokuapp.com/categories/find-by-id/1

Obs : Informe um um <code>id</code> válido na request, caso contrário irá lançar uma Exception.

Exemplo de saída de dados : 

```
{
  "id": 1,
  "name": "PASTA"
}
```


### - GET ( Listando uma categoria específica pelo <code>NAME</code>)


https://brunolanches-webservice.herokuapp.com/categories/find-by-name?name=PASTA

Obs : Informe um um <code>name</code> válido na request, caso contrário irá lançar uma Exception.

Exemplo de saída de dados : 

```
{
  "id": 1,
  "name": "PASTA"
}

```


### - DELETE ( Removendo uma categoria específica pelo <code>ID </code>)


https://brunolanches-webservice.herokuapp.com/categories/delete/1

Obs : Informe um um <code>id</code> válido na request, caso contrário irá lançar uma Exception.

