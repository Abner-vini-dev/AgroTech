# FreshSense

**Monitoramento, gestão e rastreabilidade na cadeia fria de alimentos.**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

Projeto acadêmico desenvolvido para o PBL Agrotech 2026 da FIAP, relacionado ao Objetivo de Desenvolvimento Sustentável 2 (ODS 2).

[**Demonstração online**](https://freshsense-fase-07.vercel.app/) | [**Vídeo pitch**](https://youtu.be/7GxuasRQXl0)

## Sobre o projeto

A perda de alimentos durante o armazenamento e o transporte representa um desafio para a cadeia de distribuição, especialmente quando produtos perecíveis são expostos a condições ambientais inadequadas.

A FreshSense propõe uma plataforma de monitoramento e gestão operacional que centraliza informações sobre os lotes, auxilia na identificação de riscos e permite acompanhar decisões de resgate, destinação e recolhimento.

## Principais funcionalidades

### Monitoramento operacional

- Dashboard com indicadores e telemetria simulada.
- Acompanhamento de temperatura, umidade e condições dos lotes.
- Central de alertas e incidentes.
- Monitoramento de ativos, sensores e rotas refrigeradas.
- Controle da frequência de atualização dos dados.

### Gestão de lotes

- Cadastro, edição, consulta e exclusão de lotes.
- Validação de dados e controle de registros duplicados.
- Classificação de risco e status operacional.
- Busca inteligente e filtros combináveis.
- Controle do saldo disponível para operações.

### Simulador de risco

- Análise de exposição, impacto e incerteza.
- Matriz de risco 5 × 5.
- Comparação de cenários e medidas de controle.
- Histórico das análises realizadas durante a sessão.

### Resgate de carga

- Estimativa do orçamento térmico.
- Comparação de cenários de contenção.
- Registro e aplicação das decisões ao lote.
- Histórico operacional e reconstrução da jornada da carga.

### Destinação inteligente

- Planejamento de doações, vendas prioritárias, descontos e transferências.
- Validação das quantidades disponíveis.
- Reserva de volumes comprometidos.
- Acompanhamento das etapas de aprovação, transporte e conclusão.
- Registro das quantidades efetivamente destinadas.

### Recolhimento e bloqueio

- Bloqueio preventivo de lotes.
- Registro de incidentes e operações afetadas.
- Acompanhamento das tarefas de contenção.
- Histórico das ações realizadas.

### Passaporte digital

- Identificação individual dos lotes.
- Geração de QR Code compartilhável.
- Consulta às condições ambientais e à jornada logística.
- Consolidação das evidências operacionais.
- Rastreabilidade das decisões de resgate e destinação.

### Resultados

- Indicadores de destinações concluídas, pendentes e canceladas.
- Volumes destinados por modalidade e unidade de medida.
- Filtros por período e tipo de operação.
- Identificação de lotes que precisam de atenção.
- Integração com os dados dos demais módulos.

### Experiência do usuário

- Interface responsiva.
- Tema claro e escuro.
- Navegação por teclado e recursos de acessibilidade.
- Internacionalização em português, inglês e espanhol.
- Busca global.
- Assistente contextual baseado em regras locais.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
| --- | --- |
| React 19 | Componentização e construção da SPA |
| JavaScript | Regras de negócio e funcionalidades |
| HTML5 e CSS3 | Estrutura, estilização e responsividade |
| Context API e Hooks | Gerenciamento de estado |
| LocalStorage | Persistência local e recuperação de dados |
| QRCode | Geração de códigos QR |
| Vite | Ambiente de desenvolvimento e build |
| Node.js Test Runner | Testes unitários |
| Vitest | Testes de interface |
| Testing Library e jsdom | Validação de componentes |
| ESLint e Prettier | Qualidade e padronização do código |
| Git e GitHub | Versionamento e colaboração |
| Vercel | Publicação da aplicação |

## Arquitetura e estrutura

A aplicação utiliza uma arquitetura baseada em componentes React, separando interfaces, estado compartilhado, regras de negócio e persistência.

```text
.
├── docs/
├── public/
├── src/
│   ├── componentes/
│   ├── contextos/
│   ├── dados/
│   ├── estilos/
│   ├── hooks/
│   ├── paginas/
│   ├── servicos/
│   ├── test/
│   ├── traducoes/
│   ├── utilitarios/
│   ├── App.jsx
│   ├── main.jsx
│   └── routes.jsx
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── vitest.config.js
├── eslint.config.js
├── vercel.json
└── README.md
```

Os módulos são organizados por funcionalidade. As regras de negócio ficam separadas dos componentes de interface, permitindo testar cálculos, validações e transições de estado independentemente da apresentação.

O carregamento das páginas utiliza React.lazy e Suspense. A navegação interna é realizada por um hook próprio baseado na History API.

### Gerenciamento de estado

```text
I18nProvider
└── LotesProvider
    └── DestinationsProvider
        └── RescueOperationsProvider
            └── OperationsProvider
                └── App
```

Os contextos compartilham informações entre os módulos, mantendo os registros operacionais integrados.

## Rotas da aplicação

| Rota | Página |
| --- | --- |
| `/` | Início |
| `/problema` | Problema |
| `/solucao` | Solução |
| `/fase5` | Monitoramento |
| `/gestao-lotes` | Gestão de lotes |
| `/buscar-lotes` | Busca de lotes |
| `/simulador` | Simulador de risco |
| `/resgate-carga` | Resgate de carga |
| `/destinacao` | Destinação inteligente |
| `/recolhimento` | Recolhimentos |
| `/passaporte-lote` | Passaporte digital |
| `/resultados` | Resultados |
| `/publico-alvo` | Usuários |
| `/contato` | Fale Conosco |

## Executar localmente

### Pré-requisitos

- Node.js 20.19 ou superior dentro da versão 20, ou Node.js 22.12 ou superior.
- npm.
- Git.

Clone o repositório:

```bash
git clone https://github.com/Abner-vini-dev/AgroTech.git
cd AgroTech
```

Instale as dependências:

```bash
npm ci
```

Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

Acesse o endereço informado pelo Vite no terminal, normalmente `http://localhost:5173`.

### Build de produção

```bash
npm run build
npm run preview
```

## Testes e qualidade

A aplicação possui testes automatizados para validar regras de negócio, persistência, componentes e fluxos operacionais.

| Verificação | Resultado da última validação |
| --- | --- |
| Testes unitários | 57 aprovados |
| Testes de interface | 27 aprovados |
| ESLint | Sem erros ou avisos |
| Build de produção | Aprovado |
| npm audit | 0 vulnerabilidades detectadas |

Última validação: 29/11/2026.

### Comandos disponíveis

```bash
npm test
npm run test:unit
npm run test:ui
npm run lint
npm run format:check
npm run build
npm audit
```

## Acessibilidade

- Navegação por teclado.
- Gerenciamento de foco em diálogos.
- Associação entre campos e mensagens de validação.
- Elementos semânticos e atributos ARIA.
- Alternativas textuais para indicadores visuais.
- Suporte à preferência por movimento reduzido.

Esses recursos auxiliam a navegação assistiva, sem representar uma certificação formal de conformidade com WCAG.

## Documentação complementar

A documentação das etapas anteriores foi preservada para registrar a evolução do projeto.

- [Arquitetura — Fase 6](docs/ARCHITECTURE.md)
- [Documentação — Fase 6](docs/documentacao-fase6.md)
- [Diagrama de classes — Fase 6](docs/diagrama-classes-fase6.png)
- [Código-fonte do diagrama UML](docs/diagrama-classes-fase6.puml)

## Limitações do ambiente demonstrativo

- As informações de telemetria e os eventos operacionais são simulados.
- Não existe integração com sensores físicos.
- Os dados são armazenados localmente no navegador.
- Não há backend, autenticação ou sincronização entre usuários.
- O assistente contextual utiliza regras locais, sem integração com modelos externos.
- Os indicadores não representam comprovação de desperdício efetivamente evitado.
- Decisões sanitárias e logísticas reais exigem avaliação técnica qualificada.

## Equipe de desenvolvimento

- Renato Bryan Severiano Reis Oliveira
- Abner Vinícius Ferreira Botura
- [Vinicius Martins Dalpissol](https://github.com/VinasDpz)

---

Projeto acadêmico — Engenharia de Software | FIAP | Agrotech 2026
