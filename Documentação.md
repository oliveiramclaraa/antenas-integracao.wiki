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

#### Controller

##### Endpoint de criação de medalhas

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

##### Endpoint de criação e recuperação de competências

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