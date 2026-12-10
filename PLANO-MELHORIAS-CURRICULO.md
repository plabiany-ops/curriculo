# Análise do currículo e plano de melhorias — Plabiany Rodrigo Acosta

_Data da análise: 2026-12-08_

## Arquivos lidos

**PDFs (6 hashes distintos):**

| Arquivo | Pág. | Observação |
|---|---|---|
| `Downloads/Curriculo_pt (1).pdf` (07/dez) | 5 | Versão mais recente; inclui parágrafos de "Experimentos" e sistema "AURA" |
| `Downloads/Curriculo_pt_2.pdf` (13/nov) | 5 | Quase idêntica à anterior |
| `Downloads/Curriculo_pt.pdf` = `curriculo_pt.pdf` = `plab_curriculo/assets/curriculo_pt.pdf` (23/set) | 4 | Mesmo hash — é o PDF que o site distribui |
| `Downloads/CV_2026.pdf` (17/set) | 4 | Título diferente ("Visão Computacional, IA, ...") |
| `Downloads/Curriculo/main_pt.pdf` (23/set) | 4 | Gerado de `main_pt.tex` |
| `Downloads/Curriculo/main.pdf` (18/set) | 4 | Versão EN, gerada de `main.tex` |

**Fontes:**

- LaTeX (set/2026): `/home/aura/Downloads/Curriculo/main.tex`, `main_pt.tex`, `header_fix.tex`
- Site: `/home/aura/plab_curriculo/index.html` + `js/main.js` (dados PT/EN embutidos) + `css/styles.css`
- **A fonte do PDF de 07/dez (5 págs.) não foi encontrada neste PC** (busca por "Agentes de IA", "AURA" e `plabiany-ops.github.io/curriculo` em todos os `.tex` = 0 resultados). Provavelmente foi editada na web (Overleaf) e só o PDF foi baixado.

---

## Pontos fortes (manter e destacar)

1. **Trajetória sólida e rara**: mestrado UFMS (2019–2021, contador de objetos em vídeo com tracking), graduação UFMS (2015–2018) e atuação em IA aplicada de 2021 a 2026 (Indext/UFMS, Ambev Tech, Alfaneo, Ecotrace, Pix Force/Petrobras, MSGÁS).
2. **6 artigos**: 3 revistas internacionais + 2 apresentações orais no WVC 2018 + LACLO.
3. **O site é melhor que o PDF**: o caso "olho-de-rã na soja" tem métrica concreta (90% vs. 38,3% do método tradicional, 330 imagens, SegNet com ponderação de classes), slider antes/depois e link para estudo interativo. Isso é exatamente o modelo que falta nas descrições de emprego.
4. Versões PT e EN já existem (PT atualizada, EN em `main.tex`).

## Problemas encontrados (por prioridade)

### P0 — Divergência de versões e fonte da verdade

- O site distribui o PDF de **23/set (4 págs.)**, mas o PDF mais recente é o de **07/dez (5 págs.)** — quem baixa do site recebe a versão antiga, sem "AURA" e sem os textos de experimentos.
- Existem **3 fontes concorrentes**: `.tex` em `Downloads/Curriculo` (set), dados em `js/main.js` do site e o PDF de dez sem fonte local.
- Dados divergentes entre elas: site aponta `plabiany.github.io`, o PDF de dez aponta `plabiany-ops.github.io/curriculo`; o site exibe o placeholder **"Em construção... Em Breve você verá"** no cartão Website (commit `30b5730`).
- 6 arquivos PDF com nomes improvisados (`(1)`, `_2`, `CV_2026`) — risco de enviar o errado.

### P0 — Erros de revisão presentes em todas as versões

- Ortografia/concordância: *Dashborads, autação* (atuação), *contator, arquitura, ara* (para), *inumeras, estátistica, Aplied* (Applied), *Managment* (Management), "foi realizado experimentos", "os experimentos foi", pontos finais duplicados.
- Mistura de idiomas no PDF PT: headings *Experience, Date of Birth, Curriculum Lattes* no meio do texto em português; no testemunho PT consta "Língua Brasileira" (correto: Portuguesa).
- Ícones de contato extraem como caracteres estranhos (`Í`, `B`, `H`, `M`) na leitura do PDF — prejudica ATS e impressão em preto/branco.

### P1 — Posicionamento diluído

- O título empilha **5 cargos** (IA Generativa, ML, Cientista de Dados, Deep Learning, Visão Computacional) e muda a cada versão. O recrutador não sabe para qual vaga você está se candidatando.
- O texto "Estudei nos últimos **8 anos**... no último ano tenho trabalhado..." está congelado há anos (em 2026 são ~11 anos desde 2015, e a experiência em visão computacional é anterior). O site repete "8+".

### P1 — Experiência descritiva, sem impacto

- Cada cargo tem **1 frase genérica** ("Pesquisa e Desenvolvimento de métodos de..."), repetida quase igual em 6 empregos. Não há entregas, métricas, escala, produção ou resultado de negócio.
- Provas de que há resultado, mas só aparecem fora do PDF de emprego: 90% vs. 38,3% (site), sistema "AURA" de orçamento de RH na MSGÁS (só no PDF de dez).
- "Big Pickle" listado como tecnologia do cargo atual é jargão interno — para o recrutador parece erro.

### P1 — Estrutura longa e diluidora

- 5 páginas (PDF atual) para um currículo de indústria: testemunho bilíngue ocupa ~1 página; lista completa de autores (16 nomes × 6 artigos) ocupa outra; cargos administrativos de 2009–2015 disputam espaço com a experiência em IA.
- Artigos sem ano, DOI ou link (exceto o Art. 4 que ganhou link só no site); "Aceito pela Revista..." não informa status real (publicado? aceito?) nem veículo/ano de forma padronizada.
- Habilidades em PDF: lista corrida de 14 bibliotecas + 8 linguagens sem priorização. No site, barrinhas com % arbitrários (Python 95, PHP 68, CUDA 62) sem evidência — e contradizem o texto corrido.

### P2 — Contato, privacidade e ATS

- Endereço completo, data de nascimento e telefone pessoal expostos no PDF e no site (hoje o padrão é cidade/UF + e-mail + links). Lattes interrompe a seção de artigos no meio da lista.
- Idiomas sem nível no PDF; no site EN e ES têm o mesmo rótulo ("Fala, leitura e escrita"), o que é impreciso.

---

## Plano de melhorias

### Fase 0 — Fonte única da verdade (fazer primeiro)

1. Escolher um repositório canônico (sugestão: novo repo `curriculo` ou o próprio `plab_curriculo`) e versionar nele: `main.tex`/`main_pt.tex` (recuperar a fonte do PDF de dez, se foi Overleaf) + os dados do site gerados da **mesma** fonte (JSON/YAML único).
2. Arquivar as duplicatas de Downloads; gerar sempre com nomes padrão: `plabiany-acosta-curriculo-pt.pdf` e `plabiany-acosta-curriculo-en.pdf`.
3. Atualizar `plab_curriculo/assets/curriculo_pt.pdf` (e EN) e republicar o site; eliminar o placeholder "Em construção".
4. **Critério de aceite**: um único comando/compilação gera PDF PT + PDF EN + dados do site, todos idênticos em conteúdo.

### Fase 1 — Posicionamento (decisão sua)

1. Definir **1 título-alvo por versão**. Sugestão de trilha dupla:
   - Indústria/IA Generativa: "Engenheiro de Machine Learning — IA Generativa & LLMs"
   - Visão Computacional: "Engenheiro de Visão Computacional / Deep Learning"
   (ou um título único enxuto: "Engenheiro de Machine Learning e IA Generativa | Visão Computacional".)
2. Recalcular tempos: "~10+ anos em IA/deep learning (desde 2015)" e reescrever o resumo em 3–4 linhas (o atual "testemunho" bilíngue vira um parágrafo "Sobre" por versão, sem duplicar).
3. **Critério de aceite**: título + resumo respondem em 10 segundos "quem é, para que vaga, maior prova".

### Fase 2 — Revisão textual completa

1. Correção ortográfica e gramatical PT-BR e EN (lista da seção P0 acima), padronizar todos os headings no idioma da versão, remover "Date of Birth"/"Língua Brasileira", uniformizar nomes de empresas/locais e o status/veículo/ano dos artigos.
2. Trocar ícones problemáticos por texto simples (e-mail, telefone, links) para extração limpa.
3. **Critério de aceite**: `pdftotext` do PDF final sem caracteres estranhos; spellcheck PT e EN limpos.

### Fase 3 — Experiência com impacto (o maior ganho)

Para cada cargo (2021–2026 primeiro), reescrever no formato:

> **Cargo — Empresa (período)**
> - Verbo de ação + entrega + métrica/escala + stack
> - Exemplo a validar com você: MSGÁS/AURA — "Construí o sistema de orçamento de RH (Django + LLMs) usado por N pessoas para planejar a folha de M quadros/meses..."

Métricas a resgatar (não inventar — confirmar com você): Ambev/YOLOv5 (classes, imagens, acurácia), Ecotrace/YOLOv8+LLM (acurácia, idiomas, volume), Alfaneo (NLP PT), Pix Force/Petrobras D-FINE (detecção de EPIs, desempenho), Indext (índices/NDVI). Remover "Big Pickle"; trocar "Chat-GPT" por "LLMs (GPT-4)".
Cargos de 2009–2015: reduzir a 1 linha ("Experiência administrativa — 2009–2015") na versão indústria.

### Fase 4 — Nova estrutura (versão indústria, 2–3 págs.)

1. Cabeçalho: nome, título-alvo, cidade/UF, e-mail, GitHub, site, Lattes (link).
2. Resumo (3–4 linhas, da Fase 1).
3. Experiência (Fase 3).
4. Projetos em destaque: olho-de-rã/WVC 2018 (com 90% vs. 38,3%), AURA/MSGÁS, contador de objetos do mestrado — com links.
5. Habilidades agrupadas por relevância (IA & Visão Computacional · LLMs/NLP · MLOps & Cloud · Desenvolvimento), **sem porcentagens**.
6. Formação (mestrado com 1 linha do tema; graduação 1 linha).
7. Publicações selecionadas: 3–4, com veículo + ano + link/DOI, autores resumidos ("Gonçalves et al."), nome do candidato em negrito.
8. Idiomas com nível honesto por idioma (ex.: EN técnico avançado; ES intermediário — confirmar).
9. Manter separada uma **versão acadêmica longa** (artigos completos + Lattes) para editais/pós-doc, em vez de inflar o PDF principal.

### Fase 5 — Site em sincronia (`plab_curriculo`)

1. Corrigir o cartão Website (remover placeholder), confirmar o domínio canônico (`plabiany-ops.github.io/curriculo` vs. `plabiany.github.io`) e usar o mesmo no PDF, no `og:url` e no Lattes-link.
2. Remover endereço completo, data de nascimento e telefone dos pills/cartões (manter cidade/UF, e-mail, GitHub, Lattes); estatísticas recalculadas (anos, artigos, posições de IA desde 2021).
3. Substituir barrinhas de % por grupos de habilidades ligadas a projetos; linkar o PDF novo nos botões de download.
4. **Critério de aceite**: site e PDFs contam a mesma história, com os mesmos números, na data de publicação.

### Fase 6 — Validação final

- Extrair texto dos PDFs (`pdftotext`) e conferir ordem de leitura/ATS; testar todos os links; imprimir em P&B; pedir leitura de uma pessoa externa (revisão humana) antes de enviar.
- Checklist de envio: nome do arquivo padrão, PDF PT/EN conforme a vaga, site atualizado no ar.

## Decisões que preciso de você

1. **Trilha de vaga-alvo**: IA Generativa/LLMs, Visão Computacional/CV, ou título único combinado?
2. **Domínio canônico** do site: `plabiany-ops.github.io/curriculo` (PDF de dez) ou `plabiany.github.io` (site atual)?
3. **Métricas reais** de cada emprego (acurácia, escala, usuários, economia de tempo) — o que pode ser divulgado?
4. **Posso remover** endereço completo, data de nascimento e cargos de 2009–2015 da versão principal (mantendo-os só na versão acadêmica/Lattes)?
5. Nível real de **Espanhol** (e se Inglês é "avançado/fluente" para leitura técnica e conversação)?

## Ordem sugerida de execução

Fase 0 (fonte única) → Fase 2 (correção rápida dos erros) → Fase 1 (título/resumo) → Fase 3 (métricas) → Fase 4 (estrutura 2–3 págs.) → Fase 5 (site) → Fase 6 (QA). Estimativa: 2–3 sessões de trabalho após suas respostas às decisões acima.
