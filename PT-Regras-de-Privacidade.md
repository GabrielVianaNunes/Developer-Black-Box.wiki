# Regras de Privacidade

[English](Privacy-Rules) · [Início](PT-Inicio)

Tudo isto fica na aba **Privacidade**. Existem duas listas, e elas fazem coisas diferentes. As mudanças só valem depois de clicar em
**Aplicar**; até lá, uma barra no topo de qualquer aba avisa que há alterações de privacidade não salvas (com **Aplicar** e
**Descartar**), e o rascunho sobrevive à troca de aba.

## Protegidos x exclusões: a única diferença para lembrar

| | **Aplicativos protegidos** | **Regras de exclusão** |
|---|---|---|
| O que faz | **Pausa TUDO** enquanto aquele programa está em primeiro plano: nada é gravado, nem de outros programas | Deixa de fora **só aquele programa**; todo o resto continua sendo gravado |
| Uso típico | Um gerenciador de senhas, um banco, um navegador | Um app de conversa, uma ferramenta barulhenta, algo que você simplesmente não quer no registro |
| Como desfazer | Remover da lista (isso reduz a proteção) | Remover a regra com × |

Um aplicativo protegido pode receber uma **autorização temporária e revogável** para testes (veja [Modo de teste](#modo-de-teste)). Uma
exclusão sempre vence uma autorização.

## Escolhendo programas (sem digitar)

Os programas são escolhidos numa busca, nunca digitados, então não há o que errar:

- **Programas em execução** e **programas instalados** (da lista de instalados do Windows e dos atalhos do Menu Iniciar), com os nomes
  que você conhece.
- **Apps da Microsoft Store** instalados para o seu usuário, mesmo fora de execução, com o nome amigável (por exemplo, o app de desktop do
  WhatsApp aparece como WhatsApp). Só o nome do executável é guardado, nunca caminho de pasta nem dados de conta.
- **Procurar arquivo...** abre o seletor de arquivos do Windows; só o *nome* do `.exe` é guardado.
- **Detectar o app em primeiro plano:** escolha, espere alguns segundos (de 1 a 15 s, você decide) enquanto traz o outro programa para a
  frente, e o app lê o nome do programa em primeiro plano, do mesmo jeito que a Guarda. Mostra só o nome do executável. Nada é salvo nem
  enviado.

A lista é montada no seu PC quando você a abre, fica só na memória, e nada sai do computador.

## Regras de exclusão por tipo de evento

Para cada programa excluído você escolhe **o que ainda é gravado**. Por padrão, **nada**: o programa inteiro fica de fora. Marcar uma
caixa é uma escolha consciente de gravar mais:

| Opção | O que grava |
|---|---|
| Início e fim | Quando o programa começa e termina |
| CPU e memória | Uso de recursos (precisa de início e fim, porque o início é o que carrega o nome do programa) |
| Falhas e travamentos | Falhas que o Windows registrou para o programa |

Para voltar a gravar tudo, remova a regra com ×.

### Excluir também o que ele inicia

Numa regra que exclui o programa **por inteiro**, marque **Excluir também os programas que ele inicia**. É assim que se deixam de fora
apps construídos sobre WebView2 ou Electron (por exemplo, os processos `msedgewebview2.exe` auxiliares de um app de conversa): eles e os
filhos deles nunca são gravados (início, CPU e memória, fim). Detalhes que valem saber:

- A árvore é recalculada a cada ciclo a partir da lista completa de processos. Um filho só conta se começou **depois** do pai, então um id
  de processo reaproveitado nunca herda a exclusão; um filho continua excluído mesmo que o pai saia.
- Um programa com o mesmo nome que outra coisa iniciou continua sendo gravado.
- Só existe para exclusão por inteiro, nunca para uma que ainda grava algo.
- Os registros de falha e travamento só trazem o nome do programa, então não dá para ligá-los a uma árvore.

## Apps do Windows (UWP) e hospedeiros

Em apps do Windows como a Calculadora ou as Configurações, a janela em primeiro plano é do hospedeiro de janelas do Windows
(`ApplicationFrameHost.exe`). O app procura o app de verdade por trás do hospedeiro, então uma regra de protegido para esse app funciona.
Se o app de verdade não puder ser identificado (ou forem achados dois apps diferentes), o programa em primeiro plano é tratado como
**desconhecido** e a gravação é suspensa, nunca como o hospedeiro.

Adicionar um **hospedeiro** amplo (como `msedgewebview2.exe`) a *Protegidos* mostra um aviso: ele pausaria a gravação sempre que qualquer
app construído sobre ele estivesse em primeiro plano, o que pode ser muito mais do que você espera. Para deixar um único programa de fora,
use uma regra de exclusão.

## Regras em vigor

A **Visão Geral** tem um cartão, **Regras de privacidade em vigor**: quantos aplicativos protegidos há e cada regra de exclusão, com o
tipo, se inclui o que o programa inicia e **quantas vezes deixou algo de fora desde que o app abriu**. O contador é só um número por
regra, guardado na memória, zera quando o app fecha e some quando a regra é removida. Nunca guarda nomes, títulos nem conteúdo.

## Modo de teste

O cartão **Aplicações autorizadas para testes** permite autorizar, por tempo limitado (de 1 minuto a 8 horas), a coleta de dados
técnicos de um programa protegido, como um navegador, para você testar uma aplicação web sua. Você escolhe o que pode ser coletado
(métricas de processo, falhas e travamentos). Enquanto está ativo, nada fora do programa autorizado é coletado. Conteúdo de páginas,
formulários e requisições nunca são gravados. Dá para revogar a qualquer momento.

## Tudo é registrado, sem nomes

A aba Privacidade também mostra o **histórico de mudanças**: qual configuração mudou e o tipo de mudança, nunca os nomes dos programas.

Veja também: [Guarda de Privacidade](PT-Guarda-de-Privacidade), [Incidentes e Exportação](PT-Incidentes-e-Exportacao).
