# Matheus Correia de França

### Engenharia de software para operações reais

**Desenvolvedor full stack com foco em backend, integrações e sistemas corporativos.**

Desenvolvi e sustento um ERP usado por equipes de financeiro, RH e operações. Trabalho desde o levantamento das regras até a implantação e a sustentação, com atenção especial ao que acontece quando um dado chega incompleto, uma integração falha ou uma rotina precisa ser executada novamente.

[**Experiência em produção**](#experiência-em-produção) · [**Projetos selecionados**](#projetos-selecionados) · [**Como trabalho**](#como-trabalho) · [**Contato**](#contato)

| Para conhecer meu trabalho | Comece por aqui |
| --- | --- |
| Sistemas corporativos e Laravel | [ERP em produção](#experiência-em-produção) e [Sistema de Distribuição](#sistema-de-distribuição) |
| Full stack e integração com IA | [PulseOps AI](#pulseops-ai) e [VoluntaMais](#voluntamais) |
| Dados, APIs e .NET | [Radar Econômico Brasil](#radar-econômico-brasil), [Catálogo Web e Desktop](#catálogo-web-e-desktop) e [BookShelf](#bookshelf) |

## Experiência em produção

### ERP corporativo

**Meu papel** · Desenvolvi e sustento módulos, integrações, automações e painéis. Meu trabalho inclui entender a necessidade com a área usuária, transformar regras em fluxos do sistema e acompanhar o comportamento em produção.

**O problema** · Para acompanhar o financeiro, era preciso reunir informações de orçamento, pagamentos e recebimentos em fontes diferentes. A área precisava conferir os números e entender de onde vinham as diferenças.

**O que implementei** · Consolidei essas informações no ERP em visões que permitem comparar valores previstos, pagos e em aberto. Organizei filtros e detalhamento perto dos indicadores para facilitar a conferência.

**O que a equipe passou a fazer** · Consultar os dados numa mesma jornada e abrir o detalhe quando um total precisa ser explicado. Se uma integração falha, a equipe pode identificar a execução afetada antes de decidir como reprocessá-la.

> **Decisão técnica** · Registrar o resultado da execução como parte da rotina. Isso dá à equipe um ponto de partida para diagnosticar uma falha e distinguir o que concluiu do que precisa de intervenção.

<details>
<summary><strong>Ver o fluxo de dados e as responsabilidades</strong></summary>

O diagrama representa a jornada financeira em nível conceitual.

~~~mermaid
flowchart LR
    A["Sistemas e planilhas"] --> B["Integração e validação"]
    B --> C["Dados consolidados"]
    B --> D["Registro de execução"]
    C --> E["Indicadores e detalhe"]
    D --> F["Análise e reprocessamento"]
~~~

| Etapa | O que precisa ficar claro para a equipe |
| --- | --- |
| Origem | De onde o dado veio e a qual período pertence. |
| Consolidação | Como os registros passam a compor uma visão financeira comum. |
| Conferência | Quais filtros e detalhes ajudam a verificar um total. |
| Falha de execução | Qual processamento foi afetado e requer análise antes de uma nova tentativa. |

</details>

### Outras frentes do ERP

| Frente | Exemplo de atuação |
| --- | --- |
| Operação e BI | Indicadores de carteira e painéis para acompanhar a operação e investigar desvios. |
| RH e áreas internas | Transformação de regras das áreas em fluxos, cadastros e consultas do ERP. |
| Integrações e automação | Rotinas agendadas, importações e conexão com serviços externos e bases SQL. |
| Sustentação | Diagnóstico de incidentes, análise de falhas e evolução de módulos em uso. |

## Projetos selecionados

Os projetos abaixo oferecem código, documentação e pontos concretos para reproduzir ou avaliar. As capturas vêm dos próprios repositórios públicos.

<table width="100%">
<thead>
<tr>
<th width="50%" align="left"><a href="#pulseops-ai">PulseOps AI</a></th>
<th width="50%" align="left"><a href="#radar-econômico-brasil">Radar Econômico Brasil</a></th>
</tr>
</thead>
<tbody>
<tr>
<td valign="top"><a href="#pulseops-ai"><img width="100%" alt="Painel do PulseOps AI com saúde dos serviços e incidentes" src="https://github.com/matheuscorreiafranca/PulseOps-AI/raw/main/docs/images/dashboard.png"></a></td>
<td valign="top"><a href="#radar-econômico-brasil"><img width="100%" alt="Radar Econômico Brasil com indicadores e séries históricas" src="https://github.com/matheuscorreiafranca/radar-economico-brasil/raw/main/docs/dashboard.png"></a></td>
</tr>
<tr>
<td valign="top">Investigue um incidente, acompanhe as consultas do copiloto e confira as fontes antes de decidir sobre a proposta.</td>
<td valign="top">Explore séries do Banco Central e do IBGE, compare indicadores e consulte a metodologia da previsão.</td>
</tr>
<tr>
<td><strong>React · Fastify · PostgreSQL</strong></td>
<td><strong>Next.js · TypeScript · SQLite</strong></td>
</tr>
</tbody>
</table>

### Sistema de Distribuição

**Estoque, solicitações e aprovações entre unidades · Laravel, PHP, Blade e Redis**

A aplicação organiza um estoque central e o envio de produtos para unidades. A jornada vai do pedido à aprovação ou rejeição, com histórico de remessas e relatórios para acompanhar as movimentações.

**Por onde começar** · Veja a separação entre solicitações, estoque e distribuição no README. O projeto ajuda a avaliar como organizo regras de negócio, persistência relacional e telas administrativas em Laravel.

- [Código e instruções de execução](https://github.com/matheuscorreiafranca/sistema-distribuicao-produtos)

<details>
<summary><strong>O que observar no fluxo Laravel</strong></summary>

| Parte do sistema | Pergunta que o código permite explorar |
| --- | --- |
| Catálogo e unidades | Como representar o produto, o estoque central e os destinos? |
| Solicitações | Como registrar o pedido e distinguir a decisão de quem aprova? |
| Distribuição | Como acompanhar o envio e consultar movimentações anteriores? |
| Relatórios | Como apresentar o histórico de forma filtrável para a operação? |

O README documenta o ambiente local e os comandos de teste. A cobertura descrita para o projeto inclui fluxos de autenticação e perfil.

</details>

### PulseOps AI

**Investigação de incidentes com evidências e aprovação humana · React, TypeScript, Fastify, PostgreSQL e Redis**

O operador abre um incidente e acompanha o copiloto consultando ferramentas registradas e buscando trechos de runbooks. Os eventos chegam por SSE, de modo que a pessoa pode ver o caminho até a conclusão e consultar as fontes citadas. A proposta de remediação exige uma decisão humana.

**Por onde começar** · Use o modo de demonstração com dados sintéticos. Ele permite seguir a jornada de investigação sem configurar uma chave de LLM. Para avaliar a engenharia, compare o executor de ferramentas, o contrato de eventos e a camada de domínio.

- [Código e início rápido](https://github.com/matheuscorreiafranca/PulseOps-AI)
- [Roteiro da demonstração](https://github.com/matheuscorreiafranca/PulseOps-AI/blob/main/DEMO.md)
- [Arquitetura](https://github.com/matheuscorreiafranca/PulseOps-AI/blob/main/ARCHITECTURE.md) · [Desenho da integração com IA](https://github.com/matheuscorreiafranca/PulseOps-AI/blob/main/AI_DESIGN.md)

<details>
<summary><strong>Ver o fluxo de investigação</strong></summary>

~~~mermaid
flowchart TD
    A["Incidente selecionado"] --> B["Consulta a ferramentas registradas"]
    A --> C["Busca em runbooks"]
    B --> D["Análise com fontes"]
    C --> D
    D --> E["Proposta de remediação"]
    E --> F["Decisão humana registrada"]
~~~

- **Validação** · Ferramentas e saídas estruturadas têm contratos explícitos.
- **Transparência** · O operador pode acompanhar eventos e evidências durante a análise.
- **Demonstração reproduzível** · O repositório inclui um provedor determinístico para exercitar a jornada com dados sintéticos.

</details>

### Radar Econômico Brasil

**Indicadores oficiais do Banco Central e do IBGE · Next.js, TypeScript, SQLite e Drizzle**

O projeto coleta, valida e armazena séries oficiais. A interface permite comparar indicadores, consultar recortes regionais e ver a origem dos dados. A previsão do IBC-Br é acompanhada de uma comparação histórica com um modelo de referência.

**Por onde começar** · Abra a metodologia e acompanhe uma série da fonte à API. Observe como a importação incremental, a procedência e o cálculo do indicador ficam ligados.

- [Código e instalação](https://github.com/matheuscorreiafranca/radar-economico-brasil)
- [Fontes de dados](https://github.com/matheuscorreiafranca/radar-economico-brasil/blob/main/docs/data-sources.md) · [Metodologia](https://github.com/matheuscorreiafranca/radar-economico-brasil/blob/main/docs/methodology.md)

<details>
<summary><strong>Ver decisões sobre coleta e análise</strong></summary>

| Decisão | Como aparece no projeto |
| --- | --- |
| Atualizar sem duplicar | Importação incremental com cursores e operações idempotentes. |
| Diferenciar zero de falta de dado | O tratamento da fonte considera observações indisponíveis ou suprimidas. |
| Tornar a análise verificável | Metodologia de indicadores, anomalias, pontuação e previsão documentada. |
| Publicar um contrato de leitura | API REST com especificação OpenAPI e interface de documentação. |

</details>

### VoluntaMais

**Plataforma de oportunidades de voluntariado · Next.js, ASP.NET Core, EF Core e MySQL**

Trabalho de conclusão de curso desenvolvido em equipe no IFSP. Instituições publicam oportunidades, voluntários montam seus perfis e se candidatam, e responsáveis acompanham as inscrições e a participação.

**Por onde começar** · Compare os fluxos do frontend com os DTOs e os endpoints da API. O repositório também apresenta a topologia de execução com Docker Compose e Nginx e as instruções locais.

- [Código, arquitetura e execução local](https://github.com/matheuscorreiafranca/TCC-Voluntariado)

### Catálogo Web e Desktop

**Dois clientes compartilhando uma API · ASP.NET Core, React, WPF e SQLite**

Projeto acadêmico em dupla. O desktop gerencia usuários e a interface web gerencia produtos. Os clientes usam a mesma API, que concentra persistência, autenticação, validações e regras de autoria do cadastro e das alterações.

**Por onde começar** · Compare o desktop e o site consultando a mesma API. Acompanhe o caso em que um usuário altera um produto criado por outro e a autoria da criação é preservada.

- [Código, capturas e execução](https://github.com/matheuscorreiafranca/CBTSWE2_P2)

<details>
<summary><strong>Ver a interface web</strong></summary>

<a href="https://github.com/matheuscorreiafranca/CBTSWE2_P2"><img width="100%" alt="Interface web do Catálogo com lista de produtos" src="https://github.com/matheuscorreiafranca/CBTSWE2_P2/raw/main/docs/images/web-dashboard-final.png"></a>

</details>

### BookShelf

**Biblioteca pessoal com regras de domínio testáveis · ASP.NET Core, EF Core, SQLite e xUnit**

Projeto acadêmico que reúne catálogo, validação de ISBN e acompanhamento de leitura. As regras de ISBN e de projeção de leitura ficam em uma biblioteca de domínio independente da API, da interface e do banco.

**Por onde começar** · Leia os testes de domínio e compare com os testes HTTP. Depois, veja a demonstração navegando pela biblioteca, pelos filtros e pelo cadastro.

- [Código e instruções locais](https://github.com/matheuscorreiafranca/CBTSWE2_TP04)
- [Vídeo demonstrativo](https://github.com/matheuscorreiafranca/CBTSWE2_TP04/blob/main/docs/video/BookShelf-demo.webm)

<details>
<summary><strong>Ver o painel de leitura</strong></summary>

<a href="https://github.com/matheuscorreiafranca/CBTSWE2_TP04"><img width="100%" alt="Painel do BookShelf com coleção e progresso de leitura" src="https://github.com/matheuscorreiafranca/CBTSWE2_TP04/raw/main/docs/images/dashboard.png"></a>

</details>

## Como trabalho

| Competência | Evidência para aprofundar |
| --- | --- |
| Modelar regras e fluxos operacionais | Solicitações, aprovações e estoque no [Sistema de Distribuição](#sistema-de-distribuição). |
| Definir contratos usados por clientes diferentes | API compartilhada pelo site e pelo desktop no [Catálogo](#catálogo-web-e-desktop). |
| Integrar dados com rastreabilidade | Registro de execução no [ERP](#experiência-em-produção) e coleta incremental no [Radar](#radar-econômico-brasil). |
| Separar domínio de infraestrutura | Biblioteca independente e testes no [BookShelf](#bookshelf). |
| Incorporar IA com supervisão | Eventos, fontes e decisão humana no [PulseOps AI](#pulseops-ai). |

**Minha base técnica** · PHP e Laravel, C# e ASP.NET Core, TypeScript e React, SQL Server, MySQL, Redis e Docker.

## Contato

**Formação** · Análise e Desenvolvimento de Sistemas, IFSP Campus Cubatão.

[**Enviar e-mail**](mailto:matheuscorreiadefranca@gmail.com) · [Ver repositórios públicos](https://github.com/matheuscorreiafranca?tab=repositories) · [Voltar ao topo](#matheus-correia-de-frança)

<details>
<summary><strong>English summary</strong></summary>

I'm a full-stack developer focused on backend engineering, integrations, and enterprise systems. I built and maintain a production ERP used by finance, HR, and operations teams. My work spans business rules, APIs, data workflows, automation, and production support.

For a Laravel sample, start with the [Distribution Management System](https://github.com/matheuscorreiafranca/sistema-distribuicao-produtos). [PulseOps AI](https://github.com/matheuscorreiafranca/PulseOps-AI) shows evidence-based incident investigation, while [Radar Econômico Brasil](https://github.com/matheuscorreiafranca/radar-economico-brasil) documents its public data sources and analytics methodology.

</details>
