<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Teste de Interface 1 — Simulador de Portas Lógicas</h1><h2>1. Modelagem do Teste de Interface</h2><h3>Técnica utilizada</h3><p>Para este teste foi utilizada a técnica de <strong>Tabela de Decisão</strong>.</p><p>A interface testada permite ao usuário selecionar uma porta lógica, informar os valores das entradas binárias e executar a simulação. Após a execução, o sistema deve apresentar na tela o resultado correto da operação lógica.</p><h3>Interface testada</h3><pre><code class="language-text">http://localhost:3000
</code></pre><h3>Elementos da interface</h3>
Elemento | Identificador
-- | --
Seleção da porta lógica | id=gate
Entrada A | id=inputA
Entrada B | id=inputB
Botão de simulação | id=btnGate
Resultado da simulação | id=resultGate

<p>Resultado esperado:</p><pre><code class="language-text">"saida": 0
</code></pre><h2>Conclusão da Modelagem</h2><p>A modelagem por tabela de decisão permite validar diferentes combinações entre portas lógicas e entradas binárias. Os casos definidos cobrem os principais comportamentos esperados da interface de simulação, verificando se o resultado exibido na tela corresponde à operação lógica selecionada.</p></body></html><!--EndFragment-->
</body>
</html>