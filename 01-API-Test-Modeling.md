# Modelagem de Teste de API — Particionamento de Equivalência
### Endpoint

Método: `POST`

Caminho: `/registros`

### Contexto do Teste
Este teste valida as regras do RF01 (Captura Pareada), garantindo que o sistema obrigue o envio sequencial e completo do par de fotos (Objeto + Local), rejeitando fluxos incompletos conforme determinado pela RN-09.


### Partições de Equivalência — Envio de Mídias (Fotos)

Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Registro Completo | Envio simultâneo e válido da foto do objeto e da foto do local | Registro criado com sucesso (201 Created)
P2 | Ausência da Foto do Objeto | Envio apenas da foto do local, omitindo o objeto | Erro de validação de fluxo (400 Bad Request)
P3 | Ausência da Foto do Local | Envio apenas da foto do objeto, omitindo o local | Erro de validação de fluxo (400 Bad Request)
P4 | Registro sem Mídias | Envio dos metadados sem nenhuma das imagens anexadas | Erro de campos obrigatórios (400 Bad Request)

### Casos de Teste (CT)
CT01 — Partição P1: Registro Completo (Sucesso)
```JSON
{
  "categoria": "Remédios",
  "fotoObjeto": "data:image/jpeg;base64,/9j/4AAQSkZJRg...",
  "fotoLocal": "data:image/jpeg;base64,/4Y2FhZ2N0..."
}
```

Resultado esperado: _201 Created_ - Registro salvo com sucesso.

CT02 — Partição P2: Ausência da Foto do Objeto
```JSON
{
  "categoria": "Remédios",
  "fotoObjeto": null,
  "fotoLocal": "data:image/jpeg;base64,/4Y2FhZ2N0..."
}
```

Resultado esperado: _400 Bad Request_ - Mensagem: "A foto do objeto é obrigatória."

CT03 — Partição P3: Ausência da Foto do Local
```JSON
{
  "categoria": "Remédios",
  "fotoObjeto": "data:image/jpeg;base64,/9j/4AAQSkZJRg...",
  "fotoLocal": ""
}
```

Resultado esperado: _400 Bad Request_ - Mensagem: "A foto do local é obrigatória."

CT04 — Partição P4: Registro sem Mídias
```JSON 
{
  "categoria": "Chaves",
  "fotoObjeto": null,
  "fotoLocal": null
}
```

Resultado esperado: _400 Bad Request_ - Mensagem: "O par de fotos não foi enviado."