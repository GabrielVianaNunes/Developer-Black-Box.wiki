# Saúde do Sistema

[English](System-Health) · [Início](PT-Inicio)

![Aba Saúde do sistema com dados de exemplo](https://github.com/GabrielVianaNunes/Developer-Black-Box/blob/main/assets/readme-images/health-pt.png?raw=true)

*Só dados de exemplo.*

Além do que os programas fazem, o app pode registrar sinais sobre a **própria máquina**, para ajudar a investigar falhas, travamentos e
lentidão. Segue as mesmas regras do resto: **esquema fechado** (só números, códigos e nomes fixos), **tudo pela Guarda de Privacidade**,
**sem direitos de administrador**, **local e cifrado**, e **a pausa manual sempre vence**.

## O que é lido

| Fonte | O quê | Como |
|---|---|---|
| Log de eventos do Windows | Uma **lista fixa** de eventos do log `System` (abaixo) | API de eventos do Windows, só leitura; só a categoria, o ID do evento e um número são guardados |
| Inventário e mudanças | Versão e data da BIOS, UEFI ou legado, Secure Boot, build do Windows, quantos dispositivos têm código de problema de driver | Valores do registro legíveis por usuários comuns e códigos de problema dos dispositivos. Só as **mudanças** entre duas leituras são gravadas |
| Energia e bateria | Na tomada ou na bateria, % de carga | `GetSystemPowerStatus`. Sem bateria: a fonte aparece como *indisponível* |
| Contadores de desempenho | A cada ~30 s: zona térmica mais quente e limite térmico, carga da CPU, desempenho e frequência, memória comprometida e disponível, falhas de página, latência e tempo ocupado do disco, erros de rede (um total), uso 3D da GPU | Contadores de desempenho do Windows (PDH), com nomes em inglês para se comportar igual num Windows em português |

### A lista fixa de IDs de eventos

| Categoria | Provedor e ID | Número guardado |
|---|---|---|
| Desligamento inesperado | Kernel-Power 41; EventLog 6008 | o código de verificação (só o 41) |
| Tela azul | WER-SystemErrorReporting 1001 | o código de parada |
| Erro de hardware | WHEA-Logger 1, 17, 18, 19, 20, 47 | nenhum |
| Reinício do driver de vídeo | Display 4101 | nenhum |
| Erro de disco | disk 7, 11, 51, 153 | nenhum |
| Erro do sistema de arquivos | Ntfs 55, 98, 140 | nenhum |
| Serviço encerrou sem querer | Service Control Manager 7031, 7034 | a contagem de falhas (nunca o nome do serviço) |
| Falha ao instalar atualização | WindowsUpdateClient 20 | o código do erro (nunca o título da atualização) |
| Suspensão e retomada | Kernel-Power 42, 107 | o estado de energia de destino / nenhum |

Se algo não pode ser lido na sua máquina (sem bateria, sem zona térmica, contador inexistente), aparece como **indisponível** na aba
Saúde do sistema. Isso nunca é um alarme e nunca conta como "seguro" nem como problema.

## O que nunca é gravado

- O **texto das mensagens de eventos do Windows** (podem conter caminhos e nomes de usuário): só o ID, a categoria e um número.
- **Números de série, UUIDs, endereços MAC, SSIDs e endereços IP**, e o modelo da máquina.
- **Nomes de usuário, computador, serviço, adaptador de rede e dispositivo**, e caminhos de pastas.
- Qualquer coisa **por programa, por usuário ou por conexão**: os contadores são totais do sistema.
- Informação de localização ou de rede.

## Quando grava, e como desligar

- **Durante um bloqueio de privacidade**, os dados de saúde **são** gravados (não dependem do programa em primeiro plano). A **pausa
  manual sempre vence**: nada é lido durante a pausa, e o que o Windows registrou numa pausa nunca é gravado depois.
- **Quatro interruptores** na aba Privacidade, todos ligados por padrão: **Ler eventos de saúde do Windows**, **Registrar mudanças do
  inventário da máquina**, **Registrar energia e bateria** e **Registrar contadores de desempenho do sistema**. Desligar um o para na
  hora, e o que aconteceu enquanto estava desligado nunca é lido depois. Desligar um interruptor não apaga o que já foi gravado: use
  **Armazenamento > Excluir atividade** para isso.
- Enquanto o **modo de teste** está coletando porque um programa autorizado está em primeiro plano, a coleta de saúde também espera,
  porque nesse modo nada fora do programa autorizado é coletado.
- Exportar um incidente inclui os dados de saúde da janela dele, conferidos de novo contra as regras de hoje.

## Incidentes automáticos e a aba

A aba **Saúde do sistema** mostra o estado de cada fonte (OK, atenção ou indisponível), uma linha do tempo, mudanças de inventário e o que
*não* é monitorado. Telas azuis, desligamentos inesperados, erros de hardware e redução térmica sustentada abrem incidentes sozinhos
(veja [Incidentes e Exportação](PT-Incidentes-e-Exportacao)).

## O que não enxerga sem direitos de administrador

Isto exige administrador, um componente elevado separado ou um driver do fabricante, então **não** faz parte do app:

- saúde do disco (SMART/NVMe: desgaste, temperatura, horas ligado);
- o chip TPM;
- o canal `WHEA-Logger/Operational` (só os eventos acima são lidos);
- temperatura por núcleo, ventoinhas e tensões;
- desgaste da bateria (capacidade de projeto x carga cheia).

Bibliotecas que carregam um **driver de kernel** para ler sensores não serão usadas: exigem administrador, têm histórico de
vulnerabilidades e costumam ser sinalizadas por antivírus.

## O que foi conferido num Windows real

A lógica portátil é testada a cada mudança com dados sintéticos. Num notebook real com Windows 11 também foi conferido: a fonte do log
de eventos devolveu os eventos da lista que tinham acontecido ali (as contagens bateram com as ferramentas do próprio Windows);
inventário, energia e contadores de desempenho devolveram números plausíveis; e, no app em execução, os dados de saúde continuaram sendo
gravados com um bloqueio de privacidade, pararam com a pausa manual e com o interruptor desligado, e uma exportação levou os números de
saúde.

**Não foi conferido**, porque não aconteceu naquela máquina: os IDs de desligamento inesperado, tela azul, WHEA, reinício do driver de
vídeo, falhas de NTFS e de serviços (cobertos só por XML sintético escrito a partir da documentação da Microsoft), o contador de erros de
rede (só leu 0) e outros equipamentos (um desktop sem bateria, outras GPUs). Uma fonte que não se comportar como esperado aparece como
indisponível, em vez de inventar um valor.

## Custo

Cerca de **0,115 MB por dia** depois de selado, até cerca de 1 MB por dia enquanto o journal atual está aberto. O limite de armazenamento
e a retenção valem como sempre (veja [Armazenamento e Limites](PT-Armazenamento-e-Limites)).
