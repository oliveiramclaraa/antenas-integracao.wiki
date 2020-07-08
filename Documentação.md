# Esta é a documentação do projeto Antenas

### Professor: Giuliano Bertoti
### Equipe de alunos:
* Ana - 1460281823004
* André - 1460281823005
* Maria - 1460281823033
* Wesley - 1460281823049

## Funcionalidades criadas:

### Módulo Aluno - Perfil do aluno
#### Perfil do Aluno

[Código da página de perfil do Aluno de JavaScript](https://github.com/oliveiramclaraa/antenas-integracao/blob/master/src/main/resources/static/aluno/js/profile.js#L1)
#### Controller

##### Endpoint de recuperação de medalhas

```java
public void buscaMedalhas() {
  get("/buscarmedalha/:email", (request, respose) -> {
    return model.buscarMedalhasPorAluno(request.params("email"));
  });
}
```

### Módulo Professor

#### Modal de avaliação do Aluno 

[Código do modal de avaliação em JavaScript](https://github.com/oliveiramclaraa/antenas-integracao/blob/master/src/main/resources/static/professor/js/projetos.js#L315)

O código foi feito em JavaScript para acompanhar a estrutura existente no projeto.

O modal permite ao professor escolher um aluno entre os registrados no banco de dados, através de uma lista (dropdown). 

Também é possível escolher uma competência já registrada através de uma lista (dropdown), ou criar uma nova, através de um campo de texto.

Por fim, é possível escolher a medalha entre as opções bronze, prata ou ouro.

A escolha das informações descritas acima são obrigatórias para atribuição de medalhas para um aluno. Na falta de alguma destas, o modal exibirá um aviso abaixo do correspondente campo.
#### Controller

##### Endpoint de criação e recuperação de competências

Através do modal de avaliação de aluno, é possível criar uma nova competência, ou escolher uma competência já existente.

A criação de uma nova competência e a recuperação das competências existentes é são de responsabilidade dos métodos post e get do endpoint 'competencia', respectivamente.

```java
  public void competencias() {
    post("/competencias", new Route() {
      @Override
      public Object handle(final Request request, final Response response) {
        try {
          response.header("Access-Control-Allow-Origin", "*");
          String jsonString = request.body();
          Document competenciasData = Document.parse(jsonString);
          model.addCompetencias(competenciasData);
          return competenciasData.toJson();
        }catch (Exception ex) {
          return "erro 500" + ex;
        }
      }
    });
    get("/listarCompetencias", (req, res) -> {
      return model.listCompetencias();
    });
  }
```

##### Endpoint de criação de medalhas

O modal de avaliação de aluno envia as informações da medalha em formato json para o banco de dados, através do endpoint abaixo:

```java
  public void medalhas() {
    post("/inserirmedalha", new Route() {
      @Override
      public Object handle(final Request request, final Response response) {
        try {
          response.header("Access-Control-Allow-Origin", "*");
          String jsonString = request.body();
          Document medalData = Document.parse(jsonString);
          model.addMedalha(medalData);
          return medalData.toJson();
        }catch (Exception ex) {
          return "erro 500" + ex;
        }
      }
    });
  }
```