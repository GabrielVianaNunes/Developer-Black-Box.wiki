# Incidentes e Exportação

[English](Incidents-and-Export) · [Início](PT-Inicio)

Um **incidente** é um momento que vale investigar, guardado junto com a **evidência da janela ao redor dele**. A evidência é mantida mesmo
quando a retenção normal a teria removido.

## O que abre um incidente

| Tipo | Quando |
|---|---|
| Manual | Você clica em capturar no app |
| CPU sustentada | Um programa com 90% ou mais de CPU em 3 amostras seguidas |
| Memória alta | Um programa acima de uns 4 GB |
| Saída inesperada (falha) | O Windows registrou uma falha de aplicativo |
| Travamento do aplicativo | O Windows registrou um travamento |
| Desligamento inesperado, tela azul, erro de hardware | Dos eventos de [Saúde do Sistema](PT-Saude-do-Sistema) |
| Redução térmica sustentada (throttling) | O limite térmico fica abaixo de 100% sob carga |

O mesmo tipo de incidente para o mesmo programa não se repete dentro de um intervalo (5 minutos por padrão; mais curto ou mais longo
para algumas fontes), então um laço de falhas não inunda a lista.

## Evidência

- Cada incidente preserva os **60 s antes** e os **30 s depois** (incidentes de saúde olham para trás até onde a condição começou, até
  8 dias).
- Um incidente preservado assim não pode ser removido pela retenção, mas a evidência tem um **orçamento**: no máximo 50% da cota de
  armazenamento. Passou disso, saem os incidentes *automáticos* mais antigos que você nunca tocou e sem anotação. Incidentes manuais, em
  investigação ou resolvidos, e qualquer incidente com anotação nunca saem sozinhos (veja [Armazenamento e Limites](PT-Armazenamento-e-Limites)).
- Uma captura manual com a gravação pausada só preserva o que já existia: nunca coleta nada novo.
- Programas excluídos nunca criam incidentes.

## Trabalhando num incidente

- **Estado:** novo, investigando, resolvido ou descartado.
- **Anotações:** texto livre escrito por **você**, cifrado no banco, **nunca exportado**.
- **Copiar resumo:** coloca um texto curto na área de transferência (e o mostra para você conferir) para colar num relato de bug: tipo,
  horário, versão do app e do Windows, eventos de saúde próximos e a última amostra de desempenho. É montado a partir da mesma exportação
  refiltrada, então nunca tem suas anotações, nomes de usuário ou computador, caminhos ou textos de mensagens, e só cita o programa se a
  exportação citaria.
- **Notificação (opcional, desligada por padrão):** aba Privacidade, **Avisar quando um incidente abrir sozinho**. Uma notificação do
  Windows diz **só o tipo**, nunca o nome de um programa nem dado gravado. Ela espera enquanto um navegador ou gerenciador de senhas
  está em primeiro plano, é descartada numa pausa manual ou após 30 minutos, e clicar nela não abre o app.

## Exportação

Uma exportação é um arquivo JSON, gravado em `%LOCALAPPDATA%\DeveloperBlackBox\exports`:

- Ela aplica **de novo** as regras de privacidade de hoje: programas excluídos ou protegidos depois da gravação são removidos, e eventos
  de origem não identificável são descartados. Diz quantos foram descartados, nunca quais.
- **Nunca inclui anotações**.
- Leva a **saúde da máquina na janela do incidente**: eventos de saúde do Windows, mudanças de inventário, energia e amostras de
  desempenho. Cada linha é conferida de novo contra conjuntos fechados (chaves exatas, listas fixas, números dentro da faixa); o resto é
  descartado. As amostras de desempenho só entram se os contadores estão ligados no momento da exportação.
- O arquivo simples **não é cifrado** (o app avisa antes de exportar). Para protegê-lo, use **Exportar com senha**.

### Exportar com senha

Grava o mesmo documento cifrado com uma senha que você escolhe naquele momento (pelo menos 8 caracteres, digitada duas vezes):
`incident-<id>-<horário>.protected.json`. O texto legível nunca toca o disco.

- Só primitivas padrão: a chave sai da senha por **Argon2id** (64 MiB, 3 passes, 1 faixa, sal aleatório) e o conteúdo é cifrado e
  autenticado com **AES-256-GCM**.
- **Não há recuperação.** O app não guarda a senha em lugar nenhum, então uma senha esquecida significa que ninguém abre o arquivo. Senha
  errada e arquivo danificado dão o mesmo erro de propósito.
- Os custos lidos de um arquivo são limitados, para um arquivo hostil não fazer o leitor gastar gigabytes.
- A senha é usada exatamente como digitada (UTF-8, sem normalização Unicode).

### Formato

`format: "developer-blackbox-export/2"` com `format`, `exportedAtUtcMs`, `incident`, `events`, `droppedEvents`, `notesIncluded` (sempre
`false`) e `health` (`fromUtcMs`, `toUtcMs`, `events`, `dropped`, `truncated`; no máximo 5.000 linhas, mantendo as mais próximas do
incidente). Arquivos protegidos usam `developer-blackbox-export-protected/1`. O nome do arquivo é gerado a partir do id e do horário,
nunca de dados do incidente.

Veja também: [Guarda de Privacidade](PT-Guarda-de-Privacidade), [Saúde do Sistema](PT-Saude-do-Sistema).
