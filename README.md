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

![Interesse em oportunidades de estágio em Desenvolvimento de Software e IA](https://img.shields.io/badge/ABERTA_A_EST%C3%81GIO-Software_%26_IA-A4C3A2?style=flat-square&labelColor=182A21)

</div>

## Sobre mim

Sou estudante de **Análise e Desenvolvimento de Sistemas**, com conclusão prevista para dezembro de 2027, e residente em Inteligência Artificial e Análise de Dados no Instituto de Pesquisas ELDORADO, em parceria com a PUC-Campinas.

Minha experiência em projetos acadêmicos e colaborativos envolve Python, Machine Learning, preparação de dados, busca semântica e avaliação de modelos. Também participo de iniciativas de desenvolvimento front-end e ensino de programação. Busco aprofundar a engenharia de software para transformar esses conhecimentos em aplicações úteis, confiáveis e acessíveis.

Minha trajetória anterior em Segurança do Trabalho contribuiu para uma visão orientada à prevenção de riscos, qualidade e melhoria contínua.

## Projetos em destaque

### 01 · ProfilaxIA — Machine Learning aplicado à verificação de alegações

<a href="https://github.com/Eldorado-IA/ProfilaxIA">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/profilaxia.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/profilaxia-light.svg">
    <img src="./assets/readme/profilaxia-light.svg" alt="Cartão ilustrativo do ProfilaxIA — recuperação de evidências científicas" width="1000">
  </picture>
</a>

**Projeto coletivo · Primeiro desafio da residência em IA · 2026**

- **Problema:** facilitar a consulta a evidências científicas relacionadas a alegações de saúde.
- **Solução:** protótipo de recuperação de artigos e classificação da relação entre alegação e evidência nas classes suporta, refuta e neutro, utilizando o HealthVer como base de treinamento.
- **Minha contribuição:** análise exploratória e preparação de dados, experimentos de classificação e clusterização (incluindo BIRCH), avaliação de modelos e interpretação de resultados.
- **Tecnologias da minha atuação:** Python, Pandas, NumPy, scikit-learn e Machine Learning.

| F1 macro | Acurácia | Pares de validação |
| :---: | :---: | :---: |
| **66,71%** | **69,23%** | **1.797** |

[![Código e documentação](https://img.shields.io/badge/C%C3%B3digo_e_documenta%C3%A7%C3%A3o-344C36?style=flat-square&logo=github&logoColor=white)](https://github.com/Eldorado-IA/ProfilaxIA)

<details>
<summary><strong>Fluxo técnico da solução coletiva</strong></summary>
<br>

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#344C36', 'primaryTextColor': '#F2F5EF', 'primaryBorderColor': '#A4C3A2', 'lineColor': '#789779', 'fontFamily': 'Segoe UI, Helvetica, Arial, sans-serif'}}}%%
flowchart TD
    A["Pergunta"] --> B["Construção da alegação"]
    B --> C["Recuperação PubMed / PMC"]
    C --> D["Classificação dos trechos"]
    D --> E["Suporta"]
    D --> F["Refuta"]
    D --> G["Neutro"]
    classDef resultado fill:#DCE8DA,stroke:#536D53,color:#182A21
    class E,F,G resultado
```

</details>

### 02 · Portfólio profissional — Desenvolvimento web

<a href="https://priscielesouza.github.io/PriscieleSouza/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/portfolio.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/readme/portfolio-light.svg">
    <img src="./assets/readme/portfolio-light.svg" alt="Cartão ilustrativo do portfólio profissional" width="1000">
  </picture>
</a>

**Site pessoal · Publicado no GitHub Pages**

Reúne minha trajetória, formação, experiências e projetos. A implementação utiliza HTML semântico, CSS mobile-first, JavaScript sem dependências, imagens responsivas, recursos de acessibilidade e SEO.

[![Visitar portfólio](https://img.shields.io/badge/Visitar_portf%C3%B3lio-344C36?style=flat-square&logo=githubpages&logoColor=white)](https://priscielesouza.github.io/PriscieleSouza/)
[![Código](https://img.shields.io/badge/C%C3%B3digo-344C36?style=flat-square&logo=github&logoColor=white)](https://github.com/PriscieleSouza/PriscieleSouza)
[![Documentação técnica](https://img.shields.io/badge/Documenta%C3%A7%C3%A3o_t%C3%A9cnica-344C36?style=flat-square&logo=markdown&logoColor=white)](./docs/PORTFOLIO.md)

### Laboratório de desenvolvimento

| Projeto | O que pratico |
| :--- | :--- |
| [Previsão de preço de pizza](https://github.com/PriscieleSouza/previsao-preco-pizza-) | Python e fundamentos de previsão |
| [Jogo da Adivinhação](https://github.com/PriscieleSouza/jogo-adivinhacao) | JavaScript, eventos, DOM e validação |
| [Chonos Pomodoro](https://github.com/PriscieleSouza/chonos-pomodoro) | React, TypeScript e Vite · estudo em andamento |

<details>
<summary><strong>Projetos em desenvolvimento</strong></summary>
<br>

- **UniGuia AI:** aplicação de organização acadêmica em desenvolvimento, com arquitetura modular em Python; recursos de IA são evoluções planejadas.
- **Dashboard Financeiro:** estudo de Spec-Driven Development (SDD), com especificação, planejamento, tarefas e implementação incremental ainda em andamento.

</details>

## Experiência

### Instituto de Pesquisas ELDORADO + PUC-Campinas

**Residência em IA e Análise de Dados** · desde agosto de 2026

- EDA, pré-processamento, experimentação com modelos supervisionados e não supervisionados e análise de métricas.
- Estudos de busca semântica, embeddings, RAG e avaliação de sistemas de IA.
- Colaboração em projetos acadêmicos e documentação de resultados.

### Projeto Zelo · Associação 99por1

**Voluntariado em front-end e pesquisa em IA**

Colaboração em interfaces Flutter/Dart e pesquisa de reconhecimento de fala e acessibilidade digital para pessoas idosas.

### UNASPython · UNASP

**Monitoria de programação**

Apoio ao aprendizado de Python, orientação a objetos e fundamentos de ciência de dados; compartilhamento de conhecimento com a comunidade acadêmica.

## Tecnologias e competências

### Programação e desenvolvimento

<table>
  <tr>
    <td align="center" width="76"><img src="https://skillicons.dev/icons?i=python&theme=dark" width="44" alt="Python"/><br><sub>Python</sub></td>
    <td align="center" width="76"><img src="https://skillicons.dev/icons?i=js&theme=dark" width="44" alt="JavaScript"/><br><sub>JavaScript</sub></td>
    <td align="center" width="76"><img src="https://skillicons.dev/icons?i=ts&theme=dark" width="44" alt="TypeScript"/><br><sub>TypeScript</sub></td>
    <td align="center" width="76"><img src="https://skillicons.dev/icons?i=html&theme=dark" width="44" alt="HTML5"/><br><sub>HTML5</sub></td>
    <td align="center" width="76"><img src="https://skillicons.dev/icons?i=css&theme=dark" width="44" alt="CSS3"/><br><sub>CSS3</sub></td>
    <td align="center" width="76"><img src="https://skillicons.dev/icons?i=git&theme=dark" width="44" alt="Git"/><br><sub>Git</sub></td>
    <td align="center" width="76"><img src="https://skillicons.dev/icons?i=github&theme=dark" width="44" alt="GitHub"/><br><sub>GitHub</sub></td>
    <td align="center" width="76"><img src="https://skillicons.dev/icons?i=mysql&theme=dark" width="44" alt="MySQL"/><br><sub>MySQL</sub></td>
  </tr>
</table>

Python · SQL · Versionamento · Desenvolvimento web

---

### Inteligência artificial e dados

<table>
  <tr>
    <td align="center" width="76"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" width="44" alt="Pandas"/><br><sub>Pandas</sub></td>
    <td align="center" width="76"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" width="44" alt="NumPy"/><br><sub>NumPy</sub></td>
    <td align="center" width="76"><img src="https://skillicons.dev/icons?i=sklearn&theme=dark" width="44" alt="Scikit-learn"/><br><sub>Scikit-learn</sub></td>
    <td align="center" width="76"><img src="https://cdn.simpleicons.org/databricks/FF3621" width="44" alt="Databricks"/><br><sub>Databricks</sub></td>
    <td align="center" width="76"><img src="https://img.icons8.com/color/96/power-bi.png" width="44" alt="Power BI"/><br><sub>Power BI</sub></td>
  </tr>
</table>

![Machine Learning](https://img.shields.io/badge/Machine_Learning-344C36?style=flat-square)
![EDA](https://img.shields.io/badge/EDA-344C36?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-344C36?style=flat-square)
![Embeddings](https://img.shields.io/badge/Embeddings-344C36?style=flat-square)
![Generative AI](https://img.shields.io/badge/Generative_AI-344C36?style=flat-square)
![AI Evaluation](https://img.shields.io/badge/AI_Evaluation-344C36?style=flat-square)

---

### Desenvolvimento web e mobile

<table>
  <tr>
    <td align="center" width="76"><img src="https://skillicons.dev/icons?i=react&theme=dark" width="44" alt="React"/><br><sub>React</sub></td>
    <td align="center" width="76"><img src="https://skillicons.dev/icons?i=flutter&theme=dark" width="44" alt="Flutter"/><br><sub>Flutter</sub></td>
    <td align="center" width="76"><img src="https://skillicons.dev/icons?i=dart&theme=dark" width="44" alt="Dart"/><br><sub>Dart</sub></td>
    <td align="center" width="76"><img src="https://skillicons.dev/icons?i=vscode&theme=dark" width="44" alt="VS Code"/><br><sub>VS Code</sub></td>
  </tr>
</table>

React e TypeScript — estudos · Flutter e Dart — voluntariado

---

### Aplicação por área

| Área | Aplicação ou conhecimento em formação |
| :--- | :--- |
| Software | Lógica, POO, Git, documentação e estudos de SDD |
| IA aplicada | Classificação, clusterização, recuperação semântica e avaliação |
| Dados | EDA, SQL, preparação e qualidade de dados |
| Qualidade | Métricas, validação de resultados e análise de falhas |
| Segurança | OWASP, análise de riscos e fundamentos de desenvolvimento seguro |

## Aprendizado contínuo

Meu foco é aprofundar a construção de aplicações completas e integrar IA de forma responsável, com atenção a requisitos, testes e documentação.

| Frente | Próximos passos |
| :--- | :--- |
| Back-end | APIs REST com Python e FastAPI |
| Qualidade | pytest, testes automatizados e revisão de código |
| IA aplicada | RAG, sistemas multiagentes e avaliação de respostas |
| Engenharia | SDD e critérios de aceitação |
| Entrega | Docker, GitHub Actions, CI/CD e deploy |

<details>
<summary><strong>Fluxo de engenharia que estou consolidando</strong></summary>
<br>

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#344C36', 'primaryTextColor': '#F2F5EF', 'primaryBorderColor': '#A4C3A2', 'lineColor': '#789779', 'fontFamily': 'Segoe UI, Helvetica, Arial, sans-serif'}}}%%
flowchart TD
    A["Problema e requisitos"] --> B["Especificação e planejamento"]
    B --> C["Preparação de dados, quando necessária"]
    B --> D["Desenvolvimento de software"]
    C --> E["Integração"]
    D --> E
    E --> F["Testes e avaliação"]
    F --> G["Documentação e entrega"]
    F -.-> B
    classDef entrega fill:#DCE8DA,stroke:#536D53,color:#182A21
    class G entrega
```

</details>

## Formação e evolução

| Instituição | Formação | Período |
| :--- | :--- | :--- |
| **UNASP** | Análise e Desenvolvimento de Sistemas | fev/2025 – dez/2027 (previsão) |
| **Pacific** | Formação em segurança da informação¹ | jun – nov/2026 |
| **IBM SkillsBuild** | IA Generativa para Desenvolvimento de Software (curso) | — |
| **Databricks** | Fundamentos e Governança de Dados (cursos) | — |
| **Voxy** | Inglês intermediário | — |

<details>
<summary><strong>Minha linha do tempo</strong></summary>
<br>

| Período | Marco |
| :--- | :--- |
| 2025 | Início de ADS |
| 1º semestre de 2026 | Estudos de programação, dados e Machine Learning |
| Junho de 2026 | Formação complementar em segurança |
| Agosto de 2026 | Início da residência em IA |
| 2º semestre de 2026 | Voluntariado no Zelo e pesquisa de acessibilidade |
| Dezembro de 2026 | Aprofundamento em avaliação de IA e SDD |

</details>

## Contato

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-344C36?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/prisciele-souza/)
[![Portfólio](https://img.shields.io/badge/PORTF%C3%93LIO-344C36?style=for-the-badge&logo=githubpages&logoColor=white)](https://priscielesouza.github.io/PriscieleSouza/)
[![Repositórios públicos](https://img.shields.io/badge/REPOSIT%C3%93RIOS-344C36?style=for-the-badge&logo=github&logoColor=white)](https://github.com/PriscieleSouza?tab=repositories)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/readme/footer.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/readme/footer-light.svg">
  <img src="./assets/readme/footer-light.svg" alt="Aprender, construir, avaliar" width="1000">
</picture>

</div>
