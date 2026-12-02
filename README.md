<div align="center">

# Olá, eu sou Bruno Marafiga 👋

### 📊 Dados, Business Intelligence & IA Aplicada | SQL, Python, Power BI (DAX) & Governança (LGPD)
**Graduando em Gestão da Informação — Universidade Federal do Paraná (UFPR)**  
*5 disciplinas cursadas no Mestrado em Ciência de Dados (PPGCD/UFPR) • Pesquisador no Projeto HarmonIA (UFPR + Banco Itaú)*

<p align="center">
  <a href="https://linkedin.com/in/bruno-marafiga" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://brunomarafiga.github.io/portfolio/"><img src="https://img.shields.io/badge/Portf%C3%B3lio%20Web-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfólio" /></a>
  <a href="https://orcid.org/0009-0002-0806-7771" target="_blank"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID" /></a>
  <a href="mailto:brunomarafiga@proton.me"><img src="https://img.shields.io/badge/ProtonMail-6D4AFF?style=for-the-badge&logo=protonmail&logoColor=white" alt="Email" /></a>
</p>

---

> *"Transformo bases fragmentadas e processos manuais em painéis executivos no Power BI, consultas SQL e automações auditáveis em Python — conectando rigor estatístico e governança de dados (LGPD)."*

</div>

---

## 👨‍💻 Sobre Mim

Sou graduando em **Gestão da Informação** na **Universidade Federal do Paraná (UFPR)** (conclusão prevista: Dez/2027), com 5 disciplinas cursadas no Mestrado em Ciência de Dados (**PPGCD/UFPR**) e artigo científico publicado em bancos vetoriais e embeddings (2025).

Minha atuação conecta as duas pontas da operação de dados:
1. **Análise, BI & Código:** Construção de painéis executivos (`Power BI` com `DAX` e `Power Query M`), consultas (`SQL` — MySQL, PostgreSQL, SQLite) e automações/pipelines em `Python` e `R`.
2. **Governança & IA Aplicada:** Conformidade regulatória (`LGPD`/`DAMA-DMBOK`), auditoria transacional e pipelines híbridos com LLMs locais e em nuvem.

---

## 🏛️ Experiência Institucional & Pesquisa

* **Estagiário em Dados e Gestão Operacional — PROGRAD / COAPPE (UFPR)** *(Abr/2026 – Presente)*
  * Desenvolvi algoritmo auditável em Python (`pandas`, `openpyxl`, `csv`) para alocação de avaliadores e ensalamento da **17ª SIEPE** sobre **mais de 1.700 resumos** (ambiente com +40 mil usuários ativos), reduzindo semanas de trabalho manual para **menos de 10 minutos** com **0% de autoavaliação**.
  * Criei pipeline em Python (`python-docx`) para emissão em lote de certificados do PVA, conduzi validações funcionais (UAT), redigi relatório em padrão **PMI/PMBOK** e submeti proposta formal de requisitos de software à **AGTIC/UFPR**.

* **Pesquisador em IA e Engenharia de Dados — Projeto HarmonIA / LumIA (UFPR + Banco Itaú)** *(Set/2026 – Presente)*
  * Construí o pipeline incremental [`webcrawler-tool-context`](https://github.com/brunomarafiga/webcrawler-tool-context) (Python 3.12, `uv`/Poetry, CLI) com crawling em conformidade com `robots.txt` e hash SHA-256 para catalogação de **226 ferramentas de IA e Dados**.
  * Modelei banco relacional de auditoria em **SQLite** (3 tabelas: `crawl_log`, `scrape_evidence`, `generation_log`) e integrei inferência híbrida (**Ollama/Qwen 2.5 7B local** + **Google Gemini API**) com validação determinística (600–900 caracteres, 5 elementos obrigatórios) e taxonomia de 18 campos.

* **Estagiário em Análise de Dados e BI — Coordenadoria de Indicadores e Avaliação Institucional (CIAI / UFPR)** *(Out/2025 – Mar/2026)*
  * Consolidei **4 anos de avaliações oficiais do MEC/SINAES (2022–2025)** em um painel executivo no **Power BI com 8 páginas e 61 visuais** (*Resumo*, *Panorama Geral*, *Série Histórica*, **ODP**, **CDT**, **INFR**, *Nuvem de Palavras* e *Matriz*) para a Reitoria, pró-reitores e coordenadores de curso.
  * Realizei extração, limpeza, anonimização (LGPD) e estruturação de microdados sensíveis em **Python, R, SQL e Power Query (M)**, além de Análise de Conteúdo (Bardin).

* **Pesquisador PIBIC em Dados para IA — Observatório Brasileiro de Inteligência Artificial (OBIA / UFPR)** *(Ago/2025 – Ago/2026)*
  * Desenvolvi scripts de web scraping em Python (`corpus-literario-ia`) para coleta, limpeza, normalização e curadoria de corpora literários e textuais em Língua Portuguesa para pesquisa em PLN, com documentação versionada no GitHub.

* **Extensionista Voluntário — PEGI / PROGRAD (UFPR)** *(Mai/2024 – Dez/2024 · 420h)*
  * Padronização documental, manuais técnicos e fluxos informacionais para a curricularização da extensão universitária.

---

## 🚀 Projetos Técnicos em Destaque

### 🛠️ Dados, BI, Automação & Inteligência Artificial
| Projeto | Descrição | Stack | Acesso |
|---|---|---|---|
| **[webcrawler-tool-context](https://github.com/brunomarafiga/webcrawler-tool-context)** | Pipeline incremental de crawling, auditoria em SQLite e validação determinística com LLMs (Ollama/Qwen 2.5 + Gemini API) para **226 ferramentas** da base HarmonIA/LumIA (UFPR + Itaú). | `Python 3.12`, `SQLite`, `Ollama`, `Gemini API`, `uv`/`Poetry` | [🔗 Repositório](https://github.com/brunomarafiga/webcrawler-tool-context) |
| **[extracao-relatorios-emec](https://github.com/brunomarafiga/extracao-relatorios-emec)** | Pipeline de extração e Análise de Conteúdo (Bardin) de relatórios do MEC/SINAES que alimentou o painel Power BI de **8 páginas e 61 visuais (2022–2025)** do CIAI/UFPR. | `Python`, `Pandas`, `Regex`, `PDFPlumber`, `Power BI` | [🔗 Repositório](https://github.com/brunomarafiga/extracao-relatorios-emec) |
| **[ensalamento-siepe](https://github.com/brunomarafiga/ensalamento-siepe)** | Algoritmo heurístico em Python para alocação automatizada de avaliadores e distribuição de apresentações do SIEPE (+1.700 resumos) sem choques de horário. | `Python`, `Pandas`, `Otimização`, `Logística` | [🔗 Repositório](https://github.com/brunomarafiga/ensalamento-siepe) |
| **[gestor-horas-formativas-ufpr](https://github.com/brunomarafiga/gestor-horas-formativas-ufpr)** | Aplicação serverless que utiliza IA generativa (Google Gemini API) para leitura, classificação e validação em lote de certificados universitários. | `Python`, `Google Gemini API`, `PyScript`, `HTML5` | [🌐 Live Demo](https://brunomarafiga.github.io/gestor-horas-formativas-ufpr/) • [Código](https://github.com/brunomarafiga/gestor-horas-formativas-ufpr) |
| **[gerador-certificados-ufpr](https://github.com/brunomarafiga/gerador-certificados-ufpr)** | Aplicação client-side para geração em lote de certificados personalizados diretamente no navegador a partir de planilhas Excel. | `JavaScript`, `HTML5 Canvas`, `SheetJS` | [🌐 Live Demo](https://brunomarafiga.github.io/gerador-certificados-ufpr/) • [Código](https://github.com/brunomarafiga/gerador-certificados-ufpr) |
| **[corpus-literario-ia](https://github.com/brunomarafiga/corpus-literario-ia)** | Scripts de coleta web e pré-processamento textual para construção de corpus em Português durante o PIBIC no OBIA/UFPR (`2025–2026`). | `Python`, `BeautifulSoup`, `NLP`, `Pandas` | [🔗 Repositório](https://github.com/brunomarafiga/corpus-literario-ia) |

### 🔬 Pesquisa Acadêmica & Produção Científica
| Produção / Pesquisa | Foco & Metodologia | Status / Referência | Acesso |
|---|---|---|---|
| **Bancos Vetoriais e Modelos de Embedding** | Avaliação comparativa de desempenho na recuperação semântica em Língua Portuguesa (*Research, Society and Development*, 2025). | `Artigo Publicado (2025)` | [🔗 DOI 10.33448/rsd-v14i10.49768](https://doi.org/10.33448/rsd-v14i10.49768) |
| **Arquitetura da Informação & Moodle UFPR** | Investigação sobre arquitetura da informação, usabilidade (UX) e organização de conteúdos com grupos focais e Análise Temática Reflexiva. | `TCC em Andamento`, `LaTeX`, `abntex2` | [🔗 Ver Projeto](https://github.com/brunomarafiga/pesquisa-moodle-arquitetura-informacao) |
| **Carga Cognitiva em AVAs** | Revisão sistemática de literatura (Scopus, ERIC, Rayyan) sobre carga cognitiva e métricas biométricas (eye-tracking e GSR). | `Artigo em Preparação`, `LaTeX`, `abntex2` | [🔗 Ver Projeto](https://github.com/brunomarafiga/carga-cognitiva-ambientes-virtuais) |

---

## 🎓 Formação Acadêmica & Formação Complementar

* **Bacharelado em Gestão da Informação — UFPR** *(Ago/2023 – Dez/2027, Previsão)*
  * *Disciplinas cursadas no Programa de Pós-Graduação em Ciência de Dados (PPGCD/UFPR):*
    * Análise de Dados A (60h)
    * Estatística para Ciência de Dados (30h)
    * Métodos Quantitativos para Ciência de Dados (30h)
    * Fundamentos e Ferramentas de Ciência de Dados (30h)
    * Tópicos em Ciência de Dados (30h)
* **Graduação em Ciências Sociais — UFMT** *(Mar/2017 – Mai/2020 · Interrompida)*
* **Formação Complementar Relevante:**
  * **Microsoft Power BI para BI e Data Science** *(Data Science Academy — 72h)*
  * **Fundamentos de Engenharia de Dados** *(Data Science Academy — 24h)*
  * **Google Project Management (Foundations, Initiation & Planning)** *(Coursera)*
  * **Capacitação em Vue.js e Nuxt: Nível Básico** *(UFPR — 12h)*
  * **R Programming** *(Johns Hopkins University / Coursera)*

---

## 🧰 Competências & Tecnologias

<div align="center">

| Domínio | Tecnologias & Frameworks |
|---|---|
| **Análise de Dados & SQL** | ![SQL](https://img.shields.io/badge/-SQL-CC292B?style=flat-square&logo=mysql&logoColor=white) ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![R](https://img.shields.io/badge/-R-276DC3?style=flat-square&logo=r&logoColor=white) ![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/-NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![Scikit-Learn](https://img.shields.io/badge/-Scikit--Learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white) `SQLite` `PostgreSQL` |
| **Business Intelligence & Visualização** | ![Power BI](https://img.shields.io/badge/-Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![Excel](https://img.shields.io/badge/-Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white) `DAX` `Power Query (M)` `Star Schema` `Storytelling de Dados` |
| **IA & Automação** | ![Google Gemini](https://img.shields.io/badge/-Google%20Gemini%20API-4285F4?style=flat-square&logo=google&logoColor=white) `Ollama (Qwen 2.5)` `Bancos Vetoriais & Embeddings` `NLP` `Web Scraping` `PyScript` |
| **Governança & Processos** | `LGPD (Lei 13.709/2018)` • `DAMA-DMBOK / Data Quality` • `Análise de Conteúdo (Bardin)` • `PMBOK (PMI)` • `Scrum & Kanban` |
| **Desenvolvimento & Ferramental** | ![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/-GitHub-181717?style=flat-square&logo=github&logoColor=white) `uv` ![Poetry](https://img.shields.io/badge/-Poetry-60A5FA?style=flat-square&logo=poetry&logoColor=white) ![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Vue.js](https://img.shields.io/badge/-Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![LaTeX](https://img.shields.io/badge/-LaTeX-008080?style=flat-square&logo=latex&logoColor=white) |

</div>

---

## 📈 Estatísticas do GitHub

<div align="center">
  <img height="160em" src="https://github-readme-stats.vercel.app/api?username=brunomarafiga&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true" alt="Estatísticas do GitHub de Bruno Marafiga" />
  <img height="160em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=brunomarafiga&layout=compact&theme=tokyonight" alt="Linguagens mais utilizadas" />
</div>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=brunomarafiga&theme=tokyonight" alt="GitHub Streak" />
</p>

---

## 📫 Vamos Conversar?

- **LinkedIn:** [linkedin.com/in/bruno-marafiga](https://www.linkedin.com/in/bruno-marafiga)
- **E-mail:** [brunomarafiga@proton.me](mailto:brunomarafiga@proton.me)
- **Portfólio Web:** [brunomarafiga.github.io/portfolio](https://brunomarafiga.github.io/portfolio/)
- **ORCID:** [0009-0002-0806-7771](https://orcid.org/0009-0002-0806-7771)
- **Localização:** Curitiba, Paraná, Brasil 🇧🇷

---

<div align="center">
  <sub>Construído com atenção à precisão, rigor analítico e impacto • 2026</sub>
</div>
