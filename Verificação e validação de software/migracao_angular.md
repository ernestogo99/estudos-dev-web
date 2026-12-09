# Relatório: atualização segura de dependências

## Objetivo

Este relatório registra o que foi feito para corrigir as vulnerabilidades apontadas por
`npm audit` e apresenta um roteiro que pode ser repetido em futuras atualizações. A meta
foi corrigir os pacotes afetados sem migrar o projeto do Angular 21 para o Angular 22.

## Resultado

- Auditoria inicial: **33 vulnerabilidades** — 2 críticas, 3 altas e 28 moderadas.
- Auditoria final: **0 vulnerabilidades**.
- Build de produção: concluído.
- Testes: **83 arquivos e 286 testes passaram**.
- Lint: concluído sem erros.
- O Angular CLI permaneceu na linha 21. Não foi executado `npm audit fix --force`.

## O que foi atualizado

As alterações nas dependências diretas estão em `package.json`, e as versões efetivamente
resolvidas estão registradas em `package-lock.json`.

| Grupo                    | Alteração                                                                                                                                                        |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Angular                  | Alinhamento dos pacotes principais e do `compiler-cli` na versão 21.2.26; `@angular/build` atualizado para 21.2.31. O CLI continuou na versão resolvida 21.2.31. |
| Testes                   | `vitest` e `@vitest/coverage-v8` atualizados para 4.1.12.                                                                                                        |
| ESLint/TypeScript        | `typescript-eslint` atualizado de 8.50.1 para 8.74.0, versão compatível sem mudança principal.                                                                   |
| Dependências transitivas | Foram resolvidas versões corrigidas de `piscina`, `undici` e `vite` por meio da atualização de seus consumidores.                                                |
| Overrides                | Foram adicionados overrides para `glob` e `minimatch` na árvore do Angular CLI, porque o conserto automático sugeria migrar o CLI para 22.3.0.                   |

O lockfile final resolveu, entre outras, estas versões: `piscina` 5.3.2, `undici` 7.30.1,
`vite` 7.3.8, `glob` 14.0.6 e `minimatch` 11.0.9. O override de `glob` atravessa uma
versão principal em relação à faixa declarada por uma dependência transitiva; por isso,
ele merece revisão periódica e remoção quando a cadeia original aceitar uma versão
corrigida sem override.

## Passo a passo realizado

### 1. Registrar a situação inicial

Foi executado:

```powershell
npm audit
npm audit --json
```

O formato normal do audit ajuda a ler os avisos; o JSON permite consultar versões, faixas
afetadas, gravidade e se o pacote é direto ou transitivo.

### 2. Descobrir de onde vinham os pacotes

Foi consultada a árvore instalada com `npm ls`, incluindo as dependências transitivas:

```powershell
npm ls --depth=0
npm ls @angular/router @angular/build @angular/cli vitest @vitest/mocker piscina undici vite glob minimatch --all
```

Isso mostrou, por exemplo, que `@angular/build` trazia `piscina`, `undici` e `vite`, e que
o Angular CLI trazia a cadeia `pacote`/`glob`/`minimatch`. Essa informação é importante:
um pacote transitivo não deve ser atualizado como se fosse uma dependência direta sem
verificar quem o utiliza.

O `package-lock.json` já tinha alterações locais antes desta etapa. Elas foram preservadas
e incorporadas; por isso, revise o diff completo desse arquivo antes de criar um commit.

### 3. Avaliar o conserto automático antes de aceitá-lo

Foi testada uma simulação:

```powershell
npm audit fix --dry-run --json
```

Ela não propôs alterações sem mudança de versão principal e indicou que uma correção
automática completa tentaria levar o `@angular/cli` para 22.3.0. Como isso seria uma
migração potencialmente incompatível, não foi usado `npm audit fix --force`.

`npm audit fix` foi executado sem `--force`, mas não atualizou os pacotes. A lição é que
esse comando só aplica atualizações aceitas pelas faixas e pelo lockfile atuais; ele não
substitui a análise da árvore nem a atualização direcionada dos manifests.

### 4. Atualizar os pacotes diretos e alinhar o Angular

Os pacotes Angular relacionados foram atualizados juntos para manter as versões de
`core`, `compiler`, `compiler-cli`, `router` e demais pares alinhadas. Os pacotes de teste
foram atualizados juntos para que `vitest` e `@vitest/coverage-v8` usassem a mesma versão.

Essa etapa foi registrada em `package.json`. O uso de faixas `^` permite receber versões
compatíveis dentro da mesma versão principal; o lockfile fixa a versão exata instalada
para que a instalação seja reproduzível.

### 5. Resolver vulnerabilidades transitivas restantes

Os achados de `glob` e `minimatch` continuaram ligados à cadeia do Angular CLI. Em vez de
atualizar o CLI para outra versão principal, foram adicionados overrides direcionados no
`package.json`:

```json
"overrides": {
  "glob": "^14.0.2",
  "ignore-walk": {
    "minimatch": "^11.0.1"
  },
  "@tufjs/models": {
    "minimatch": "^11.0.1"
  }
}
```

Overrides substituem a versão de uma dependência transitiva. São úteis quando o pacote
que a introduz ainda não aceita a versão corrigida, mas podem quebrar expectativas desse
consumidor. Por isso, devem ser específicos, documentados e testados — não usados como
substituto permanente para atualizar a dependência de origem.

### 6. Regenerar e instalar o lockfile

O lockfile antigo mantinha versões Angular cujos peers exigiam correspondência exata.
As primeiras tentativas de instalação normal falharam por esse conflito. Depois de
alinhar as versões no manifest, foi necessário recalcular o lockfile com:

```powershell
npx --yes npm@11.6.2 install --package-lock-only --force
npx --yes npm@11.6.2 ci
```

O `--force` foi usado **somente na regeneração do lockfile**, não para aceitar a migração
Angular 22 sugerida pelo audit. O npm avisou que estava substituindo peers durante a
resolução; por isso, a instalação limpa (`npm ci`), a árvore de dependências, build,
testes e lint foram verificados depois. Em condições normais, prefira `npm install` sem
`--force`; só use essa opção com uma razão clara e validação posterior.

### 7. Auditar e validar o resultado

Foram executados:

```powershell
npm audit
npm run build:prod
npm run test:ci
npm run lint
```

Resultados: `npm audit` encontrou zero vulnerabilidades; o build de produção terminou;
os 286 testes passaram; e o lint passou. O build ainda mostrou avisos sobre imports não
usados e limites de tamanho do bundle — não foram introduzidos pelas alterações de
dependências e não fizeram parte deste escopo.

Uma varredura final com `appmod-cve-assessment` também não encontrou CVEs conhecidos nos
pacotes avaliados. Essa verificação complementa, mas não substitui, o `npm audit`.

## Como atualizar dependências no futuro

1. **Verifique o estado do repositório** antes de começar:

   ```powershell
   git status --short
   ```

   Preserve alterações locais e identifique quem é responsável por mudanças existentes no
   lockfile.

2. **Faça a auditoria e guarde o resultado**:

   ```powershell
   npm audit
   npm audit --json
   ```

   Anote pacote, versão instalada, gravidade, advisory e correção indicada.

3. **Mapeie dependências diretas e transitivas**:

   ```powershell
   npm ls --depth=0
   npm ls nome-do-pacote --all
   ```

   Para cada pacote vulnerável, identifique quem o introduz. Atualize primeiro esse
   consumidor quando houver uma versão compatível.

4. **Confira a simulação de correções automáticas**:

   ```powershell
   npm audit fix --dry-run
   ```

   Se a atualização necessária mudar a versão principal de Angular, ESLint, Vitest ou
   outra ferramenta importante, avalie a migração separadamente. Não aceite
   `npm audit fix --force` sem revisar as mudanças propostas.

5. **Atualize um conjunto pequeno e coerente de pacotes**. Mantenha frameworks e pacotes
   com peers exatos alinhados. Para transitivas, prefira atualizar o pacote de origem;
   use `overrides` apenas quando necessário, com escopo mínimo e testes.

6. **Instale de forma reproduzível e inspecione as alterações**:

   ```powershell
   npm install
   git diff -- package.json package-lock.json
   npm ls --depth=0
   ```

   Depois de atualizar os manifests e o lockfile, `npm ci` verifica que o lockfile pode
   ser instalado do zero. Não descarte alterações pré-existentes do lockfile sem
   autorização.

7. **Rode a validação do projeto e a nova auditoria**:

   ```powershell
   npm run build:prod
   npm run test:ci
   npm run lint
   npm audit
   ```

   Se restarem vulnerabilidades, registre quais têm correção disponível, quais dependem
   de uma migração principal e o plano para tratá-las. Não considere o trabalho encerrado
   apenas porque a contagem diminuiu.

## Observações finais

- O npm pode executar scripts de instalação de dependências. Leia os avisos apresentados
  e siga a política de segurança do projeto para aprová-los.
- Este processo corrige dependências; não substitui revisão de código, análise de uso em
  produção nem atualização regular do framework.
- Os relatórios técnicos da execução foram mantidos no diretório de sessão do Copilot;
  os arquivos de código alterados neste repositório são `package.json`,
  `package-lock.json` e este `relatorio.md`.
