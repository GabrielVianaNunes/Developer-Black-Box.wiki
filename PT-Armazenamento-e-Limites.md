# Armazenamento e Limites

[English](Storage-and-Limits) · [Início](PT-Inicio)

## Onde ficam os dados

`%LOCALAPPDATA%\DeveloperBlackBox\`, fora do repositório e fora da pasta de instalação. Guarda a gravação cifrada, o banco de incidentes e
a pasta `exports`. Desinstalar **não** apaga: use **Excluir tudo** na aba Armazenamento antes, ou apague a pasta você mesmo.

## A aba Armazenamento

- **Espaço usado**, em segmentos, e quantos estão preservados como evidência.
- **Retenção:** o limite de tamanho (MB) e por quanto tempo guardar (horas). Padrões: **256 MB e 24 h**; os limites que você pode definir
  vão até **10 GB e 30 dias**.
- **Integridade:** *Verificar integridade* confere a autenticação de cada segmento e a cadeia de hashes entre eles.
- **Excluir atividade / Excluir tudo:** remove a atividade gravada. A evidência de incidentes só sai quando você pede tudo.

## Nada cresce sem teto

| O quê | Limite |
|---|---|
| Atividade gravada | O limite de tamanho e a idade máxima acima |
| Evidência de incidentes | No máximo **50% da cota**. Passou disso, saem os incidentes **automáticos** mais antigos que você nunca tocou (ainda "novo" ou "descartado") e sem anotação. Incidentes manuais, em investigação ou resolvidos, e qualquer incidente com anotação nunca saem sozinhos |
| Arquivos exportados | Os 30 arquivos mais novos e 100 MB em `exports`; só arquivos chamados `incident-*.json` são considerados |
| Histórico de mudanças de configuração | As últimas 1.000 mudanças (só a configuração e o tipo de mudança) |
| Registro de segmentos removidos | Compactado automaticamente |
| Atualizações baixadas | Só fica o instalador que está sendo instalado |
| Dados de saúde do sistema | Cerca de 0,115 MB por dia depois de selado; dentro dos mesmos limites de retenção |

Antes destes limites, a evidência preservada podia encher a cota e parar a gravação. Agora o orçamento deixa espaço para a gravação
contínua.

## Quando a cota está cheia

Se a cota fica completamente ocupada por evidência que você escolheu manter (incidentes manuais ou com anotação), o gravador recusa novos
eventos em vez de descartar em silêncio o que acabou de gravar. Apague incidentes de que não precisa mais, ou aumente o limite na aba
Armazenamento.

## Para quem compila o projeto

A pasta `target` do Rust pode ser recriada e chegar a dezenas de GB (já chegou a uns 55 GB). As compilações de depuração não têm símbolos
de depuração nem cache incremental; `npm run space` mostra os tamanhos, `npm run clean` apaga `target`, `dist` e backups antigos do grafo,
e `npm run build` apaga `target` sozinho quando passa de 8 GB (`BB_TARGET_LIMIT_GB` muda o limite). Veja [Contribuindo](PT-Contribuindo).
