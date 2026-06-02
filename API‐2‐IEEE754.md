<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Teste de Interface 2 — Conversor IEEE 754</h1><h2>1. Modelagem do Teste de Interface</h2><h3>Técnica utilizada</h3><p>Para este teste foi utilizada a técnica de <strong>Particionamento de Equivalência</strong>.</p><p>A interface testada permite ao usuário informar um número decimal e solicitar a conversão para o padrão IEEE 754 de 32 bits. Os testes foram definidos com base em classes de entrada válidas, contemplando número positivo, número negativo e valor zero.</p><h3>Interface testada</h3><p>Tela inicial do sistema BitLogic Lab Engine.</p><pre><code class="language-text">http://localhost:3000
</code></pre><h3>Elementos da interface</h3>
Elemento | Identificador
-- | --
Campo de valor decimal | id=valor
Botão de conversão | id=btnIeee
Resultado da conversão | id=resultIeee

<h3>Conclusão</h3><p>Os testes automatizados executados na interface de conversão IEEE 754 apresentaram conformidade com o comportamento esperado. Os cenários de número positivo, número negativo e valor zero retornaram corretamente os resultados esperados na tela.</p></body></html><!--EndFragment-->
</body>
</html># Teste de Interface 2 — Conversor IEEE 754

## 1. Modelagem do Teste de Interface

### Técnica utilizada

Para este teste foi utilizada a técnica de **Particionamento de Equivalência**.

A interface testada permite ao usuário informar um número decimal e solicitar a conversão para o padrão IEEE 754 de 32 bits. Os testes foram definidos com base em classes de entrada válidas, contemplando número positivo, número negativo e valor zero.

### Interface testada

Tela inicial do sistema BitLogic Lab Engine.

```text
http://localhost:3000
```

### Elementos da interface

| Elemento               | Identificador |
| ---------------------- | ------------- |
| Campo de valor decimal | id=valor      |
| Botão de conversão     | id=btnIeee    |
| Resultado da conversão | id=resultIeee |

### Partições de equivalência

| Índice | Partição        | Descrição                    | Resultado esperado                |
| ------ | --------------- | ---------------------------- | --------------------------------- |
| P1     | Número positivo | Valor decimal maior que zero | Resultado com sinal igual a 0     |
| P2     | Número negativo | Valor decimal menor que zero | Resultado com sinal igual a 1     |
| P3     | Valor zero      | Valor decimal igual a zero   | Resultado com binário de 32 zeros |

### Casos de teste derivados

#### CT01 — Número positivo

| Campo | Valor |
| ----- | ----- |
| Valor | 0.5   |

Resultado esperado:

```text
"sinal": "0"
```

#### CT02 — Número negativo

| Campo | Valor |
| ----- | ----- |
| Valor | -3.14 |

Resultado esperado:

```text
"sinal": "1"
```

#### CT03 — Valor zero

| Campo | Valor |
| ----- | ----- |
| Valor | 0     |

Resultado esperado:

```text
"binario32": "00000000000000000000000000000000"
```

---

## 2. Implementação do Teste com Robot Framework e SeleniumLibrary

### Ferramentas utilizadas

| Item       | Valor                 |
| ---------- | --------------------- |
| Ferramenta | Robot Framework       |
| Biblioteca | SeleniumLibrary       |
| Navegador  | Google Chrome         |
| Ambiente   | Localhost             |
| URL        | http://localhost:3000/ |

### Arquivo de teste

```text
tests/robot/ieee754.robot
```

### Script implementado

```robot
*** Settings ***
Library    SeleniumLibrary

Suite Setup       Abrir navegador
Suite Teardown    Fechar navegador

*** Variables ***
${URL}              http://localhost:3000
${BROWSER}          chrome

${INPUT_VALOR}      id=valor
${BTN_IEEE}         id=btnIeee
${RESULT_IEEE}      id=resultIeee

*** Test Cases ***

CT01 - Numero positivo deve retornar sinal 0
    Informar valor    0.5
    Clicar em converter
    Resultado deve conter    "sinal": "0"

CT02 - Numero negativo deve retornar sinal 1
    Informar valor    -3.14
    Clicar em converter
    Resultado deve conter    "sinal": "1"

CT03 - Valor zero deve retornar binario com 32 zeros
    Informar valor    0
    Clicar em converter
    Resultado deve conter    "binario32": "00000000000000000000000000000000"

*** Keywords ***

Abrir navegador
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Wait Until Element Is Visible    ${INPUT_VALOR}    timeout=10s

Fechar navegador
    Close Browser

Informar valor
    [Arguments]    ${valor}
    Go To    ${URL}
    Wait Until Element Is Visible    ${INPUT_VALOR}    timeout=10s
    Clear Element Text    ${INPUT_VALOR}
    Input Text    ${INPUT_VALOR}    ${valor}

Clicar em converter
    Click Button    ${BTN_IEEE}
    Wait Until Element Is Visible    ${RESULT_IEEE}    timeout=10s

Resultado deve conter
    [Arguments]    ${texto}
    Element Should Contain    ${RESULT_IEEE}    ${texto}
```

### Passos para execução

Primeiro, iniciar o projeto:

```bash
npm install
npm start
```

Depois, instalar as dependências dos testes:

```bash
pip install -r requirements.txt
```

Executar o teste:

```bash
robot -d test-results/ieee754 tests/robot/ieee754.robot
```

---

## 3. Relatório de Execução dos Testes

### Ambiente de testes

| Item             | Valor                 |
| ---------------- | --------------------- |
| Ferramenta       | Robot Framework       |
| Biblioteca       | SeleniumLibrary       |
| Navegador        | Google Chrome         |
| Ambiente         | Localhost             |
| URL              | http://localhost:3000/ |
| Data de execução | 01/06/2026            |

### Resultado dos casos de teste

| Caso de Teste          | Resultado esperado                                | Resultado obtido                                  | Status   |
| ---------------------- | ------------------------------------------------- | ------------------------------------------------- | -------- |
| CT01 — Número positivo | `"sinal": "0"`                                    | `"sinal": "0"`                                    | Aprovado |
| CT02 — Número negativo | `"sinal": "1"`                                    | `"sinal": "1"`                                    | Aprovado |
| CT03 — Valor zero      | `"binario32": "00000000000000000000000000000000"` | `"binario32": "00000000000000000000000000000000"` | Aprovado |

### Arquivos de evidência da execução

| Arquivo     | Descrição                               | Link                                                               |
| ----------- | --------------------------------------- | ------------------------------------------------------------------ |
| report.html | Resumo executivo da execução dos testes | [[Abrir report.html](https://chatgpt.com/blob/main/test-results/ieee754/report.html)](../blob/main/test-results/ieee754/report.html) |
| log.html    | Log detalhado da execução dos testes    | [[Abrir log.html](https://chatgpt.com/blob/main/test-results/ieee754/log.html)](../blob/main/test-results/ieee754/log.html)       |
| output.xml  | Resultado bruto da execução dos testes  | [[Abrir output.xml](https://chatgpt.com/blob/main/test-results/ieee754/output.xml)](../blob/main/test-results/ieee754/output.xml)   |

### Comando de execução utilizado

```bash
robot -d test-results/ieee754 tests/robot/ieee754.robot
```

### Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 3               | 3         | 0          |

### Conclusão

Os testes automatizados executados na interface de conversão IEEE 754 apresentaram conformidade com o comportamento esperado. Os cenários de número positivo, número negativo e valor zero retornaram corretamente os resultados esperados na tela.