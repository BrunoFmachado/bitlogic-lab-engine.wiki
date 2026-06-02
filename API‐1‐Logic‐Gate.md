<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Teste de API 1 — Logic Gate</h1><h2>1. Modelagem do Teste de API</h2><h3>Técnica utilizada</h3><p>Para este teste foi utilizada a técnica de <strong>Tabela de Decisão</strong>, considerando as combinações possíveis entre o tipo de porta lógica e os valores de entrada.</p><p>O endpoint testado realiza a simulação de portas lógicas digitais, recebendo o tipo da porta e os valores binários das entradas. A partir dessas informações, a API deve retornar a saída correta da operação lógica.</p><h3>Endpoint testado</h3><pre><code class="language-http">POST /logic-gate
</code></pre><h3>Regras de negócio</h3>
Regra | Condição | Resultado esperado
-- | -- | --
R1 | Porta lógica AND com entradas 1 e 1 | Saída 1
R2 | Porta lógica AND com entradas 1 e 0 | Saída 0
R3 | Porta lógica OR com entradas 0 e 0 | Saída 0
R4 | Porta lógica XOR com entradas 1 e 1 | Saída 0
R5 | Porta lógica NOT com entrada 1 | Saída 0
R6 | Porta lógica inválida | Erro 400
R7 | Entrada A inválida | Erro 400
R8 | Entrada B inválida para portas que exigem duas entradas | Erro 400

<h3>Conclusão</h3><p>Os testes executados no endpoint <code inline="">POST /logic-gate</code> apresentaram conformidade com os resultados esperados. As combinações válidas de portas lógicas retornaram corretamente as saídas esperadas, e os cenários inválidos retornaram mensagens de erro adequadas com status HTTP 400.</p></body></html><!--EndFragment-->
</body>
</html># Teste de API 1 — Logic Gate

## 1. Modelagem do Teste de API

### Técnica utilizada

Para este teste foi utilizada a técnica de **Tabela de Decisão**, considerando as combinações possíveis entre o tipo de porta lógica e os valores de entrada.

O endpoint testado realiza a simulação de portas lógicas digitais, recebendo o tipo da porta e os valores binários das entradas. A partir dessas informações, a API deve retornar a saída correta da operação lógica.

### Endpoint testado

```http
POST /logic-gate
```

### Regras de negócio

| Regra | Condição                                                | Resultado esperado |
| ----- | ------------------------------------------------------- | ------------------ |
| R1    | Porta lógica AND com entradas 1 e 1                     | Saída 1            |
| R2    | Porta lógica AND com entradas 1 e 0                     | Saída 0            |
| R3    | Porta lógica OR com entradas 0 e 0                      | Saída 0            |
| R4    | Porta lógica XOR com entradas 1 e 1                     | Saída 0            |
| R5    | Porta lógica NOT com entrada 1                          | Saída 0            |
| R6    | Porta lógica inválida                                   | Erro 400           |
| R7    | Entrada A inválida                                      | Erro 400           |
| R8    | Entrada B inválida para portas que exigem duas entradas | Erro 400           |

### Tabela de decisão

| Condição / Caso                 | CT01    | CT02    | CT03    | CT04    | CT05    | CT06           | CT07               |
| ------------------------------- | ------- | ------- | ------- | ------- | ------- | -------------- | ------------------ |
| Porta lógica válida             | S       | S       | S       | S       | S       | N              | S                  |
| Entrada A válida                | S       | S       | S       | S       | S       | S              | N                  |
| Entrada B válida ou não exigida | S       | S       | S       | S       | S       | S              | S                  |
| Operação esperada               | AND     | AND     | OR      | XOR     | NOT     | Inválida       | AND                |
| Resultado esperado              | Saída 1 | Saída 0 | Saída 0 | Saída 0 | Saída 0 | Porta inválida | Entrada A inválida |

### Casos de teste derivados

#### CT01 — Porta AND com entradas 1 e 1

```json
{
  "gate": "AND",
  "a": 1,
  "b": 1
}
```

Resultado esperado:

```json
{
  "status": "sucesso",
  "gate": "AND",
  "saida": 1
}
```

#### CT02 — Porta AND com entradas 1 e 0

```json
{
  "gate": "AND",
  "a": 1,
  "b": 0
}
```

Resultado esperado:

```json
{
  "status": "sucesso",
  "gate": "AND",
  "saida": 0
}
```

#### CT03 — Porta OR com entradas 0 e 0

```json
{
  "gate": "OR",
  "a": 0,
  "b": 0
}
```

Resultado esperado:

```json
{
  "status": "sucesso",
  "gate": "OR",
  "saida": 0
}
```

#### CT04 — Porta XOR com entradas 1 e 1

```json
{
  "gate": "XOR",
  "a": 1,
  "b": 1
}
```

Resultado esperado:

```json
{
  "status": "sucesso",
  "gate": "XOR",
  "saida": 0
}
```

#### CT05 — Porta NOT com entrada 1

```json
{
  "gate": "NOT",
  "a": 1
}
```

Resultado esperado:

```json
{
  "status": "sucesso",
  "gate": "NOT",
  "saida": 0
}
```

#### CT06 — Porta lógica inválida

```json
{
  "gate": "NAND",
  "a": 1,
  "b": 1
}
```

Resultado esperado:

```json
{
  "status": "erro",
  "mensagem": "Porta lógica inválida",
  "codigoErro": "GATE_INVALIDA"
}
```

#### CT07 — Entrada A inválida

```json
{
  "gate": "AND",
  "a": 2,
  "b": 1
}
```

Resultado esperado:

```json
{
  "status": "erro",
  "mensagem": "Entrada A inválida. Use 0 ou 1.",
  "codigoErro": "ENTRADA_A_INVALIDA"
}
```

---

## 2. Documentação do Endpoint

### Endpoint

```http
POST /logic-gate
```

### Descrição

Endpoint responsável por simular portas lógicas digitais, retornando a saída da operação conforme o tipo da porta informada e os valores binários de entrada.

### Base URL

```text
http://localhost:3000
```

### URL completa

```text
http://localhost:3000/logic-gate
```

### Método HTTP

```http
POST
```

### Headers

| Chave        | Valor            |
| ------------ | ---------------- |
| Content-Type | application/json |

### Body da requisição

```json
{
  "gate": "AND",
  "a": 1,
  "b": 1
}
```

### Parâmetros

| Campo | Tipo   | Obrigatório                  | Descrição                                                 |
| ----- | ------ | ---------------------------- | --------------------------------------------------------- |
| gate  | string | Sim                          | Tipo da porta lógica. Valores aceitos: AND, OR, NOT e XOR |
| a     | number | Sim                          | Entrada A. Deve ser 0 ou 1                                |
| b     | number | Obrigatório, exceto para NOT | Entrada B. Deve ser 0 ou 1                                |

### Resposta de sucesso — 200

```json
{
  "status": "sucesso",
  "gate": "AND",
  "entradas": {
    "a": 1,
    "b": 1
  },
  "saida": 1,
  "timestamp": "2026-06-01T20:00:00.000Z"
}
```

### Resposta de erro — 400 — Porta inválida

```json
{
  "status": "erro",
  "mensagem": "Porta lógica inválida",
  "codigoErro": "GATE_INVALIDA",
  "timestamp": "2026-06-01T20:00:00.000Z"
}
```

### Resposta de erro — 400 — Entrada A inválida

```json
{
  "status": "erro",
  "mensagem": "Entrada A inválida. Use 0 ou 1.",
  "codigoErro": "ENTRADA_A_INVALIDA",
  "timestamp": "2026-06-01T20:00:00.000Z"
}
```

### Resposta de erro — 400 — Entrada B inválida

```json
{
  "status": "erro",
  "mensagem": "Entrada B inválida. Use 0 ou 1.",
  "codigoErro": "ENTRADA_B_INVALIDA",
  "timestamp": "2026-06-01T20:00:00.000Z"
}
```

---

## 3. Implementação do Teste no Postman

### Configuração inicial

Para execução dos testes no Postman, a API deve estar em execução localmente.

Comando para iniciar o projeto:

```bash
npm install
npm start
```

Após iniciar o servidor, a API ficará disponível em:

```text
http://localhost:3000
```

### Requisição no Postman

| Item   | Valor                            |
| ------ | -------------------------------- |
| Método | POST                             |
| URL    | http://localhost:3000/logic-gate |
| Header | Content-Type: application/json   |
| Body   | raw / JSON                       |

---

### CT01 — Porta AND com entradas 1 e 1

#### Body

```json
{
  "gate": "AND",
  "a": 1,
  "b": 1
}
```

#### Script na aba Tests

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Status deve ser sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("sucesso");
});

pm.test("Saída deve ser 1", function () {
    var json = pm.response.json();
    pm.expect(json.saida).to.eql(1);
});
```

---

### CT02 — Porta AND com entradas 1 e 0

#### Body

```json
{
  "gate": "AND",
  "a": 1,
  "b": 0
}
```

#### Script na aba Tests

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Saída deve ser 0", function () {
    var json = pm.response.json();
    pm.expect(json.saida).to.eql(0);
});
```

---

### CT03 — Porta OR com entradas 0 e 0

#### Body

```json
{
  "gate": "OR",
  "a": 0,
  "b": 0
}
```

#### Script na aba Tests

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Saída deve ser 0", function () {
    var json = pm.response.json();
    pm.expect(json.saida).to.eql(0);
});
```

---

### CT04 — Porta XOR com entradas 1 e 1

#### Body

```json
{
  "gate": "XOR",
  "a": 1,
  "b": 1
}
```

#### Script na aba Tests

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Saída deve ser 0", function () {
    var json = pm.response.json();
    pm.expect(json.saida).to.eql(0);
});
```

---

### CT05 — Porta NOT com entrada 1

#### Body

```json
{
  "gate": "NOT",
  "a": 1
}
```

#### Script na aba Tests

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Saída deve ser 0", function () {
    var json = pm.response.json();
    pm.expect(json.saida).to.eql(0);
});
```

---

### CT06 — Porta lógica inválida

#### Body

```json
{
  "gate": "NAND",
  "a": 1,
  "b": 1
}
```

#### Script na aba Tests

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de porta inválida", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Porta lógica inválida");
});
```

---

### CT07 — Entrada A inválida

#### Body

```json
{
  "gate": "AND",
  "a": 2,
  "b": 1
}
```

#### Script na aba Tests

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de entrada A inválida", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Entrada A inválida. Use 0 ou 1.");
});
```

---

## 4. Relatório de Execução dos Testes

### Endpoint testado

```http
POST /logic-gate
```

### Ambiente de testes

| Item             | Valor                 |
| ---------------- | --------------------- |
| Ferramenta       | Postman               |
| Ambiente         | Localhost             |
| Base URL         | http://localhost:3000/ |
| Data de execução | 01/06/2026            |
| Projeto          | BitLogic Lab Engine   |

### Resultado dos casos de teste

| Caso de Teste             | Resultado esperado          | Resultado obtido            | Status   |
| ------------------------- | --------------------------- | --------------------------- | -------- |
| CT01 — AND 1 e 1          | 200 — Saída 1               | 200 — Saída 1               | Aprovado |
| CT02 — AND 1 e 0          | 200 — Saída 0               | 200 — Saída 0               | Aprovado |
| CT03 — OR 0 e 0           | 200 — Saída 0               | 200 — Saída 0               | Aprovado |
| CT04 — XOR 1 e 1          | 200 — Saída 0               | 200 — Saída 0               | Aprovado |
| CT05 — NOT 1              | 200 — Saída 0               | 200 — Saída 0               | Aprovado |
| CT06 — Porta inválida     | 400 — Porta lógica inválida | 400 — Porta lógica inválida | Aprovado |
| CT07 — Entrada A inválida | 400 — Entrada A inválida    | 400 — Entrada A inválida    | Aprovado |

### Evidência — CT01

```json
{
  "status": "sucesso",
  "gate": "AND",
  "entradas": {
    "a": 1,
    "b": 1
  },
  "saida": 1,
  "timestamp": "2026-06-01T20:00:00.000Z"
}
```

### Evidência — CT06

```json
{
  "status": "erro",
  "mensagem": "Porta lógica inválida",
  "codigoErro": "GATE_INVALIDA",
  "timestamp": "2026-06-01T20:00:00.000Z"
}
```

### Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 7               | 7         | 0          |

### Conclusão

Os testes executados no endpoint `POST /logic-gate` apresentaram conformidade com os resultados esperados. As combinações válidas de portas lógicas retornaram corretamente as saídas esperadas, e os cenários inválidos retornaram mensagens de erro adequadas com status HTTP 400.