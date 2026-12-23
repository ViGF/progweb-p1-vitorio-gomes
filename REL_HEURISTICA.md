# S6 · Análise de heurísticas

Avaliador(a): Vitório Gomes

## Lighthouse (Acessibilidade, Desktop)

- Antes dos consertos: 100
- Depois dos consertos: 100

## Teste do teclado

- Antes: a maior parte dos elementos eram visíveis, porem ao clicar em uma área vazia e apertar tab o foco pulada o formulário de investidores
- Depois: o problema descrito foi corrifdo, o tab segue uma ordem natural.

## Problema 1
- **Onde:** navegação por teclado em toda a página, afetando principalmente o formulário de investidores.
- **O que observei:** ao clicar em uma área vazia localizada depois do formulário e pressionar Tab, o navegador retoma a navegação a partir do ponto clicado. O foco vai direto para as ações da tabela de investidores, sem passar pelos campos do formulário.
- **Heurística violada:** 7 (flexibilidade e eficiência de uso).
- **Gravidade:** 3
- **Correção proposta:** ao pressionar Tab sem um elemento focado, iniciar a navegação pelo primeiro campo do formulário de investidores, garantindo uma ordem previsível para o usuário.
- **Evidência:** reprodução no navegador: clique em área vazia abaixo da tabela seguido de Tab focou o botão "Editar" da tabela em vez do campo "Nome".

## Problema 2
- **Onde:** formulário de investidores e contas de investimento.
- **O que observei:** os campos obrigatórios não possuem indicação visual, como um asterisco, informando ao usuário que seu preenchimento é necessário.
- **Heurística violada:** 5 (prevenção de erros).
- **Gravidade:** 2
- **Correção proposta:** adicionar um asterisco aos campos obrigatórios e uma legenda explicativa nos formulários.
- **Evidência:** ![campos obrigatórios sem asterisco](docs/s6/campos-obrigatorios-sem-asterisco.png)

## Problema 3
- **Onde:** tabelas de investidores e contas de investimento.
- **O que observei:** as tabelas não possuem um elemento `caption` que descreva sua finalidade, dificultando a identificação do conteúdo por usuários de leitores de tela.
- **Heurística violada:** 6 (reconhecimento em vez de memorização).
- **Gravidade:** 2
- **Correção proposta:** adicionar um elemento `caption` com uma descrição clara para cada tabela.
- **Evidência:** `<table class="table table-hover align-middle mb-0">`, sem um elemento `caption`.

## Problema 4
- **Onde:** tabelas de investidores e contas de investimento.
- **O que observei:** quando as listas estão sendo carregadas, as mensagens de carregamento não possuem uma região `aria-live` para comunicar automaticamente a mudança de estado aos usuários de leitores de tela.
- **Heurística violada:** 1 (visibilidade do estado do sistema).
- **Gravidade:** 3
- **Correção proposta:** adicionar `role="status"` e `aria-live="polite"` aos elementos de carregamento, permitindo que leitores de tela anunciem quando o carregamento começar.
- **Evidência:** `<div id="investidores-carregando" class="text-center py-4 d-none">` e `<div id="contas-carregando" class="text-center py-4 d-none">`.

## Problema 5
- **Onde:** coluna "#" nas tabelas de investidores e contas de investimento.
- **O que observei:** a interface apresenta identificadores numéricos dos registros, como "2" para o investidor, que são informações técnicas desnecessárias para o usuário final e poluem visualmente a tabela.
- **Heurística violada:** 8 (estética e design minimalista).
- **Gravidade:** 2
- **Correção proposta:** remover a coluna de identificadores das tabelas, mantendo apenas as informações relevantes para o usuário, como nome, CPF, e-mail, celular e saldo.
- **Evidência:** `<th scope="col">#</th>` e os valores numéricos apresentados na primeira coluna das tabelas.

## Problemas corrigidos
- **Problema 1 — navegação por teclado:** corrigido no commit `2ea2b76` (`s6: corrige problema 1 - navegação por teclado`).
- **Problema 2 — campos obrigatórios:** corrigido no commit `110c20f` (`s6: corrige problema 2 - campos obrigatórios sem *`).
