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
```javascript
let userInfo
$(document).ready(() => {
  const emailAluno = sessionStorage.getItem('sess_email_aluno')
    $.get(`/buscarAluno/${emailAluno}`, (data) => {
    userInfo = JSON.parse(data);
    $("#nome-aluno").text(userInfo.nome);
    $("#email-aluno").text(userInfo.email);
  })
  .fail(function () {
       console.log("Failed")
  });
  $.get(`/buscarmedalha/${emailAluno}`, (data) => {
    data = JSON.parse(data);
    data.forEach((medalha) => {
      let element = `
      <div class="flex medal">
        <img class="medal-image" src="imgs/medalha_${medalha.medalha}.png">
        <p class="medal-competence">${medalha.competencia}</p>
        <span class="medal-description">${medalha.medalha}</span>
      </div>
      `
      $("#quadro-medalha").append(element);
    })
  })
})
```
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
```javascript
function _formAvaliarAluno() {
  let form_avaliacao = `
<div class="modal fade" id="modal-avaliar-aluno" tabindex="-1" role="dialog" aria-labelledby="modal-avaliar-aluno" aria-hidden="true">
 <div class="modal-dialog" role="document">
  <div class="modal-content">
   <div class="modal-header">
    <h5 class="modal-title" id="exampleModalLabel">Avaliar aluno</h5>
    <button type="button" class="close" data-dismiss="modal" aria-label="Fechar">
     <span aria-hidden="true">&times;</span>
    </button>
   </div>
   <div class="modal-body">
    <strong>Aluno</strong>: <select class="form-control" id="aluno" required>
     <option value="" selected="selected">escolha o aluno</option>
    </select>
    <span class='warning' id='warning-aluno'>Escolha o aluno!<br></span>
    <br>
    selecione uma <strong>competência</strong>
    <br>
    <select class="form-control" id="competencia" name="competencia">
     <option value="" selected="selected">escolha a competência</option>
    </select>
    <br>
    ou informe uma nova <strong>competência</strong>: <input class="form-control" id="nova-competencia" name="competencia" placeholder="Competência" style="max-width:100%" required>
    <span class='warning' id='warning-competencia-ja-existe'>Já existe uma competência com este nome<br></span><span><span class='warning' id='warning-competencia'>Escolha uma competência!<br></span>
    <br>
    Nível na competencia:
    <br><br>
    <div class="row" width="100%">
     <div class="col-md-4" style="text-align:center;">
      <th>
       <img hspace="11%" src="imgs/medalha_bronze.png">
      </th>
      <td style="text-align:center;">
       <input type="radio" id="bronze" name="medalha" value="bronze"><br>
       <label>Bronze</label>
      </td>
     </div>
     <div class="col-md-4" style="text-align:center;">
      <th>
       <img hspace="11%" src="imgs/medalha_prata.png">
      </th>
      <td style="text-align:center;">
       <input type="radio" id="prata" name="medalha" value="prata"><br>
       <label>Prata</label>
      </td>
     </div>
     <div class="col-md-4" style="text-align:center;">
      <th>
       <img hspace="11%" src="imgs/medalha_ouro.png">
      </th>
      <td style="text-align:center;">
       <input type="radio" id="ouro" name="medalha" value="ouro"><br>
       <label>Ouro</label>
      </td>
     </div>
     <div class="col-md-12 warning" id='warning-medalha' style="text-align:center;">
      Escolha uma medalha!
     </div>
    </div>
   </div>
   <div class="modal-footer" >
   <button type="submit" class="btn btn-primary avaliarAluno" id="avaliarAluno">Avaliar</button>
   <div id="modal-footer-avaliar"></div>
  </div>
 </div>
</div>
</div>
 `;
 /* Evento insere modal no HTML */
 $(document.body).prepend(form_avaliacao);
 //avisos
 $('#warning-aluno').hide();
 $('#warning-competencia').hide();
 $('#warning-competencia-ja-existe').hide();
 $('#warning-medalha').hide();
 function get_opcoes(endpoint, select_id){
  $.get(endpoint, function(data){
   lista = JSON.parse(data)
   console.log(lista);
   if (select_id === 'competencia'){
    competencia = lista;
   }
   $.each(lista, function () {
   if (select_id === 'competencia'){
    id = this._id.$oid;
   } else {
    id = this.email;
   }
    $('#' + select_id).append($('<option/>', {
     value: id,
     text: this.nome
    }));
   });
  });
 };
 get_opcoes('/listarAlunos', 'aluno');
 get_opcoes('/listarCompetencias', 'competencia');
 /* Evento Remove modal do HTML */
 $('.close').click(function(e){
  e.preventDefault();
  $("#modal-avaliar-aluno").remove();
  $(".modal-backdrop ").remove();
 });
 /* Evento submita a avaliacao */
 $('#avaliarAluno').click(function(e){
  // check aluno
  if (!$('#aluno option:selected').val()){
  $('#warning-aluno').show();
 } else {
  $('#warning-aluno').hide();
 };
  let medalha_competencia
 // check competencia
 if ($('#competencia').val()){
  medalha_competencia = $('#competencia option:selected').text();
  $('#warning-competencia').hide();
  $('#warning-competencia-ja-existe').hide();
 } else if ($('#nova-competencia').val()) {
  //check competencia ja existe
  if ($.grep(competencia, function (n, i){
   return n.nome === $('#nova-competencia').val();}).length){
   $('#warning-competencia').hide();
   $('#warning-competencia-ja-existe').show();
  } else {
   medalha_competencia = $('#nova-competencia').val();
   $.post("/competencias", JSON.stringify({"nome": medalha_competencia}) , "json");
   $('#warning-competencia').hide();
   $('#warning-competencia-ja-existe').hide();
  };
 } else {
  $('#warning-competencia').show();
  $('#warning-competencia-ja-existe').hide();
 };
 // check-medalha
 if (!$("input[name='medalha']:checked").val()){
  $('#warning-medalha').show();
 } else {
  $('#warning-medalha').hide();
 };
 if (medalha_competencia && $('#aluno option:selected').val() && $("input[name='medalha']:checked").val()){
  medalha = {
   email: $('#aluno option:selected').val(),
   medalha: $("input[name='medalha']:checked").val(),
   competencia: medalha_competencia,
  };
  console.log(medalha);
    jsonString = JSON.stringify(medalha);
  //envia nova medalha para a Collection medalhas
  $.post("/inserirmedalha", jsonString, "json");
  $("#modal-avaliar-aluno").modal('toggle');
 };
 });
}
```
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