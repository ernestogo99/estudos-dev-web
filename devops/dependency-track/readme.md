# Dependency-Track

## 1. O que é o Dependency-Track?

O **Dependency-Track** é uma plataforma open source de **análise e gerenciamento de vulnerabilidades em componentes de software (SCA)**.

Ela permite identificar, acompanhar e gerenciar riscos associados às dependências utilizadas em uma aplicação.

Dentro de uma estratégia de **DevSecOps**, pode ser integrada ao GitLab CI/CD para analisar os componentes de um projeto, identificar vulnerabilidades conhecidas e acompanhar a evolução dos riscos ao longo do tempo.

Diferentemente de ferramentas como OpenGrep, que analisam padrões no código-fonte, o Dependency-Track trabalha principalmente com a composição de software, ou seja, as bibliotecas e dependências utilizadas pela aplicação.

De forma simplificada:

```text
Projeto
   ↓
Dependências
   ↓
SBOM
   ↓
Dependency-Track
   ↓
Análise de vulnerabilidades
   ↓
Monitoramento de riscos
```

O principal objetivo é responder:

**"Quais componentes minha aplicação utiliza e quais vulnerabilidades conhecidas existem nessas dependências?"**

---

# 2. O que é SCA?

**SCA** significa:

```text
Software Composition Analysis
```

Em português:

```text
Análise de Composição de Software
```

A ideia é identificar os componentes de terceiros utilizados em uma aplicação e verificar se eles apresentam vulnerabilidades conhecidas, problemas de licenciamento ou outros riscos.

Imagine um projeto Java com Spring Boot:

```text
backend/
│
├── src/
│
└── pom.xml
    │
    ├── spring-boot-starter-web
    ├── spring-boot-starter-security
    ├── spring-data-jpa
    ├── jackson-databind
    └── postgresql
```

Cada dependência pode possuir outras dependências internas, formando uma árvore de componentes.

O Dependency-Track permite acompanhar esses componentes e identificar vulnerabilidades associadas a eles.

---

# 3. Por que utilizar o Dependency-Track?

Imagine que uma aplicação utilize uma biblioteca com uma vulnerabilidade conhecida.

Por exemplo:

```text
Aplicação
   ↓
Spring Boot
   ↓
Biblioteca de terceiros
   ↓
Versão vulnerável
   ↓
CVE identificada
```

Mesmo que o código desenvolvido pela equipe não tenha problemas aparentes, uma dependência vulnerável pode comprometer a segurança da aplicação.

O Dependency-Track ajuda a identificar esse tipo de problema.

O fluxo seria:

```text
Developer
   ↓
Git Push
   ↓
GitLab CI/CD
   ↓
Geração do SBOM
   ↓
Dependency-Track
   ↓
Análise dos componentes
   ↓
Vulnerabilidades identificadas
```

Dessa forma, a equipe consegue acompanhar os riscos das dependências durante o desenvolvimento e também depois da implantação.

---

# 4. O que é SBOM?

**SBOM** significa:

```text
Software Bill of Materials
```

Em português:

```text
Lista de Materiais de Software
```

É um documento que descreve os componentes utilizados para construir uma aplicação.

Podemos pensar no SBOM como uma lista de ingredientes de um software.

Por exemplo, em uma aplicação Java:

```text
Minha Aplicação
│
├── Spring Boot 4.x
│
├── Spring Security
│
├── Hibernate
│
├── Jackson
│
└── PostgreSQL Driver
```

O SBOM registra informações como:

- Nome dos componentes.
- Versões utilizadas.
- Identificadores dos pacotes.
- Fabricantes ou fornecedores, quando disponíveis.
- Relacionamentos entre componentes.

Isso permite que ferramentas de segurança identifiquem quais bibliotecas estão presentes em determinado projeto.

---

# 5. Como gerar um SBOM?

O Dependency-Track não é responsável por descobrir automaticamente todas as dependências do código-fonte.

Ele recebe um SBOM gerado por outra ferramenta.

Uma das ferramentas mais utilizadas para isso é o **CycloneDX**.

O CycloneDX é um padrão de SBOM que permite representar os componentes e relacionamentos de uma aplicação.

Para projetos Java com Maven, podemos utilizar o plugin CycloneDX.

Adicionando ao `pom.xml`:

```xml
<plugin>
    <groupId>org.cyclonedx</groupId>
    <artifactId>cyclonedx-maven-plugin</artifactId>
    <version>2.9.1</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals>
                <goal>makeAggregateBom</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

Também podemos executar diretamente pelo terminal:

```bash
mvn org.cyclonedx:cyclonedx-maven-plugin:makeAggregateBom
```

O plugin gera um arquivo semelhante a:

```text
target/
│
└── bom.json
```

Esse arquivo contém a descrição dos componentes encontrados no projeto.

O fluxo é:

```text
pom.xml
   ↓
Maven
   ↓
CycloneDX Plugin
   ↓
bom.json
   ↓
Dependency-Track
```

---

# 6. O que é CycloneDX?

O **CycloneDX** é um padrão de especificação para criação de SBOMs.

Ele permite representar informações sobre os componentes de software em formatos estruturados.

Os formatos mais comuns são:

```text
JSON
XML
```

Exemplo simplificado de um SBOM:

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
  "components": [
    {
      "type": "library",
      "name": "spring-core",
      "version": "6.2.0",
      "purl": "pkg:maven/org.springframework/spring-core@6.2.0"
    }
  ]
}
```

O campo `purl` representa o **Package URL**, um identificador padronizado utilizado para identificar pacotes de software.

Por exemplo:

```text
pkg:maven/org.springframework/spring-core@6.2.0
```

Esse identificador permite distinguir componentes mesmo quando possuem nomes semelhantes.

O Dependency-Track utiliza essas informações para identificar os componentes e correlacioná-los com informações de vulnerabilidades.

---

# 7. Como funciona o Dependency-Track?

O funcionamento pode ser dividido em algumas etapas:

```text
1. Projeto
      ↓
2. Geração do SBOM
      ↓
3. Envio para o Dependency-Track
      ↓
4. Identificação dos componentes
      ↓
5. Consulta às fontes de vulnerabilidades
      ↓
6. Identificação dos riscos
      ↓
7. Monitoramento
```

O Dependency-Track recebe o SBOM e identifica os componentes presentes na aplicação.

Depois, utiliza fontes de inteligência de vulnerabilidades para verificar se existem problemas conhecidos associados aos componentes.

Por exemplo:

```text
Componente:
jackson-databind

Versão:
2.x.x

       ↓

Consulta de vulnerabilidades

       ↓

CVE identificada

       ↓

Avaliação do risco
```

O resultado pode ser acompanhado por meio da interface web da plataforma.

---

# 8. O que é CVE?

**CVE** significa:

```text
Common Vulnerabilities and Exposures
```

É um sistema de identificação de vulnerabilidades conhecidas publicamente.

Cada vulnerabilidade recebe um identificador único.

Por exemplo:

```text
CVE-2021-44228
```

Essa CVE está associada à vulnerabilidade conhecida como **Log4Shell**, que afetou versões do Apache Log4j.

O Dependency-Track utiliza identificadores como CVE para apresentar informações sobre vulnerabilidades associadas aos componentes do projeto.

Uma vulnerabilidade pode apresentar:

- Identificador CVE.
- Descrição.
- Severidade.
- Pontuação CVSS.
- Componentes afetados.
- Referências para informações adicionais.

---

# 9. O que é CVSS?

**CVSS** significa:

```text
Common Vulnerability Scoring System
```

É um sistema utilizado para avaliar a severidade de vulnerabilidades.

A pontuação varia de 0.0 até 10.0.

As classificações são:

| Pontuação  | Severidade |
| ---------- | ---------- |
| 0.0        | None       |
| 0.1 - 3.9  | Low        |
| 4.0 - 6.9  | Medium     |
| 7.0 - 8.9  | High       |
| 9.0 - 10.0 | Critical   |

Exemplo:

```text
CVE-XXXX-XXXXX

CVSS: 9.8

Severidade: CRITICAL
```

Isso ajuda a equipe a priorizar a correção das vulnerabilidades mais relevantes.

É importante lembrar que a severidade não representa, sozinha, o risco real para a aplicação. Também precisamos considerar a exposição e o contexto de utilização do componente.

---

# 10. Fontes de vulnerabilidades

O Dependency-Track utiliza fontes de inteligência de vulnerabilidades para identificar problemas conhecidos.

Entre as fontes e integrações relevantes estão:

- NVD (National Vulnerability Database).
- GitHub Advisories.
- OSV (Open Source Vulnerabilities).
- Outras fontes e serviços compatíveis.

O funcionamento pode ser representado:

```text
                Dependency-Track
                       │
          ┌────────────┼────────────┐
          │            │            │
          ▼            ▼            ▼
         NVD      GitHub          OSV
                  Advisories
          │            │            │
          └────────────┼────────────┘
                       │
                       ▼
              Vulnerabilidades
```

Essas fontes fornecem informações que ajudam a correlacionar os componentes do SBOM com vulnerabilidades conhecidas.

A disponibilidade e a configuração das fontes dependem da versão e das integrações habilitadas.

---

# 11. Dependency-Track x Trivy

As duas ferramentas podem identificar vulnerabilidades em dependências, mas possuem abordagens diferentes.

## Dependency-Track

O foco principal é:

```text
Gerenciamento contínuo
        +
Análise de componentes
        +
Monitoramento de vulnerabilidades
```

Características:

- Recebe SBOMs.
- Mantém inventário de componentes.
- Acompanha vulnerabilidades.
- Permite monitorar projetos.
- Mantém histórico de riscos.
- Disponibiliza uma interface centralizada.

## Trivy

O Trivy é uma ferramenta de segurança que realiza análises em diferentes alvos.

Entre eles:

```text
Dependências
Imagens Docker
Sistemas de arquivos
Configurações
Infraestrutura como código
```

Exemplo:

```bash
trivy fs .
```

Para analisar uma imagem:

```bash
trivy image minha-aplicacao:latest
```

## Comparação

| Característica            | Dependency-Track           | Trivy                        |
| ------------------------- | -------------------------- | ---------------------------- |
| Análise de dependências   | Sim                        | Sim                          |
| Recebe SBOM               | Sim                        | Sim                          |
| Gera SBOM                 | Não é sua função principal | Sim                          |
| Análise de imagens Docker | Não é seu foco             | Sim                          |
| Monitoramento contínuo    | Sim                        | Não é seu foco               |
| Interface web             | Sim                        | Não é seu foco principal     |
| Inventário de componentes | Sim                        | Sim, por meio dos resultados |
| Integração CI/CD          | Sim                        | Sim                          |

As ferramentas podem ser utilizadas juntas.

---

# 12. Dependency-Track x OpenGrep

É importante entender que essas ferramentas analisam aspectos diferentes da aplicação.

### Dependency-Track

Analisa:

```text
Dependências
    ↓
Bibliotecas
    ↓
Versões
    ↓
Vulnerabilidades conhecidas
```

### OpenGrep

Analisa:

```text
Código-fonte
    ↓
Regras de segurança
    ↓
Padrões inseguros
    ↓
Possíveis vulnerabilidades
```

Portanto:

```text
Dependency-Track
    → SCA

OpenGrep
    → SAST
```

As ferramentas são complementares.

---

# 13. Instalação com Docker Compose

Uma das maneiras mais simples de executar o Dependency-Track localmente é utilizando Docker Compose.

A plataforma possui dois serviços principais:

- **API Server:** responsável pelo processamento dos SBOMs, gerenciamento dos projetos e análise de vulnerabilidades.
- **Frontend:** disponibiliza a interface web para interação com a plataforma.

Exemplo de `docker-compose.yml`:

```yaml
services:
  dtrack-apiserver:
    image: dependencytrack/apiserver:latest
    container_name: dtrack-apiserver
    environment:
      - ALPINE_DATABASE_MODE=embedded
    ports:
      - "8081:8080"
    volumes:
      - dependency-track-data:/data
    restart: unless-stopped

  dtrack-frontend:
    image: dependencytrack/frontend:latest
    container_name: dtrack-frontend
    depends_on:
      - dtrack-apiserver
    environment:
      - API_BASE_URL=http://localhost:8081
    ports:
      - "8080:8080"
    restart: unless-stopped

volumes:
  dependency-track-data:
```

Para iniciar:

```bash
docker compose up -d
```

Para verificar os containers:

```bash
docker compose ps
```

Para visualizar os logs:

```bash
docker compose logs -f
```

Acessamos a interface pelo navegador:

```text
http://localhost:8080
```

A API ficará disponível em:

```text
http://localhost:8081
```

**Observação:** esse exemplo utiliza o banco de dados embarcado para facilitar os estudos. Para ambientes de produção, é recomendável utilizar uma configuração de banco de dados apropriada e fixar versões específicas das imagens, evitando `latest`.

---

# 14. Criando um projeto no Dependency-Track

Depois de acessar a interface, podemos cadastrar um projeto.

Por exemplo:

```text
Project Name:
Backend SEPLAG

Version:
1.0.0

Description:
API desenvolvida com Spring Boot
```

O projeto representa uma aplicação ou uma versão específica dela dentro da plataforma.

Depois do cadastro, podemos enviar o SBOM correspondente.

O fluxo:

```text
Dependency-Track
       ↓
Create Project
       ↓
Backend SEPLAG
       ↓
Upload SBOM
       ↓
Analysis
       ↓
Vulnerabilities
```

O Dependency-Track mantém o inventário dos componentes associados ao projeto.

---

# 15. Enviando um SBOM manualmente

Podemos enviar um SBOM diretamente pela interface web.

Primeiro, geramos o arquivo:

```bash
mvn org.cyclonedx:cyclonedx-maven-plugin:makeAggregateBom
```

Depois, acessamos o Dependency-Track:

```text
Projects
   ↓
Selecionar projeto
   ↓
Upload BOM
   ↓
Selecionar bom.json
   ↓
Enviar
```

Após o processamento, a plataforma começa a apresentar os componentes e as vulnerabilidades identificadas.

Também é possível enviar SBOMs utilizando a API REST.

---

# 16. API REST do Dependency-Track

O Dependency-Track disponibiliza uma API REST para automatizar operações.

Isso permite integrar a plataforma com pipelines de CI/CD.

Entre as operações disponíveis estão:

- Criar e consultar projetos.
- Enviar SBOMs.
- Consultar componentes.
- Consultar vulnerabilidades.
- Consultar métricas.
- Gerenciar informações dos projetos.

A documentação da API pode ser acessada na própria instalação do Dependency-Track, conforme a configuração da plataforma.

Uma operação importante é o envio de SBOM.

Exemplo conceitual utilizando `curl`:

```bash
curl -X POST \
  "http://localhost:8081/api/v1/bom" \
  -H "X-Api-Key: $DTRACK_API_KEY" \
  -F "project=$PROJECT_UUID" \
  -F "bom=@target/bom.json"
```

Nesse exemplo:

| Parâmetro   | Função                   |
| ----------- | ------------------------ |
| `X-Api-Key` | Autenticação na API      |
| `project`   | Identificador do projeto |
| `bom`       | Arquivo SBOM enviado     |

O envio é processado de forma assíncrona. Portanto, a resposta da API não significa necessariamente que a análise terminou.

O token deve ser armazenado em uma variável protegida do GitLab, nunca diretamente no código-fonte.

---

# 17. Dependency-Track + GitLab CI/CD

Uma das aplicações mais interessantes do Dependency-Track é sua integração com o GitLab CI/CD.

Podemos automatizar a geração e o envio do SBOM sempre que houver uma alteração no projeto.

O fluxo seria:

```text
Developer
   ↓
Git Push
   ↓
GitLab
   ↓
GitLab Runner
   ↓
Build Maven
   ↓
CycloneDX
   ↓
Geração do SBOM
   ↓
Dependency-Track API
   ↓
Análise de vulnerabilidades
```

Dessa maneira, não precisamos gerar e enviar o SBOM manualmente a cada alteração.

---

# 18. Configurando as variáveis no GitLab

Antes de criar o job, precisamos configurar algumas variáveis no GitLab.

Acessamos:

```text
Settings
   ↓
CI/CD
   ↓
Variables
```

Criamos:

| Variável              | Descrição                  |
| --------------------- | -------------------------- |
| `DTRACK_URL`          | URL do Dependency-Track    |
| `DTRACK_API_KEY`      | Chave de acesso à API      |
| `DTRACK_PROJECT_UUID` | UUID do projeto cadastrado |

Exemplo:

```text
DTRACK_URL=http://servidor:8081
DTRACK_API_KEY=********
DTRACK_PROJECT_UUID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

As variáveis sensíveis devem ser protegidas e mascaradas sempre que possível.

**Atenção:** se o GitLab Runner estiver em outro container ou máquina, `localhost` não representa necessariamente o servidor do Dependency-Track. É necessário utilizar um endereço acessível pelo Runner.

---

# 19. Exemplo de integração com `.gitlab-ci.yml`

Podemos criar um job responsável por gerar e enviar o SBOM.

Exemplo:

```yaml
stages:
  - build
  - security

variables:
  MAVEN_OPTS: "-Dmaven.repo.local=.m2/repository"

build:
  stage: build
  image: maven:3.9.14-eclipse-temurin-21-alpine
  script:
    - mvn clean package -DskipTests
  artifacts:
    paths:
      - target/*.jar
      - target/bom.json
    expire_in: 1 day

dependency-track:
  stage: security
  image: curlimages/curl:latest
  needs:
    - job: build
      artifacts: true
  script:
    - |
      curl --fail-with-body --request POST \
        --url "${DTRACK_URL}/api/v1/bom" \
        --header "X-Api-Key: ${DTRACK_API_KEY}" \
        --form "project=${DTRACK_PROJECT_UUID}" \
        --form "bom=@target/bom.json"
```

Nesse exemplo, consideramos que o plugin CycloneDX está configurado no `pom.xml` para gerar o SBOM durante o build.

O job possui duas responsabilidades:

1. Receber o SBOM gerado no build.
2. Enviar o arquivo para o Dependency-Track.

A estrutura:

```text
GitLab
   │
   ▼
Build
   │
   ▼
Maven
   │
   ▼
CycloneDX
   │
   ▼
bom.json
   │
   ▼
Dependency-Track
```

**Importante:** esse exemplo realiza o envio do SBOM, mas não aguarda o término da análise e não bloqueia a pipeline com base na severidade das vulnerabilidades.

---

# 20. Como bloquear a pipeline por vulnerabilidades?

Existe uma diferença importante entre:

```text
1. Enviar o SBOM
2. Analisar as vulnerabilidades
3. Bloquear a pipeline
```

O envio do SBOM não significa que a pipeline será bloqueada caso uma vulnerabilidade seja encontrada.

Para isso, precisamos implementar uma política de segurança.

Por exemplo:

```text
GitLab CI/CD
      ↓
Geração do SBOM
      ↓
Dependency-Track
      ↓
Análise
      ↓
Vulnerabilidade encontrada?
      │
      ├── Não
      │    ↓
      │  Pipeline SUCCESS
      │
      └── Sim
           ↓
       Avaliação da política
           ↓
       Pipeline FAILED
```

O Dependency-Track possui um recurso chamado **Policy Management**.

Ele permite definir políticas para avaliar os componentes de um projeto.

Podemos criar políticas considerando:

- Severidade das vulnerabilidades.
- Licenças utilizadas.
- Componentes específicos.
- Outras condições de risco suportadas pela plataforma.

---

# 21. Policy Management

As políticas permitem definir condições que devem ser avaliadas nos componentes de um projeto.

Imagine que a equipe estabeleça a seguinte regra:

```text
POLÍTICA DE SEGURANÇA

Severidade: CRITICAL

Ação:
Violações devem ser identificadas
e tratadas antes da liberação.
```

Podemos representar:

```text
Componentes
    ↓
Dependency-Track
    ↓
Policy Evaluation
    ↓
Critical Vulnerability?
    │
    ├── Não → Conforme
    │
    └── Sim → Policy Violation
```

As violações podem ser acompanhadas na interface da plataforma.

O recurso de políticas permite que a organização defina critérios próprios de segurança, em vez de depender apenas da identificação de CVEs.

---

# 22. Como integrar as políticas à pipeline?

Para bloquear a pipeline, podemos utilizar a API do Dependency-Track para consultar o resultado da avaliação das políticas.

O fluxo conceitual:

```text
GitLab CI/CD
      ↓
Envia SBOM
      ↓
Dependency-Track
      ↓
Processa SBOM
      ↓
Avalia políticas
      ↓
GitLab consulta resultado
      ↓
Existem violações?
      │
      ├── Não → SUCCESS
      │
      └── Sim → FAILED
```

Um detalhe importante: como o processamento do SBOM é assíncrono, precisamos aguardar a conclusão da análise antes de consultar o resultado.

Uma implementação pode utilizar:

- API REST do Dependency-Track.
- Identificador do projeto.
- Token de autenticação.
- Consulta ao estado do processamento.
- Consulta às violações de políticas.

Assim, conseguimos transformar o resultado da análise em uma condição de aprovação ou reprovação da pipeline.

---

# 23. Monitoramento contínuo

Uma característica importante do Dependency-Track é que ele não se limita à análise realizada no momento do envio do SBOM.

A plataforma mantém o inventário dos componentes e pode reavaliar os projetos quando novas informações de vulnerabilidades são disponibilizadas.

Imagine o seguinte cenário:

```text
Dia 01
   ↓
Projeto utiliza biblioteca X
   ↓
Nenhuma vulnerabilidade conhecida
   ↓
Projeto aprovado
```

Algum tempo depois:

```text
Dia 30
   ↓
Nova CVE publicada
   ↓
Biblioteca X é afetada
   ↓
Dependency-Track identifica o risco
   ↓
Projeto passa a apresentar vulnerabilidade
```

Isso é muito importante porque uma dependência pode se tornar vulnerável mesmo que o código da aplicação não tenha sido alterado.

O Dependency-Track permite acompanhar esse tipo de situação de maneira contínua.

---

# 24. Dependency-Track + Trivy + CycloneDX

Podemos utilizar as três ferramentas em conjunto.

Cada uma possui uma responsabilidade:

```text
CycloneDX
    → Geração do SBOM

Trivy
    → Análise de vulnerabilidades e geração de SBOM

Dependency-Track
    → Gerenciamento e monitoramento dos componentes
```

Uma possibilidade é utilizar o Trivy para gerar o SBOM:

```bash
trivy fs \
  --format cyclonedx \
  --output bom.json \
  .
```

Depois, enviar o arquivo para o Dependency-Track.

```text
Projeto
   ↓
Trivy
   ↓
SBOM CycloneDX
   ↓
Dependency-Track
   ↓
Análise e monitoramento
```

Também podemos utilizar o CycloneDX Maven Plugin para gerar o SBOM e o Trivy separadamente para analisar outros alvos, como imagens Docker.

---

# 25. Dependency-Track em um projeto Java/Spring Boot

Imagine a seguinte estrutura:

```text
backend/
│
├── src/
│   ├── main/
│   │   └── java/
│   │
│   └── test/
│
├── pom.xml
├── Dockerfile
└── .gitlab-ci.yml
```

Podemos organizar o processo da seguinte maneira:

```text
                  Pipeline
                     │
                     ▼
                   Build
                     │
                     ▼
                   Maven
                     │
                     ▼
                  CycloneDX
                     │
                     ▼
                  bom.json
                     │
                     ▼
              Dependency-Track
                     │
                     ▼
              Vulnerability Scan
                     │
                     ▼
              Policy Evaluation
                     │
                     ▼
              Pipeline Decision
```

Isso permite analisar as dependências transitivas do projeto.

Por exemplo:

```text
Spring Boot
    │
    ├── Spring Web
    │      ├── Spring Core
    │      └── Jackson
    │
    ├── Spring Security
    │      └── Spring Security Core
    │
    └── Spring Data JPA
           └── Hibernate
```

Uma vulnerabilidade pode estar em uma dependência transitiva, mesmo que a equipe não tenha declarado diretamente essa biblioteca no `pom.xml`.

Por isso, a análise da árvore de dependências é importante.

---

# 26. Dependency-Track + Gitleaks + OpenGrep + SonarQube + Trivy + ZAP

Agora podemos adicionar o Dependency-Track às ferramentas estudadas.

```text
                         GitLab
                            │
                            ▼
                         Git Push
                            │
                            ▼
                    ┌───────────────┐
                    │   Gitleaks    │
                    │    Secrets    │
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │   OpenGrep    │
                    │     SAST      │
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  Dependency   │
                    │    Track      │
                    │      SCA      │
                    └───────┬───────┘
                            │
                            ▼
                          Tests
                            │
                            ▼
                    ┌───────────────┐
                    │   SonarQube   │
                    │ Code Quality  │
                    └───────┬───────┘
                            │
                            ▼
                          Build
                            │
                            ▼
                    ┌───────────────┐
                    │     Trivy     │
                    │ Image/Deps    │
                    └───────┬───────┘
                            │
                            ▼
                       Deploy Test
                            │
                            ▼
                    ┌───────────────┐
                    │   OWASP ZAP   │
                    │     DAST      │
                    └───────┬───────┘
                            │
                            ▼
                          Deploy
```

---

# 27. Responsabilidade de cada ferramenta

| Ferramenta       | Principal objetivo                                        |
| ---------------- | --------------------------------------------------------- |
| Gitleaks         | Detectar secrets                                          |
| OpenGrep         | SAST / segurança do código                                |
| Dependency-Track | SCA / gerenciamento de vulnerabilidades em componentes    |
| SonarQube        | Qualidade + segurança do código                           |
| Trivy            | Vulnerabilidades em imagens, dependências e configurações |
| OWASP ZAP        | DAST / segurança da aplicação em execução                 |
| CycloneDX        | Geração de SBOM                                           |

Uma forma simples de lembrar:

```text
Gitleaks
    → "Tem segredo exposto?"

OpenGrep
    → "Existe um padrão inseguro no código?"

Dependency-Track
    → "Quais componentes utilizamos e quais riscos eles possuem?"

SonarQube
    → "O código possui problemas de qualidade ou segurança?"

Trivy
    → "A imagem/dependência possui vulnerabilidades?"

OWASP ZAP
    → "A aplicação executando apresenta vulnerabilidades?"

CycloneDX
    → "Quais são os componentes que fazem parte do software?"
```

---

# 28. Pipeline completa

Uma possível organização da pipeline:

```yaml
stages:
  - security
  - test
  - quality
  - build
  - container-security
  - deploy-test
  - dast
  - deploy

gitleaks:
  stage: security
  script:
    - gitleaks detect --source . --verbose

opengrep:
  stage: security
  script:
    - opengrep scan .

test:
  stage: test
  image: maven:3.9.14-eclipse-temurin-21-alpine
  script:
    - mvn clean test -B

sonarqube:
  stage: quality
  image: maven:3.9.14-eclipse-temurin-21-alpine
  script:
    - mvn clean verify
    - >
      mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar
      -Dsonar.qualitygate.wait=true

build:
  stage: build
  image: maven:3.9.14-eclipse-temurin-21-alpine
  script:
    - mvn clean package -DskipTests
  artifacts:
    paths:
      - target/*.jar
      - target/bom.json

dependency-track:
  stage: security
  image: curlimages/curl:latest
  needs:
    - job: build
      artifacts: true
  script:
    - |
      curl --fail-with-body --request POST \
        --url "${DTRACK_URL}/api/v1/bom" \
        --header "X-Api-Key: ${DTRACK_API_KEY}" \
        --form "project=${DTRACK_PROJECT_UUID}" \
        --form "bom=@target/bom.json"

trivy:
  stage: container-security
  script:
    - echo "Scan da imagem Docker"

deploy-test:
  stage: deploy-test
  script:
    - echo "Deploy em ambiente de testes"

zap:
  stage: dast
  script:
    - echo "Execução do OWASP ZAP"

deploy:
  stage: deploy
  script:
    - echo "Deploy da aplicação"
```

Essa é uma estrutura conceitual. Em uma pipeline real, precisamos ajustar as dependências entre os jobs, a geração do SBOM, o processamento assíncrono e a avaliação das políticas.

---

# 29. Boas práticas

## Gerar SBOM em todos os builds relevantes

O SBOM deve representar os componentes da versão analisada.

```text
Build
   ↓
CycloneDX
   ↓
SBOM atualizado
   ↓
Dependency-Track
```

## Manter o inventário atualizado

O Dependency-Track deve receber atualizações dos projetos para manter o inventário de componentes consistente.

## Utilizar políticas de segurança

Defina critérios para identificar quais vulnerabilidades precisam de correção prioritária.

## Proteger as credenciais

Nunca coloque a API Key diretamente no `.gitlab-ci.yml`.

Utilize variáveis protegidas do GitLab.

## Não considerar somente a pontuação CVSS

Considere também:

- Possibilidade de exploração.
- Exposição da aplicação.
- Utilização efetiva do componente vulnerável.
- Disponibilidade de correção.
- Impacto no negócio.

## Monitorar continuamente

Novas vulnerabilidades podem ser descobertas depois que uma versão já foi implantada.

O monitoramento contínuo ajuda a identificar esses novos riscos.

---

# 30. Resumo

| Item                   | Dependency-Track           |
| ---------------------- | -------------------------- |
| Open Source            | Sim                        |
| SCA                    | Sim                        |
| Gerenciamento de SBOM  | Sim                        |
| Análise de componentes | Sim                        |
| Identificação de CVEs  | Sim                        |
| Monitoramento contínuo | Sim                        |
| Policy Management      | Sim                        |
| API REST               | Sim                        |
| Interface Web          | Sim                        |
| Docker                 | Sim                        |
| GitLab CI/CD           | Sim                        |
| SAST                   | Não                        |
| DAST                   | Não                        |
| Geração de SBOM        | Não é sua função principal |

---

# 31. Conceito principal

O Dependency-Track pode ser entendido como uma plataforma de **gerenciamento e monitoramento de vulnerabilidades em componentes de software**, utilizando SBOMs para identificar as dependências de uma aplicação.

Seu funcionamento pode ser representado:

```text
Developer
    │
    ▼
Git Push
    │
    ▼
GitLab CI/CD
    │
    ▼
Build
    │
    ▼
CycloneDX
    │
    ▼
SBOM
    │
    ▼
Dependency-Track
    │
    ▼
Análise dos componentes
    │
    ▼
Identificação de CVEs
    │
    ▼
Policy Evaluation
    │
    ▼
Monitoramento e gerenciamento
```

Quando combinado com as ferramentas anteriores:

```text
Gitleaks
    → Secrets

OpenGrep
    → SAST

Dependency-Track
    → SCA / SBOM

SonarQube
    → Code Quality + Security

Trivy
    → Vulnerabilidades de imagens/dependências

OWASP ZAP
    → DAST

CycloneDX
    → Geração de SBOM
```

Isso permite construir uma estratégia de segurança em múltiplas camadas dentro da pipeline do GitLab.

---

# 32. Documentação

Dependency-Track:

https://dependencytrack.org/

GitHub:

https://github.com/DependencyTrack/dependency-track

Documentação oficial:

https://docs.dependencytrack.org/

API REST:

https://docs.dependencytrack.org/integrations/rest-api/

CycloneDX:

https://cyclonedx.org/

CycloneDX Maven Plugin:

https://github.com/CycloneDX/cyclonedx-maven-plugin

Trivy:

https://trivy.dev/

GitLab CI/CD:

https://docs.gitlab.com/ci/
