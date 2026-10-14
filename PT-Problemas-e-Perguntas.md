# Problemas e Perguntas Frequentes

[English](Troubleshooting-and-FAQ) · [Início](PT-Inicio)

## Por que o ícone está vermelho? Por que nada está sendo gravado?

O ícone fica verde **só** quando a gravação está realmente ativa. A dica do ícone e a janela dizem por que não está:

| Motivo | O que fazer |
|---|---|
| Pausado manualmente (o app também **começa pausado**) | Clique em **Retomar gravação** no menu da bandeja ou na janela |
| Um aplicativo protegido está em primeiro plano (navegador, gerenciador de senhas) | Volta sozinho logo depois que você sai dele |
| A sessão está bloqueada, ou o primeiro plano não pôde ser determinado | Volta quando o contexto fica claro de novo (após uma curta janela de estabilidade) |
| Uma falha na coleta ou na gravação | Abra a janela; o motivo aparece |

## Um programa que excluí ou protegi continua sendo gravado

As regras só valem depois de clicar em **Aplicar**. Se uma barra avisa que há alterações de privacidade não salvas, aplique ou descarte.
Veja o cartão **Regras de privacidade em vigor** na Visão Geral para saber o que realmente vale e quantas vezes cada regra deixou algo
de fora.

Para apps construídos sobre WebView2 ou Electron (um app de conversa, por exemplo), marque **Excluir também os programas que ele
inicia** na regra; senão só o programa principal fica de fora. Veja [Regras de Privacidade](PT-Regras-de-Privacidade).

## Um app da Microsoft Store não está na lista

Os apps da Loja instalados para o seu usuário aparecem mesmo sem estar em execução. Se um estiver faltando, use **Detectar o app em
primeiro plano** (traga-o para a frente durante a contagem) ou **Procurar arquivo...**.

## O Windows avisa "O Windows protegeu seu computador"

É esperado: o instalador não é assinado com certificado de assinatura de código do Windows. Compare o hash com o `SHA256SUMS.txt` (veja
[Primeiros Passos](PT-Primeiros-Passos)) e escolha **Mais informações > Executar assim mesmo** se conferir.

## Ícone antigo depois de atualizar

O Windows guarda os ícones dos programas num cache. Se, depois de atualizar de uma versão antiga, o botão da barra de tarefas ou os
atalhos ainda mostrarem um ícone antigo, reinicie o Windows primeiro. Se persistir, reconstrua o cache de ícones (nada se perde; a barra de
tarefas pisca por alguns segundos), no PowerShell:

```powershell
taskkill /f /im explorer.exe
Remove-Item "$env:LOCALAPPDATA\Microsoft\Windows\Explorer\iconcache*" -Force
Start-Process explorer.exe
```

Ao atualizar de uma versão muito antiga, o instalador pode oferecer reiniciar o Explorer do Windows para você no fim; é opcional.

## Uma fonte de saúde aparece como "indisponível"

Não é erro: a fonte não existe nesta máquina (por exemplo, sem bateria) ou a última leitura falhou. Veja
[Saúde do Sistema](PT-Saude-do-Sistema).

## Esqueci a senha de um arquivo exportado

Não dá para recuperar. O app nunca guarda a senha. Exporte o incidente de novo pelo app, com uma senha nova.

## Como apago tudo?

Aba Armazenamento > **Excluir tudo**, e depois pause ou desinstale. Ou apague `%LOCALAPPDATA%\DeveloperBlackBox` com o app fechado.

## O disco está enchendo

O app tem teto para tudo o que grava (veja [Armazenamento e Limites](PT-Armazenamento-e-Limites)). Se você compila o projeto, a pasta
`target` do Rust é a causa de sempre: rode `npm run space` e `npm run clean`.

## Onde relato um problema?

Abra uma [issue](https://github.com/GabrielVianaNunes/Developer-Black-Box/issues). Num incidente, **Copiar resumo** dá um texto curto que é
seguro colar: não tem anotações, nomes nem caminhos. **Use só dados inventados** em tudo o que postar: o repositório é público.
