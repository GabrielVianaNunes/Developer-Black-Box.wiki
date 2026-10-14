# Guarda de Privacidade

[English](Privacy-Guard) · [Início](PT-Inicio)

![Aba Privacidade com regras de exclusão de exemplo](https://github.com/GabrielVianaNunes/Developer-Black-Box/blob/main/assets/readme-images/privacy-rules.png?raw=true)

*Só dados de exemplo. Nada aqui foi gravado de um computador real.*

## O que o app grava

Fatos técnicos sobre **processos**: quando um começa e termina, uso de CPU e memória, falhas e travamentos (lidos do log de eventos do
Windows) e, opcionalmente, alguns números sobre a própria máquina (veja [Saúde do Sistema](PT-Saude-do-Sistema)).

## O que nunca grava

Senhas, texto digitado, conteúdo de páginas, formulários e requisições, títulos de janela, URLs, caminhos de arquivos e linhas de comando.
Não existe campo no modelo de dados que pudesse guardá-los.

## Como isso é garantido

- **Esquema fechado.** Um evento tem só campos numéricos, o id do processo e o **nome do executável**. Não há campo de texto livre, então
  não há onde um segredo caiba.
- **Tudo passa pela Guarda de Privacidade** antes de chegar ao gravador. O tipo de evento válido só pode ser criado pela Guarda.
- **Falha fechada.** Se a Guarda não consegue saber se é seguro gravar (detector indisponível, primeiro plano desconhecido), ela não grava.
  Ausência de sinal nunca é tratada como "seguro". Ela avalia o contexto o tempo todo, inclusive durante a pausa manual.
- **A pausa manual sempre vence.** Retomar nunca contorna a Guarda.
- **Sem reconstrução.** O que acontece durante uma pausa ou um bloqueio de privacidade nunca é gravado depois, inclusive falhas que o
  Windows registrou nesse intervalo. A única exceção são os eventos de saúde do sistema: se o app foi *fechado* (não pausado) depois de uma
  execução que terminou gravando, o log do Windows desse intervalo fechado (até 7 dias) é lido uma vez na próxima abertura, para um
  desligamento inesperado registrado no boot seguinte não se perder.
- **Cifrado em repouso.** Eventos e os campos sensíveis do banco usam AES-256-GCM e ficam presos à sua conta do Windows. O conteúdo apagado é
  sobrescrito no arquivo.
- **Exportação refiltrada.** Um incidente exportado aplica de novo as regras de privacidade de hoje e nunca inclui suas anotações. Veja
  [Incidentes e Exportação](PT-Incidentes-e-Exportacao).
- **Sem nuvem e sem telemetria.** O núcleo não tem biblioteca de rede. O único acesso à rede é o recurso opcional de atualização (veja
  [Atualizações e Releases](PT-Atualizacoes-e-Releases)), e um teste falha se outro código abrir uma conexão.

## Quando a Guarda suspende a gravação

| Situação | Resultado |
|---|---|
| Um aplicativo *protegido* está em primeiro plano (navegadores e gerenciadores de senhas, por padrão) | Gravação suspensa enquanto ele estiver na frente |
| A sessão do Windows está bloqueada | Suspensa |
| Não é possível determinar o primeiro plano | Suspensa (falha fechada) |
| Você pausou manualmente | Pausada até você retomar |
| Modo de teste autorizado para um navegador | Só os dados técnicos daquele programa são coletados, por tempo limitado |

Depois de uma mudança de contexto, a Guarda espera uma curta **janela de estabilidade** (5 s por padrão, ajustável na aba Privacidade)
antes de gravar.

## Limitações (ditas com franqueza)

- Uma queda de energia ou um travamento do Windows pode perder os últimos eventos ainda no cache do disco (uma falha só do app não perde nada).
- Processos protegidos ou elevados não são vistos.
- A proteção depende da sua conta do Windows: quem usa a sua conta aberta consegue ler os dados.
- Um arquivo exportado **não é cifrado**, a menos que você escolha **Exportar com senha**.
- Metadados como o número de incidentes e seus horários ficam no banco sem cifra (só nomes de apps, anotações e configurações são cifrados).
- A detecção de contexto sensível é por aplicativo em primeiro plano, não por campo de senha.
- Os dados de saúde do sistema não incluem o que exige administrador (veja [Saúde do Sistema](PT-Saude-do-Sistema)).

Veja [Regras de Privacidade](PT-Regras-de-Privacidade) para ajustar o que fica de fora.
