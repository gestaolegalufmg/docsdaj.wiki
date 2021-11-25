Essa wiki tem como objetivo a padronização das variáveis e outras funções na automação de documentos jurídicos da DAJ. Por isso, é bastante importante a sua observância como boa prática na automação desses documentos!
# Campos e variáveis
1. As palavras que compõe o nome dos campos devem conter as letras iniciais maiúsculas, exceto as preposições que devem ficar com a primeira letra minúscula:

✔️ Tipo de Ação

❌ Tipo de ação

❌ tipo de ação

❌ Tipo De Ação

2. Os campos referentes aos dados dos assistidos devem ser escritos da seguinte forma, por exemplo:

✔️ Nome do(a) Assistido(a)

✔️ CPF do(a) Assistido(a)... Esse mesmo padrão deve ser seguido para dados como RG e outros sempre grafando "do(a) Assistido(a)" dessa forma.

❌ Nome do assistido

❌ CPF do assistido

3. Por padrão, não utilizar o "hint". Ele deve ser usado apenas nos campos cuja informação é mais complexa, como o tipo de ação.

4. As variáveis com mais de uma palavra deve ser grafada com um underline "_" entre elas.

✔️ { data_assinatura }

❌ { dataassinatura }

❌ { dataassinatura_ }

❌ { _dataassinatura }

5. O campo "Local da Assinatura" deve ser preenchido por padrão como Belo Horizonte.

`  - "Cidade: ": cidade_assinatura`

`    datatype: string`

`    default: Belo Horizonte`

6. A variável que corresponde ao campo "Local de Assinatura" deve ser { cidade_assinatura }.

7. O campo "Data de Assinatura" deve ser preenchido como today por padrão.

`     default: |`

`      ${ today(format='yyyy-MM-dd') }`

8. A variável que corresponde ao campo de "Data de Assinatura" deve ser { data_assinatura }.

9. Quando se tratar de data de comparecimento, a variável deve ser { data_comparecimento }.

10. Quando se tratar de cidade de residência do assistido, a variável deve ser { cidade_assistido }.

11. Na seção de checagem sempre separar com "ENTER" uma linha. Por exemplo:

```
mandatory: True
section: Checagem I
progress: 40
question: |
  #Confira os seus dados:

  Nome do(a) assistido(a): ${ nome_assistido }

  Número de CPF do(a) Assistido(a): ${ num_cpf }

  Número do Processo: ${ num_autos }

  Local de Assinatura: ${ cidade_assinatura }

  Data de Assinatura: ${ data_assinatura }

  Nome do Patrono: ${ nome_patrono_atual  }

  OAB do Patrono: ${ patrono_estadooab } ${ patrono_numoab  }
back button: True
back button label: |
  Ops, errei. Voltar
buttons:
  - Tudo certo! Ver documento: continue
```

# Máscaras
**1. Sempre colocar máscara para os seguintes campos:**
* CPF;
* Número da ação; e
* CEP

**2. Como colocar as máscaras?**
* Para o CPF, veja o nosso [tutorial](https://share.vidyard.com/watch/AMqcdkb7A7fCRKqDpuZVMA), que utiliza o seguinte código:
```
features:
  javascript:
    - https://cdnjs.cloudflare.com/ajax/libs/jquery.mask/1.14.16/jquery.mask.min.js
```
```
script: |
  <script type="text/javascript">
    $(document).ready(function(){
        $('#insira-id-do-cpf').mask('000.000.000-00', {reverse: true});	
      });
    </script>
```
---
* Para o número da ação, basta acrescentar a seguinte linha no código acima, alterando o ID (do mesmo modo como explicado no tutorial), sendo que, agora, o código ficará desta forma:
```
  <script type="text/javascript">
    $(document).ready(function(){
        $('#insira-id-do-cpf').mask('000.000.000-00', {reverse: true});
	$('#insira-id-do-numero-da-acao').mask('0000000-00.0000.0.00.0000');
      });
    </script>
```
---
* Para o CEP, você deverá alterar a mesma seção que utilizou para fazer as alterações acima, basta alterar as ID's, da mesma forma. Desse modo, o código ficará assim:
```
  <script type="text/javascript">
    $(document).ready(function(){
        $('#insira-id-do-cpf').mask('000.000.000-00', {reverse: true});
	$('#insira-id-do-numero-da-acao').mask('0000000-00.0000.0.00.0000');
    
          $('#insira-id-do-cep').mask('00000-000'); });
          $("#insira-id-do-cep").focusout(function(){ var cep = $("#insira-id-do-cep").val();
          cep = cep.replace ("-","");
            {var urlStr = "https://viacep.com.br/ws/"+ cep +"/json/";
            $.ajax({ url: urlStr, crossDomain: true, type: "get", dataType: "json", success: function(data){
              $("#insira-id-logradouro").val(data.logradouro);
              $("#insira-id-bairro").val(data.bairro);
              $("#insira-id-localidade").val(data.localidade);
              $("#insira-id-estado").val(data.uf); }, error: function(erro){ console.log(erro);
      } }); } });

    </script>
```
 # Extra
* Campos das sections ficam na vertical e não na horizontal