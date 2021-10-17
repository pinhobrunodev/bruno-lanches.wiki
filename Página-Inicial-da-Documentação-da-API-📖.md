## Olá , escolha por qual Endpoint deseja verificar a documentação 🙌
<br>

**Ahhh.... já ia me esquecendo 😅 antes de seguir em frente dá uma olhada nas <code>Exceptions</code> que podem ser lançadas ...**

<br>

| Nome da Exception                     | Quando é lançada                                                                         | Código de Erro |   |   |
|---------------------------------------|------------------------------------------------------------------------------------------|----------------|---|---|
| ResourceNotFoundException             | É lançada quando algum recurso não foi encontrado.                                       | 404            |   |   |
| DatabaseException                     | É lançada quando ocorre algum erro de Integridade do Banco de Dados.                     | 400            |   |   |
| UnprocessableActionException          | É lançada quando algum parâmetro é passado na requisição indo contra a regra de négocio. | 400            |   |   |
| ValidatingNumberOfCategoriesException | É lançada quando não é informado nenhuma categoria em um Produto.                        | 400            |   |   |
| MethodArgumentNotValidException       | É lançada quando é capturado algum erro de validação.                                    | 422            |   |   |
|                                       |                                                                                          |                |   |   |

<br>

Bom... agora que você já viu as <code>Exceptions</code> que podem ocorrer, vamos para a documentação dos Endpoints !! 😉

<br>

| Entidade | Link para Documentação |  
|----------|------------------------|
| Category |https://github.com/pinhobrunodev/bruno-lanches/wiki/Entidade-Category                        |
| Product  |                        |
| Client   |                        |
| Driver   |                        |
| Role     |                        |
