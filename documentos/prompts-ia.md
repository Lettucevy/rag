# Registro de Uso de IA — Evolução do Projeto Smart-Base (RAG + HP-HL)

**Repositório:** `https://github.com/Lettucevy/rag` (branch `main`)  
**Projeto:** Smart-Base | Catálogo de Conhecimento & Helpdesk RAG (HP-HL + PostgreSQL pgvector)  
**Dupla:** Matheus Godoy Nunes e Vitório G.  

---

## Objetivo da Utilização da IA
A inteligência artificial foi utilizada como ferramenta de apoio para revisar o código-fonte do front-end (`index.html`), diagnosticar falhas de usabilidade e propor melhorias incrementais alinhadas ao plano de evolução da Nota 2, mantendo as decisões de arquitetura e implementação sob responsabilidade da dupla.

---

## Prompt 1 — Análise do `index.html` e Identificação de Melhorias

### Pergunta enviada à IA:
> Baseado nesse projeto (`https://github.com/Lettucevy/rag`) e no código do nosso `index.html` (Smart-Base | Catálogo de Conhecimento & Helpdesk RAG), quais bugs e melhorias reais podemos implementar e dividir em commits ao longo da semana?

### Resposta e Diagnóstico Aplicado:
A análise apontou três pontos principais de melhoria no front-end (`index.html`):
1. **Prevenção de requisições duplicadas e feedback visual:** Os botões de consulta semântica (`/api/rag`) e criação transacional de chamados (`/api/tickets`) alteravam apenas o texto durante o carregamento, mas permaneciam habilitados, permitindo cliques duplos. Além disso, erros na busca RAG disparavam um `alert()` nativo do navegador em vez de exibir um alerta integrado ao layout escuro da interface.
2. **Formatação da resposta de criação de chamado:** O retorno de `criarNovoChamado()` exibia itens iniciados por hífen (`-`) dentro de uma `<div>` simples em vez de uma lista estruturada (`<ul><li>`).
3. **Usabilidade no bloco de código e formulário:** Ausência de um botão de cópia rápida para os trechos de código em HP-HL retornados pelo RAG e falta de um botão para limpar os campos do formulário de abertura de chamados.

---

## Prompt 2 — Implementação de Trava nos Botões e Correção da Lista de Retorno (Commit 1)

### Pergunta enviada à IA:
> Como corrigir o problema de cliques duplos durante as requisições e estruturar a lista de confirmação após criar um chamado no `index.html`?

### Resposta e Código Aplicado:
Foram atualizadas as funções `executarBuscaRag()` e `criarNovoChamado()` no `<script>` do `index.html`:
- Adicionado `btn.disabled = true` e `btn.style.opacity = '0.7'` no início das requisições `fetch`, restaurando o estado original no bloco `finally`.
- Substituído o `alert()` nativo em `executarBuscaRag()` por uma caixa de erro estilizada com `.telemetry-box` no `#ragResultsArea`.
- Convertidos os itens de confirmação do protocolo criado em `criarNovoChamado()` para uma lista HTML semântica (`<ul><li>`).

**Commit gerado:**  
`Bugfix: desabilita botoes durante requisicoes e corrige lista de confirmacao de chamado`

---

## Prompt 3 — Novas Funcionalidades de Usabilidade no Front-end (Commits 2 e 3)

### Pergunta enviada à IA:
> Quais próximas funcionalidades posso adicionar no `index.html` para facilitar o uso do diagnóstico RAG e do formulário de chamados?

### Resposta e Código Aplicado:
1. **Cópia rápida de código HP-HL:** Inclusão do botão `📋 Copiar código HP-HL` acima do `.code-block` retornado na consulta RAG, utilizando `navigator.clipboard.writeText()` com feedback visual temporário (`✅ Copiado!`).
2. **Limpeza rápida do formulário:** Inclusão do botão secundário `🧹 Limpar` ao lado do botão de persistência via Prisma `$transaction`, associado à função `limparFormularioTicket()` para resetar os campos de título, descrição, código HP-HL, prioridade e mensagem de saída.

**Commits planejados/gerados:**  
- `Nova feature: adiciona botao para copiar trecho de codigo HP-HL na resposta RAG`  
- `Nova feature: adiciona botao para limpar campos do formulario de chamados`
