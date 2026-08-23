# Contador - Murilo Monteiro Silva

App simples em Jetpack Compose que implementa um contador com botões de incrementar e decrementar.

## Como o estado funciona e desafio implementado

O estado do contador é controlado pela variável `cliques`, criada com `remember { mutableStateOf(0) }`, que faz o Compose lembrar o valor entre recomposições e recompor automaticamente a UI sempre que ele muda. Como desafio opcional, implementei o **D1 — impedir que o contador fique negativo**: em vez de apenas desabilitar o botão "DECREMENTAR" quando `cliques == 0`, optei por escondê-lo completamente com um `if (cliques > 0)` dentro do `Row`. Assim, a cada recomposição a condição é reavaliada e o botão aparece ou desaparece dinamicamente conforme o valor do contador.


<img width="369" height="800" alt="Zero" src="https://github.com/user-attachments/assets/206bf751-f773-4bf6-b799-344fde65c3b4" />
<img width="369" height="800" alt="Maior que 0" src="https://github.com/user-attachments/assets/805dc776-9075-4ad6-b32b-5b23082b6015" />
