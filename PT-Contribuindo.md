# Contribuindo

[English](Contributing) · [Início](PT-Inicio)

O código é público para estudo e uso não comercial, sob a licença
[PolyForm Noncommercial 1.0.0](https://github.com/GabrielVianaNunes/Developer-Black-Box/blob/main/LICENSE). Sugestões e relatos de bugs são
bem-vindos como [issues](https://github.com/GabrielVianaNunes/Developer-Black-Box/issues).

## Regras que sempre valem

1. **Privacidade em primeiro lugar.** Nenhum campo de texto livre no modelo de eventos, e todo evento passa pela Guarda de Privacidade.
   Uma mudança que grava algo novo precisa de uma revisão de privacidade declarada.
2. **Só dados sintéticos**, em testes, fixtures, capturas, issues e pull requests. O repositório é público. O `npm run check:repo`
   rejeita arquivos sensíveis, segredos e fixtures que pareçam dados reais (nomes de computador ou usuário, e-mails, endereços MAC,
   números de série).
3. **Git Flow**, exatamente:
   - `feature/*` e `bugfix/*` saem da `develop` e voltam para ela por **pull request**; o check **Tests** é obrigatório.
   - `release/x.y.z` sai da `develop` e vai para o `main` por pull request; depois a tag `vX.Y.Z`, depois um back-merge para a `develop`.
   - `hotfix/*` sai do `main`.
   - Ninguém faz push direto na `develop` nem no `main`. Uma branch só é apagada depois que o pull request dela foi mergeado.
4. **Releases são decididas e publicadas só pelo mantenedor.** São construídas pelo CI a partir de um commit marcado e assinadas pelo
   mantenedor.

## Compilar

Requisitos: Windows 11, [Rust](https://rustup.rs) com o Visual Studio Build Tools (C++), Node 22+ e WebView2 (incluído no Windows 11).

```bash
npm install
npx tauri build                       # instalador em target/release/bundle/nsis/
npm run build && cargo build -p bb-app --release --features tauri/custom-protocol   # só o executável
```

## Testar

```bash
cargo fmt --all -- --check         # formatação (rustfmt.toml: 140 colunas); `cargo fmt --all` corrige
cargo test --workspace --locked    # todos os testes de Rust, inclusive tests/privacy/
npm test                           # scripts de segurança do repositório, i18n, README e guia
npm run check:repo                 # nenhum arquivo sensível rastreado + detector de segredos + higiene de fixtures
npm run build && npm run test:ui   # testes de interface num navegador real, com backend simulado
node scripts/version.mjs check     # todos os arquivos concordam com a versão
```

- Os testes de privacidade usam **só dados sintéticos** e cobrem, entre outras coisas: pausa manual, retomada que respeita a Guarda,
  apps excluídos, autorizações temporárias, cifra em disco, exportação com refiltragem, recuperação após queda e a ausência de
  bibliotecas de rede no núcleo.
- Para a saúde da máquina há fixtures sintéticas em `tests/fixtures/health/`, uma para cada regra da lista fixa de eventos.
- Um bom hábito: depois de escrever uma regra, **quebre-a de propósito** e confirme que algum teste falha. Um teste que não pega a quebra
  é um teste fraco.

## Textos, idiomas e documentação

- Todo texto visível ao usuário existe em **inglês e português do Brasil** (`src/i18n/en.ts` e `pt-BR.ts`); um teste exige as mesmas
  chaves.
- Atualize o [CHANGELOG](https://github.com/GabrielVianaNunes/Developer-Black-Box/blob/main/CHANGELOG.md) (`## [Unreleased]`) e o README
  (EN e PT) quando o usuário puder ver a mudança. Uma mudança que o usuário percebe ganha um passo no conteúdo de "Novidades" da versão.
- Identificadores de código e nomes de testes ficam em inglês; os comentários explicam o *porquê*.

## Estrutura

```
crates/bb-core       eventos, máquina de estados, Guarda de Privacidade e autorizações do modo de teste
crates/bb-recorder   gravação cifrada em segmentos, cadeia de hashes, retenção, recuperação
crates/bb-collector  processos, métricas, contexto do Windows, Event Log, fontes de saúde, início com o Windows
crates/bb-store      SQLite (incidentes, anotações, configurações) com campos sensíveis cifrados
crates/bb-query      consultas somente leitura e exportação refiltrada
crates/bb-engine     ciclo de coleta, incidentes, configurações, exportação e limites de espaço
crates/bb-update     verificação opcional de atualização (único código de rede, via WinHTTP do Windows)
crates/bb-tray       ícone, textos e regras do menu da bandeja
src-tauri            aplicação Tauri (bandeja, janela e comandos)
src                  interface React + TypeScript (src/i18n: inglês e português)
tests/privacy        testes de privacidade e segurança (dados sintéticos)
scripts              verificações de segurança do repositório, ferramentas de versão e de espaço
```

## Espaço em disco do projeto

A pasta `target` do Rust pode ser recriada e chegar a dezenas de GB. Use `npm run space` para ver os tamanhos e `npm run clean` para apagar
`target`, `dist` e backups antigos do grafo. O `npm run build` apaga `target` sozinho quando passa de 8 GB (`BB_TARGET_LIMIT_GB` muda o
limite).

## Checklist do pull request

- [ ] Git Flow seguido; o PR referencia a issue (`Closes #N`).
- [ ] Testes adicionados (e a regra quebrada de propósito para provar que eles pegam).
- [ ] Textos nos dois idiomas; README e CHANGELOG atualizados quando visível.
- [ ] Só dados sintéticos; `npm run check:repo` passa.
- [ ] Uma nota curta sobre **privacidade e segurança** na descrição, e o que **não** foi possível verificar.
