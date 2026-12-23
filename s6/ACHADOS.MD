# S6 · Parte A — Achados no painel de clientes

Avaliador(a): Vitório Gomes

| # | Onde | O que observei | Heurística | Gravidade (0–4) |
|---|------|----------------|------------|-----------------|
| 1 | Botão de cadastro | Está escrito "POST", utilizando um termo técnico em vez de uma linguagem compreensível para o usuário, como "Cadastrar". | 2 (Correspondência entre o sistema e o mundo real) | 3 |
| 2 | Campos do formulário | Os campos não possuem rótulos visíveis que indiquem claramente quais informações devem ser preenchidas. | 6 (Reconhecimento em vez de memorização) | 3 |
| 3 | Campo de documento | O campo apresenta uma borda vermelha, indicando um possível erro, mas não informa ao usuário o motivo ou como corrigi-lo. | 9 (Ajuda aos usuários a reconhecer, diagnosticar e corrigir erros) | 3 |
| 4 | Cabeçalho da tabela | As colunas utilizam abreviações como "nm" e "doc", que podem dificultar a compreensão das informações. | 2 (Correspondência entre o sistema e o mundo real) | 2 |
| 5 | Cabeçalho da listagem | A expressão "REGISTROS (GET /CLIENTES)" apresenta termos técnicos de programação que não são necessários para o usuário final. | 2 (Correspondência entre o sistema e o mundo real) | 2 |
| 6 | Ações da tabela | Os ícones verdes com um X não possuem identificação textual, dificultando a compreensão de suas funções. | 6 (Reconhecimento em vez de memorização) | 3 |
| 7 | Campos do formulário | Não há indicação visível de quais campos são obrigatórios, deixando o usuário sem saber quais informações precisa fornecer. | 5 (Prevenção de erros) | 2 |
| 8 | Cabeçalho do sistema | A identificação "MÓDULO CAD_CLI v0.3" utiliza abreviações e códigos técnicos que não são intuitivos para o usuário. | 2 (Correspondência entre o sistema e o mundo real) | 1 |

## Lighthouse (Acessibilidade, Desktop)

- Antes dos consertos: 
    Desempenho: 100
    Acessibilidade: 47
    Práticas recomendadas: 96
    SEO: 73
- Depois do Passo A6: 
    Desempenho: 100
    Acessibilidade: 93
    Práticas recomendadas: 96
    SEO: 91
- Depois do Passo A7: 
    Desempenho: 100
    Acessibilidade: 100
    Práticas recomendadas: 96
    SEO: 91
- Depois do Passo A8: 
    Desempenho: 100
    Acessibilidade: 100
    Práticas recomendadas: 96
    SEO: 91

## Teste do teclado

- Antes: O foco do tab só é visível nos campos do formulário, o foco não chega ao botão "POST" e ao x em "registros". Enter no formulário não submete.
- Depois: Após os ajustes o foco do tab chega a todos os botões da tela e campos do formulário.