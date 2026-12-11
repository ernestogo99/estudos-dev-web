# OpenSpec

![OpenSpec](https://img.shields.io/badge/OpenSpec-Spec--Driven%20Development-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Open%20Source-success)

## 📚 Sumário

1. [Introdução](#-introdução)
2. [O que é Spec-Driven Development?](#-o-que-é-spec-driven-development)
3. [Qual problema o OpenSpec resolve?](#-qual-problema-o-openspec-resolve)
4. [Principais conceitos](#-principais-conceitos)
5. [Como funciona](#-como-funciona)
6. [Instalação e configuração](#-instalação-e-configuração)
7. [Estrutura de pastas](#-estrutura-de-pastas)
8. [Fluxo de utilização](#-fluxo-de-utilização)
9. [Principais comandos](#-principais-comandos)
10. [Utilizando documentação existente](#-utilizando-documentação-existente)
11. [Integração com Git e GitHub](#-integração-com-git-e-github)
12. [Boas práticas](#-boas-práticas)
13. [Perguntas frequentes](#-perguntas-frequentes)
14. [Referências](#-referências)

---

## 📖 Introdução

O **OpenSpec** é uma ferramenta open source voltada para o desenvolvimento de software orientado a especificações (_Spec-Driven Development_).

Seu objetivo é melhorar a interação entre desenvolvedores e ferramentas de inteligência artificial, estabelecendo uma etapa de planejamento e especificação antes da implementação do código.

Em vez de simplesmente solicitar que uma IA desenvolva determinada funcionalidade, o OpenSpec permite estruturar previamente:

- Objetivos e escopo da funcionalidade.
- Requisitos e comportamentos esperados.
- Decisões técnicas e arquiteturais.
- Tarefas necessárias para implementação.
- Critérios para verificar se o desenvolvimento foi realizado corretamente.

Dessa maneira, a IA utiliza documentos estruturados como referência durante o desenvolvimento, reduzindo ambiguidades e decisões tomadas sem conhecimento suficiente do projeto.

O OpenSpec funciona integrado a diferentes assistentes de programação, como Codex, Claude Code, Cursor e GitHub Copilot.

**Site oficial:** https://openspec.dev/

**Repositório:** https://github.com/Fission-AI/OpenSpec

## 🧠 O que é Spec-Driven Development?

_Spec-Driven Development (SDD)_ é uma abordagem de desenvolvimento de software na qual as especificações possuem um papel central durante a implementação.

No desenvolvimento tradicional assistido por IA, o desenvolvedor pode simplesmente fornecer uma instrução e solicitar a implementação.

No SDD, existe uma etapa intermediária na qual os requisitos são organizados em especificações que orientam o desenvolvimento.

**Desenvolvimento tradicional:**

```text
Requisito
    |
    v
Solicitação para a IA
    |
    v
Implementação
    |
    v
Testes
```

**Desenvolvimento orientado a especificações:**

```text
Requisitos
    |
    v
Especificações
    |
    v
Planejamento técnico
    |
    v
Implementação
    |
    v
Verificação
    |
    v
Atualização das especificações
```

A principal diferença é que a implementação passa a ser orientada por um conjunto de especificações documentadas, em vez de depender exclusivamente das instruções fornecidas durante uma conversa.

## ⚙️ Qual problema o OpenSpec resolve?

Ao utilizar ferramentas de IA para desenvolver software, alguns problemas podem surgir:

- **Ambiguidade:** requisitos pouco detalhados podem gerar implementações diferentes do esperado.
- **Inconsistência:** a IA pode utilizar padrões diferentes dos já existentes no projeto.
- **Falta de planejamento:** funcionalidades podem ser implementadas sem uma análise prévia das alterações necessárias.
- **Perda de contexto:** informações importantes podem ficar espalhadas em diferentes conversas.
- **Documentação desatualizada:** alterações no código podem não ser acompanhadas pelas respectivas especificações.

O OpenSpec ajuda a organizar esse processo, criando uma referência documentada para orientar o desenvolvedor e o agente de IA.

## 🧩 Principais conceitos

### 1. Specifications (Especificações)

Representam o comportamento esperado do sistema.

Descrevem o que determinada funcionalidade deve fazer, incluindo regras de negócio, cenários e requisitos.

Exemplo:

```text
Sistema de usuários:

- Deve permitir cadastrar usuários.
- Não deve permitir e-mails duplicados.
- Deve validar os dados informados.
- Deve permitir consultar usuários cadastrados.
```

As especificações permanentes ficam no diretório `openspec/specs/`.

### 2. Changes (Alterações)

Representam mudanças que estão sendo planejadas ou implementadas no projeto.

Cada alteração possui um diretório próprio, contendo os documentos necessários para orientar sua implementação.

Exemplo:

```text
openspec/changes/user-registration/
```

Nesse diretório ficam a proposta, o planejamento técnico, as tarefas e as especificações relacionadas à mudança.

### 3. Proposal (Proposta)

Documento que apresenta a mudança que será realizada.

Geralmente contém:

- Objetivo da alteração.
- Problema que será resolvido.
- Escopo da funcionalidade.
- Impactos esperados.

### 4. Design (Projeto técnico)

Documento responsável por apresentar as decisões técnicas utilizadas na implementação.

Pode descrever:

- Arquitetura e componentes envolvidos.
- Estrutura de classes.
- Endpoints e integrações.
- Tecnologias utilizadas.
- Decisões de implementação.

### 5. Tasks (Tarefas)

Divide a implementação em atividades menores e organizadas.

Exemplo:

```markdown
- [ ] Criar entidade User.
- [ ] Implementar UserRepository.
- [ ] Implementar UserService.
- [ ] Criar UserController.
- [ ] Implementar validações.
- [ ] Criar testes unitários.
```

### 6. Archive (Arquivamento)

Após a conclusão de uma alteração, o OpenSpec permite arquivá-la.

Nesse processo, as mudanças nas especificações são sincronizadas com as especificações permanentes do projeto, e a alteração concluída é movida para o diretório de arquivo.

---

## 🔄 Como funciona?

O OpenSpec organiza o desenvolvimento em um fluxo de trabalho com etapas específicas.

### 1. Explore — Exploração

Utilizada quando ainda existem dúvidas sobre como desenvolver determinada funcionalidade.

A IA analisa o contexto do projeto e ajuda a explorar possibilidades, identificar problemas e avaliar alternativas.

### 2. Propose — Proposta

Cria uma proposta estruturada para a alteração.

A IA organiza as informações necessárias, podendo gerar:

- `proposal.md`
- `design.md`
- `tasks.md`
- Especificações relacionadas à mudança.

### 3. Apply — Implementação

Após revisar e aprovar o planejamento, o desenvolvedor solicita que a IA implemente as tarefas definidas.

A implementação deve seguir as especificações e decisões técnicas documentadas.

### 4. Sync — Sincronização

Atualiza as especificações permanentes do projeto com as mudanças propostas.

Isso permite manter a documentação atualizada conforme as funcionalidades evoluem.

### 5. Archive — Arquivamento

Arquiva a alteração concluída, mantendo o histórico do desenvolvimento.

**Fluxo principal:**

```text
Explore (opcional)
       |
       v
    Propose
       |
       v
     Apply
       |
       v
      Sync
       |
       v
    Archive
```

A etapa de exploração é opcional. Quando os requisitos já estão bem definidos, é possível iniciar diretamente pela proposta.

---

## 💻 Instalação e configuração

O OpenSpec pode ser instalado utilizando o Node.js e o npm.

### 1. Pré-requisitos

- Node.js instalado.
- npm disponível no terminal.
- Um projeto de software.
- Um assistente de programação compatível com OpenSpec.

### 2. Instalação

Execute o comando:

```bash
npm install -g @fission-ai/openspec@latest
```

Verifique a instalação:

```bash
openspec --version
```

### 3. Inicialização do projeto

Acesse o diretório raiz do projeto:

```bash
cd meu-projeto
```

Inicialize o OpenSpec:

```bash
openspec init
```

Durante a inicialização, será possível selecionar as ferramentas de IA utilizadas.

O OpenSpec criará seu diretório de configuração e instalará os fluxos de trabalho necessários para integrar a ferramenta ao assistente selecionado.

**Observação:** por padrão, as instruções de trabalho podem ser instaladas globalmente na máquina. Também é possível mantê-las dentro do próprio repositório:

```bash
openspec init --scope project
```

Essa opção é interessante quando se deseja compartilhar as instruções de integração com toda a equipe.

---

## 📁 Estrutura de pastas

Após inicializar o OpenSpec, a estrutura básica será semelhante a:

```text
meu-projeto/
│
├── backend/
├── frontend/
│
├── openspec/
│   ├── config.yaml
│   │
│   ├── specs/
│   │   ├── authentication/
│   │   │   └── spec.md
│   │   │
│   │   └── users/
│   │       └── spec.md
│   │
│   └── changes/
│       ├── archive/
│       │
│       └── user-registration/
│           ├── proposal.md
│           ├── design.md
│           ├── tasks.md
│           │
│           └── specs/
│               └── users/
│                   └── spec.md
│
├── .gitignore
└── README.md
```

**Responsabilidade dos principais diretórios:**

| Diretório/arquivo  | Responsabilidade                                     |
| ------------------ | ---------------------------------------------------- |
| `config.yaml`      | Configurações e contexto geral do projeto para a IA. |
| `specs/`           | Especificações permanentes do sistema.               |
| `changes/`         | Alterações em planejamento ou implementação.         |
| `changes/archive/` | Alterações concluídas e arquivadas.                  |
| `proposal.md`      | Objetivo e escopo da mudança.                        |
| `design.md`        | Decisões técnicas e arquiteturais.                   |
| `tasks.md`         | Lista de tarefas de implementação.                   |

**Importante:** a estrutura apresentada é ilustrativa. Os diretórios e documentos criados dependem das especificações e alterações existentes no projeto.

---

## 🚀 Fluxo de utilização

Vamos considerar um exemplo prático: desenvolver uma funcionalidade de cadastro de usuários em uma aplicação Spring Boot.

### 1. Explorar a funcionalidade

No assistente de IA, execute:

```text
/opsx:explore
```

Descreva a funcionalidade que deseja desenvolver e peça para analisar o contexto do projeto.

Exemplo de solicitação:

```text
Quero desenvolver uma funcionalidade de cadastro
de usuários.

Analise a estrutura atual do projeto, identifique
os componentes envolvidos e apresente possíveis
abordagens para implementar essa funcionalidade.

Não implemente nenhum código ainda.
```

### 2. Criar a proposta

Execute:

```text
/opsx:propose cadastro-de-usuarios
```

A IA irá elaborar a proposta e os artefatos necessários.

Exemplo de resultado:

```text
changes/
└── cadastro-de-usuarios/
    ├── proposal.md
    ├── design.md
    ├── tasks.md
    └── specs/
        └── users/
            └── spec.md
```

Revise os documentos antes de autorizar a implementação.

### 3. Implementar a funcionalidade

Execute:

```text
/opsx:apply
```

A IA utilizará as especificações e tarefas definidas para orientar a implementação.

É importante acompanhar as alterações e revisar o código gerado.

### 4. Sincronizar as especificações

Após a implementação e revisão, execute:

```text
/opsx:sync
```

Essa etapa atualiza as especificações permanentes com as alterações realizadas.

### 5. Arquivar a alteração

Quando a funcionalidade estiver concluída, execute:

```text
/opsx:archive
```

A alteração será arquivada e seu histórico será preservado.

**Observação:** a forma de invocar os fluxos pode variar conforme o assistente utilizado. No Codex, por exemplo, os fluxos são invocados com `$openspec-propose`, `$openspec-apply-change` e nomes equivalentes. Utilize a forma apresentada pelo próprio OpenSpec durante a configuração.

---

## ⌨️ Principais comandos

O OpenSpec possui comandos de terminal e fluxos de trabalho executados diretamente no assistente de IA.

### Comandos de terminal

| Comando                 | Descrição                                                   |
| ----------------------- | ----------------------------------------------------------- |
| `openspec init`         | Inicializa o OpenSpec no projeto.                           |
| `openspec update`       | Atualiza os arquivos de instruções instalados.              |
| `openspec list`         | Lista alterações existentes.                                |
| `openspec list --specs` | Lista as especificações do projeto.                         |
| `openspec show`         | Exibe uma especificação ou alteração.                       |
| `openspec view`         | Abre um painel para visualizar especificações e alterações. |
| `openspec validate`     | Valida a estrutura das especificações e alterações.         |
| `openspec archive`      | Arquiva uma alteração concluída.                            |

### Fluxos de trabalho no assistente de IA

| Fluxo                     | Descrição                                            |
| ------------------------- | ---------------------------------------------------- |
| `openspec-explore`        | Explora ideias e alternativas.                       |
| `openspec-propose`        | Cria uma proposta de alteração.                      |
| `openspec-apply-change`   | Implementa as tarefas planejadas.                    |
| `openspec-update-change`  | Atualiza o planejamento de uma alteração.            |
| `openspec-sync-specs`     | Sincroniza as especificações.                        |
| `openspec-archive-change` | Arquiva uma alteração concluída.                     |
| `openspec-verify-change`  | Verifica a implementação em relação ao planejamento. |

**Atenção:** os nomes apresentados na tabela representam as skills. A sintaxe utilizada para executá-las depende da ferramenta de IA e do perfil de fluxos instalado. Algumas funcionalidades, como verificação, podem exigir a ativação de um perfil expandido.

### Diferença entre comandos de terminal e comandos do assistente

É importante não confundir os dois ambientes:

**Terminal:**

```bash
openspec init
openspec list
openspec validate
```

**Assistente de IA:**

```text
/opsx:explore
/opsx:propose
/opsx:apply
/opsx:sync
/opsx:archive
```

No Codex, os fluxos são normalmente chamados utilizando `$` e o nome da skill.

---

## 📄 Utilizando documentação existente

Uma das vantagens do OpenSpec é permitir sua utilização em projetos que já estão em desenvolvimento.

Não é necessário começar a documentação do zero ou converter todos os documentos existentes.

Imagine que o projeto já possua:

- Documento de visão do produto.
- Requisitos funcionais e não funcionais.
- Histórias de usuário.
- Critérios de aceitação.
- Diagramas BPMN e UML.
- Documentação arquitetural.
- Regras de negócio.

Esses documentos podem ser fornecidos como contexto para a IA durante a elaboração das especificações.

### Exemplo de utilização

Considere a seguinte história de usuário:

**US-001 — Cadastro de usuários**

Como administrador, quero cadastrar usuários no sistema para permitir que eles tenham acesso às funcionalidades disponíveis de acordo com seu perfil.

**Critérios de aceitação:**

1. O administrador deve informar nome, e-mail e senha.
2. O e-mail deve ser único.
3. A senha deve atender aos requisitos mínimos de segurança.
4. O usuário deve receber um perfil padrão.
5. O sistema deve apresentar mensagens de validação apropriadas.

A partir dessa documentação, podemos solicitar:

```text
Analise a história de usuário US-001 e seus
critérios de aceitação.

Utilize também a documentação de arquitetura
e as regras de negócio existentes no projeto.

Crie uma proposta OpenSpec para implementar
essa funcionalidade.

Respeite os padrões arquiteturais e tecnológicos
já utilizados.

Não implemente o código antes da revisão
e aprovação dos documentos.
```

A IA poderá organizar os requisitos em especificações, elaborar as decisões técnicas e dividir a implementação em tarefas.

### OpenSpec substitui a documentação tradicional?

Não.

Cada artefato possui uma finalidade diferente:

| Artefato                  | Finalidade                                                                            |
| ------------------------- | ------------------------------------------------------------------------------------- |
| História de usuário       | Representar uma necessidade do usuário.                                               |
| Critérios de aceitação    | Definir condições para validar a funcionalidade.                                      |
| BPMN                      | Representar processos de negócio.                                                     |
| UML                       | Representar estrutura e comportamento do sistema.                                     |
| Documentação arquitetural | Registrar a organização e as decisões arquiteturais.                                  |
| OpenSpec                  | Organizar especificações e mudanças para orientar o desenvolvimento assistido por IA. |

O ideal é manter a documentação original e utilizar o OpenSpec como uma camada complementar ao processo de desenvolvimento.

---

## 🌐 Integração com Git e GitHub

Uma prática recomendada é versionar os arquivos do OpenSpec junto ao código-fonte.

Isso permite acompanhar a evolução das especificações e compartilhar o contexto do projeto entre os desenvolvedores.

### O que deve ser versionado?

| Arquivo/diretório                  | Versionar?                                 |
| ---------------------------------- | ------------------------------------------ |
| `openspec/config.yaml`             | Sim                                        |
| `openspec/specs/`                  | Sim                                        |
| `openspec/changes/`                | Sim                                        |
| `openspec/changes/archive/`        | Sim                                        |
| Arquivos de configuração de skills | Depende do escopo de instalação escolhido. |

### Exemplo de fluxo com Git

```text
1. Criar proposta no OpenSpec.
2. Revisar os documentos.
3. Criar branch da funcionalidade.
4. Implementar o código.
5. Executar os testes.
6. Atualizar as especificações.
7. Abrir Pull Request.
8. Revisar código e documentação.
9. Realizar merge na branch principal.
10. Arquivar a alteração no OpenSpec.
```

### Benefícios do versionamento

- **Histórico:** acompanhar alterações nas especificações.
- **Colaboração:** compartilhar os mesmos documentos com a equipe.
- **Code Review:** revisar requisitos e código no mesmo Pull Request.
- **Rastreabilidade:** relacionar mudanças, requisitos e implementações.
- **Contexto:** permitir que diferentes agentes de IA consultem as especificações versionadas.

Não devem ser versionados tokens, senhas, chaves de API ou outras informações sensíveis.

---

## ✅ Boas práticas

1. **Defina os requisitos antes da implementação:** utilize histórias de usuário e critérios de aceitação como referência para a elaboração das especificações.

2. **Revise os documentos gerados:** não considere automaticamente corretas todas as decisões propostas pela IA.

3. **Respeite a arquitetura existente:** forneça o contexto arquitetural para evitar que a IA crie estruturas incompatíveis com o projeto.

4. **Divida funcionalidades grandes:** prefira alterações menores e independentes, facilitando implementação, revisão e testes.

5. **Mantenha as especificações atualizadas:** quando o comportamento do sistema mudar, atualize os documentos correspondentes.

6. **Versione os arquivos:** mantenha as especificações no Git para preservar o histórico e facilitar a colaboração.

7. **Não utilize OpenSpec para tudo:** pequenas correções e alterações triviais podem não justificar todo o processo de especificação.

8. **Valide a implementação:** utilize testes automatizados, revisão de código e verificação dos requisitos.

---

## ❓ Perguntas frequentes

### 1. O OpenSpec é gratuito?

Sim. O OpenSpec é um projeto open source distribuído sob a licença MIT.

Pode ser utilizado em projetos pessoais e comerciais sem necessidade de assinatura.

Entretanto, o assistente ou modelo de inteligência artificial utilizado pode possuir custos próprios.

### 2. O OpenSpec substitui ferramentas como Jira e Azure DevOps?

Não. Essas ferramentas possuem funcionalidades de gerenciamento de projetos, acompanhamento de atividades e colaboração em equipe.

O OpenSpec possui foco na organização das especificações e mudanças que orientam o desenvolvimento com IA.

### 3. Preciso começar um projeto do zero para utilizar o OpenSpec?

Não. Ele pode ser utilizado em projetos existentes.

É possível criar especificações progressivamente, conforme novas funcionalidades são desenvolvidas ou modificadas.

### 4. Preciso escrever todas as especificações manualmente?

Não. A IA pode auxiliar na elaboração das propostas, especificações, decisões técnicas e tarefas.

Entretanto, o desenvolvedor deve revisar e aprovar os documentos gerados.

### 5. O OpenSpec substitui histórias de usuário e diagramas UML?

Não. Esses artefatos continuam sendo importantes para a engenharia de requisitos e modelagem de software.

O OpenSpec complementa essa documentação, organizando as informações necessárias para orientar a implementação.

### 6. Posso utilizar OpenSpec com Codex?

Sim. O OpenSpec oferece integração com o Codex por meio de skills.

Após configurar o projeto, é possível utilizar os fluxos de trabalho diretamente no assistente.

### 7. Os arquivos do OpenSpec devem ficar no GitHub?

Sim, é recomendado versionar as especificações, configurações e alterações do projeto.

Dessa maneira, toda a equipe possui acesso ao mesmo contexto e pode acompanhar a evolução da documentação.

### 8. O OpenSpec escreve o código automaticamente?

Ele orienta o agente de IA durante o desenvolvimento.

A implementação é realizada pelo assistente de programação, seguindo as especificações e tarefas definidas.

O desenvolvedor continua responsável por revisar e validar o resultado.

---

## 📚 Referências

- [OpenSpec — Site oficial](https://openspec.dev/)
- [OpenSpec — GitHub](https://github.com/Fission-AI/OpenSpec)
- [Documentação oficial — Setup](https://openspec.dev/docs/setup)
- [Documentação oficial — CLI](https://openspec.dev/docs/cli)
- [Documentação oficial — Project Configuration](https://openspec.dev/docs/project-config)
- [Documentação oficial — FAQ](https://github.com/Fission-AI/OpenSpec/blob/main/docs/faq.md)

---

**Resumo:** o OpenSpec é uma ferramenta que aproxima a engenharia de requisitos do desenvolvimento assistido por inteligência artificial. Ele permite organizar especificações, decisões técnicas e tarefas antes da implementação, criando um fluxo de trabalho mais estruturado, rastreável e consistente.
