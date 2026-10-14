# Atualizações e Releases

[English](Updates-and-Releases) · [Início](PT-Inicio)

## Verificando atualizações

Atualizar é **opcional e nunca automático**. Na aba Privacidade:

- **Verificar atualizações automaticamente** vem **desligado por padrão**. **Verificar agora** confere uma vez.
- Uma verificação é uma requisição HTTPS às Releases do GitHub deste projeto. Leva só o nome e a versão do app. Nada mais é enviado.
- Nada é baixado até você clicar em **Baixar atualização**, e nada é instalado até você clicar em **Instalar e reiniciar**.

## O que o app verifica

Antes de um instalador poder ser executado, o app confere:

1. o **SHA-256** dele contra o valor publicado, e
2. uma **assinatura digital** amarrada à versão, para que um instalador antigo não possa ser apresentado como um mais novo.

Um instalador que não passa na verificação é descartado. Só o instalador que está sendo instalado fica no disco. O download usa a pilha
HTTPS do próprio Windows (nenhuma biblioteca de rede de terceiros), e um teste falha se outro código abrir uma conexão.

## Instalando uma Release à mão

1. Vá à [página de Releases](https://github.com/GabrielVianaNunes/Developer-Black-Box/releases) e baixe
   `Developer-Black-Box_<versão>_x64-setup.exe` e `SHA256SUMS.txt`.
2. Compare o hash:

```powershell
(Get-FileHash ".\Developer-Black-Box_<versão>_x64-setup.exe" -Algorithm SHA256).Hash.ToLower()
```

3. Execute o instalador. O SmartScreen pode avisar porque o instalador não é assinado com certificado de assinatura de código do Windows
   (veja [Primeiros Passos](PT-Primeiros-Passos)).

O instalador continua usando a pasta em que você instalou. Depois de atualizar, uma janela de **Novidades** aparece uma vez.

## Versões

O projeto segue o [Versionamento Semântico](https://semver.org/lang/pt-BR/). Cada versão é descrita no
[CHANGELOG](https://github.com/GabrielVianaNunes/Developer-Black-Box/blob/main/CHANGELOG.md), e cada página de Release traz as mesmas notas.

As Releases são construídas pelo CI do projeto a partir de um commit marcado no `main`, e depois assinadas pelo mantenedor. Publicar uma
versão sempre depende da decisão explícita do mantenedor.

## Ícone antigo depois de atualizar?

Veja [Problemas e Perguntas Frequentes](PT-Problemas-e-Perguntas).
