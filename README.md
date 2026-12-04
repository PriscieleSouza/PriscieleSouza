<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/readme/banner-light.svg">
  <img src="./assets/readme/banner-light.svg" alt="Prisciele Vitoria de Souza — Desenvolvimento de Software e Inteligência Artificial" width="1000">
</picture>

**Estudante de ADS no UNASP · Residente em IA no ELDORADO + PUC-Campinas**

Desenvolvimento de software com IA · Python · Dados · Qualidade de sistemas

[![Portfólio](https://img.shields.io/badge/PORTF%C3%93LIO-344C36?style=for-the-badge&logo=githubpages&logoColor=white)](https://priscielesouza.github.io/PriscieleSouza/)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-344C36?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/prisciele-souza/)
[![Repositórios](https://img.shields.io/badge/REPOSIT%C3%93RIOS-344C36?style=for-the-badge&logo=github&logoColor=white)](https://github.com/PriscieleSouza?tab=repositories)

**Interesse em oportunidades de estágio em Desenvolvimento de Software e IA.**

[Sobre](#sobre-mim) · [Projetos](#projetos-em-destaque) · [Experiência](#experiência) · [Stack](#tecnologias-e-competências) · [Formação](#formação-e-evolução) · [Contato](#contato)

</div>

---

## Sobre mim

Sou estudante de **Análise e Desenvolvimento de Sistemas**, com conclusão prevista para dezembro de 2027, e residente em Inteligência Artificial e Análise de Dados no Instituto de Pesquisas ELDORADO, em parceria com a PUC-Campinas.

Minha experiência em projetos acadêmicos e colaborativos envolve Python, Machine Learning, preparação de dados, busca semântica e avaliação de modelos. Também participo de iniciativas de desenvolvimento front-end e ensino de programação. Busco aprofundar a engenharia de software para transformar esses conhecimentos em aplicações úteis, confiáveis e acessíveis.

Minha trajetória anterior em Segurança do Trabalho contribuiu para uma visão orientada à prevenção de riscos, qualidade e melhoria contínua.

## Projetos em destaque

### 01 · ProfilaxIA — Machine Learning aplicado à verificação de alegações

[![Cartão ilustrativo do ProfilaxIA — recuperação de evidências científicas](./assets/readme/profilaxia.svg)](https://github.com/Eldorado-IA/ProfilaxIA)

**Projeto coletivo · Primeiro desafio da residência em IA · 2026**

- **Problema:** facilitar a consulta a evidências científicas relacionadas a alegações de saúde.
- **Solução:** protótipo de recuperação de artigos e classificação da relação entre alegação e evidência nas classes suporta, refuta e neutro, utilizando o HealthVer como base de treinamento.
- **Minha contribuição:** análise exploratória e preparação de dados, experimentos de classificação e clusterização (incluindo BIRCH), avaliação de modelos e interpretação de resultados.
- **Tecnologias da minha atuação:** Python, Pandas, NumPy, scikit-learn e Machine Learning.

| F1 macro | Acurácia | Pares de validação |
| :---: | :---: | :---: |
| **66,71%** | **69,23%** | **1.797** |

*Resultados da equipe sobre a matriz de validação da entrega, publicados no [repositório do projeto](https://github.com/Eldorado-IA/ProfilaxIA#resultados-do-modelo). Não são métricas individuais, de produção ou de um novo conjunto de teste.*

[**Código e documentação**](https://github.com/Eldorado-IA/ProfilaxIA)

<details>
<summary><strong>Fluxo técnico da solução coletiva</strong></summary>

```mermaid
flowchart TD
    A["Pergunta"] --> B["Construção da alegação"]
    B --> C["Recuperação PubMed / PMC"]
    C --> D["Classificação dos trechos"]
    D --> E["Suporta"]
    D --> F["Refuta"]
    D --> G["Neutro"]
```

Fluxo simplificado: pergunta, alegação, recuperação, classificação e evidências. A solução coletiva também utiliza FastAPI, React, TypeScript, embeddings, Docker, testes de integração e GitHub Actions. Esses componentes pertencem à equipe, não constituem uma alegação de autoria individual. O protótipo tem caráter acadêmico e não fornece orientação médica.

</details>

### 02 · Portfólio profissional — Desenvolvimento web

[![Cartão ilustrativo do portfólio profissional](./assets/readme/portfolio.svg)](https://priscielesouza.github.io/PriscieleSouza/)

**Site pessoal · Publicado no GitHub Pages**

Reúne minha trajetória, formação, experiências e projetos. A implementação utiliza HTML semântico, CSS mobile-first, JavaScript sem dependências, imagens responsivas, recursos de acessibilidade e SEO.

[**Visitar portfólio**](https://priscielesouza.github.io/PriscieleSouza/) · [Código](https://github.com/PriscieleSouza/PriscieleSouza) · [Documentação técnica](./docs/PORTFOLIO.md)

### Laboratório de desenvolvimento

| Projeto | O que pratico |
| :--- | :--- |
| [Previsão de preço de pizza](https://github.com/PriscieleSouza/previsao-preco-pizza-) | Python e fundamentos de previsão |
| [Jogo da Adivinhação](https://github.com/PriscieleSouza/jogo-adivinhacao) | JavaScript, eventos, DOM e validação |
| [Chonos Pomodoro](https://github.com/PriscieleSouza/chonos-pomodoro) | React, TypeScript e Vite · estudo em andamento |

<details>
<summary><strong>Projetos em desenvolvimento</strong></summary>

- **UniGuia AI:** aplicação de organização acadêmica em desenvolvimento, com arquitetura modular em Python; recursos de IA são evoluções planejadas.
- **Dashboard Financeiro:** estudo de Spec-Driven Development (SDD), com especificação, planejamento, tarefas e implementação incremental ainda em andamento.

Os links serão incluídos quando os repositórios estiverem públicos e documentados. Não são apresentados como aplicações finalizadas.

</details>

---

## Experiência

**Instituto de Pesquisas ELDORADO + PUC-Campinas** — Residência em IA e Análise de Dados · desde agosto de 2026

- EDA, pré-processamento, experimentação com modelos supervisionados e não supervisionados e análise de métricas.
- Estudos de busca semântica, embeddings, RAG e avaliação de sistemas de IA.
- Colaboração em projetos acadêmicos e documentação de resultados.

**Projeto Zelo · Associação 99por1** — Voluntariado em front-end e pesquisa em IA

Colaboração em interfaces Flutter/Dart e pesquisa de reconhecimento de fala e acessibilidade digital para pessoas idosas. O reconhecimento de fala é uma frente de pesquisa, não uma funcionalidade apresentada como entregue.

**UNASPython · UNASP** — Monitoria de programação

Apoio ao aprendizado de Python, orientação a objetos e fundamentos de ciência de dados; compartilhamento de conhecimento com a comunidade acadêmica.

## Tecnologias e competências

**Programação e desenvolvimento**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=python,js,ts,html,css,git,github,mysql&amp;theme=dark&amp;perline=4">
  <img src="https://skillicons.dev/icons?i=python,js,ts,html,css,git,github,mysql&amp;theme=light&amp;perline=4" alt="Python, JavaScript, TypeScript, HTML, CSS, Git, GitHub e MySQL" width="208">
</picture>

Python · SQL · Git/GitHub · HTML · CSS · JavaScript · TypeScript e MySQL (formação e prática)

**IA e dados**

![Pandas](https://img.shields.io/badge/Pandas-344C36?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-344C36?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-344C36?style=flat-square&logo=scikitlearn&logoColor=white)

Pandas · NumPy · scikit-learn · Machine Learning · EDA · busca semântica · embeddings · estudos de RAG e IA generativa

**Competências complementares**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=react,flutter,dart,vscode&amp;theme=dark">
  <img src="https://skillicons.dev/icons?i=react,flutter,dart,vscode&amp;theme=light" alt="React, Flutter, Dart e Visual Studio Code" width="208">
</picture>

React e TypeScript (estudos) · Flutter e Dart (voluntariado) · Power BI · fundamentos de Databricks

| Área | Aplicação ou conhecimento em formação |
| :--- | :--- |
| Software | Lógica, POO, Git, documentação e estudos de SDD |
| IA aplicada | Classificação, clusterização, recuperação semântica e avaliação |
| Dados | EDA, SQL, preparação e qualidade de dados |
| Qualidade | Métricas, validação de resultados e análise de falhas |
| Segurança | OWASP, análise de riscos e fundamentos de desenvolvimento seguro |

## Aprendizado contínuo

Meu foco é aprofundar a construção de aplicações completas e integrar IA de forma responsável, com atenção a requisitos, testes e documentação.

<details>
<summary><strong>Fluxo de engenharia que estou consolidando</strong></summary>

```mermaid
flowchart TD
    A["Problema e requisitos"] --> B["Especificação e planejamento"]
    B --> C["Preparação de dados, quando necessária"]
    B --> D["Desenvolvimento de software"]
    C --> E["Integração"]
    D --> E
    E --> F["Testes e avaliação"]
    F --> G["Documentação e entrega"]
    F -.-> B
```

Fluxo conceitual de aprendizagem: requisitos, planejamento, desenvolvimento, integração, validação e melhoria contínua. Não representa experiência consolidada em todas as etapas.

</details>

| Frente | Próximos passos |
| :--- | :--- |
| Back-end | APIs REST com Python e FastAPI |
| Qualidade | pytest, testes automatizados e revisão de código |
| IA aplicada | RAG, sistemas multiagentes e avaliação de respostas |
| Engenharia | SDD e critérios de aceitação |
| Entrega | Docker, GitHub Actions, CI/CD e deploy |

## Formação e evolução

- **UNASP:** ADS · fevereiro de 2025 a dezembro de 2027 (previsão).
- **Pacific:** participação em formação de segurança da informação, junho a novembro de 2026; atividades educacionais autorizadas, avaliação de riscos e documentação técnica, sem alegação de certificação final.
- **IBM SkillsBuild:** IA Generativa para Desenvolvimento de Software (curso).
- **Databricks:** Fundamentos e Governança de Dados (cursos).
- **Voxy:** inglês intermediário.

<details>
<summary><strong>Minha linha do tempo</strong></summary>

| Período | Marco |
| :--- | :--- |
| 2025 | Início de ADS |
| 1º semestre de 2026 | Estudos de programação, dados e Machine Learning |
| Junho de 2026 | Formação complementar em segurança |
| Agosto de 2026 | Início da residência em IA |
| 2º semestre de 2026 | Voluntariado no Zelo e pesquisa de acessibilidade |
| Dezembro de 2026 | Aprofundamento em avaliação de IA e SDD |

</details>

---

## Contato

<div align="center">

[**LinkedIn**](https://www.linkedin.com/in/prisciele-souza/) · [**Portfólio**](https://priscielesouza.github.io/PriscieleSouza/) · [**Repositórios públicos**](https://github.com/PriscieleSouza?tab=repositories)

![Aprender, construir, avaliar](./assets/readme/footer.svg)

</div>
