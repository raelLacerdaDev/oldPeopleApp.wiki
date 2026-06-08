# Endpoint
Método: `DELETE`

`Caminho: /registros/{id}`

Descrição
Gerencia o fluxo de exclusão em duas etapas de um item salvo. A primeira chamada retém o item e a segunda (passando o parâmetro confirmar=true) apaga o dado definitivamente.

Requisição
URL Params: id (string) — ID único do registro.

Query Params: confirmar (boolean) — true para apagar definitivamente; false ou ausente para apenas iniciar o fluxo de tela.


```JSON
{
  "status": "sucesso",
  "mensagem": "Janela de diálogo ativa. Aguardando dupla confirmação.",
  "idRegistro": "reg_12345",
  "estado": "aguardando_confirmacao"
}
```
**200 OK — Primeira Etapa: Aguardando Confirmação**

```JSON
{
  "status": "sucesso",
  "mensagem": "Dados apagados definitivamente do armazenamento interno.",
  "idRegistro": "reg_12345",
  "estado": "excluido"
}
```
**200 OK — Segunda Etapa: Excluído com Sucesso**

```JSON
{
  "status": "erro",
  "mensagem": "O registro solicitado não existe ou já foi apagado.",
  "codigoErro": "REGISTRO_NAO_ENCONTRADO"
} 
```
**404 Not Found — Registro Não Encontrado**