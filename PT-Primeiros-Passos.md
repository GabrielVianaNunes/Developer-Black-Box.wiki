# Primeiros Passos

[English](Getting-Started) · [Início](PT-Inicio)

## Requisitos

Windows 11. Mais nada: o instalador **não precisa de direitos de administrador** e instala só para o seu usuário. (Para compilar a partir
do código, veja [Contribuindo](PT-Contribuindo).)

## Instalar

1. Baixe `Developer-Black-Box_<versão>_x64-setup.exe` da
   [Release mais recente](https://github.com/GabrielVianaNunes/Developer-Black-Box/releases/latest) (e o `SHA256SUMS.txt` se quiser conferir).
2. Execute. **Mantenha a pasta sugerida**, `%LOCALAPPDATA%\Programs\Developer Black Box`: é o padrão e a que sabidamente funciona bem,
   inclusive com o ícone do programa.
3. Você pode escolher outra pasta sua (por exemplo `C:\Users\<você>\Apps\Developer Black Box`). O instalador recusa pastas que sabidamente
   não funcionam: Program Files (exige administrador) e pastas diretamente dentro de `AppData\Local` ou `AppData\Roaming` (o Windows
   mostrou um ícone genérico ali num PC de teste). As atualizações continuam usando a pasta em que você instalou.
4. O instalador **não é assinado com certificado de assinatura de código do Windows**, então o SmartScreen pode avisar "O Windows
   protegeu seu computador". É esperado num projeto pessoal: escolha **Mais informações > Executar assim mesmo** se confiar no arquivo.
   Para confirmar que é o mesmo arquivo da Release, compare o hash:

```powershell
(Get-FileHash ".\Developer-Black-Box_<versão>_x64-setup.exe" -Algorithm SHA256).Hash.ToLower()
```

O resultado deve ser igual à linha desse arquivo em `SHA256SUMS.txt`. Cada Release também é assinada digitalmente, e o próprio app confere essa assinatura antes de instalar
uma atualização (veja [Atualizações e Releases](PT-Atualizacoes-e-Releases)).

## Primeira execução

- O app **começa pausado**: nada é gravado até você clicar em **Retomar gravação** (ou ligar **Iniciar a gravação quando o app abrir**
  na aba Privacidade).
- Um guia curto abre na primeira vez (6 passos). Dá para pular e reabrir pelo botão **?**. Os exemplos são inertes e usam dados
  inventados.
- O idioma acompanha o do Windows e pode ser trocado a qualquer momento no topo da janela.
- O ícone fica na bandeja. Fechar a janela não encerra o app: use **Sair** no menu da bandeja.

## Abrir com o Windows (opcional)

Na aba Privacidade, o app pode iniciar escondido na bandeja quando o Windows inicia. Nesse caso ele sempre começa **pausado**.

## Atualizar

Atualizar é opcional e nunca automático. Veja [Atualizações e Releases](PT-Atualizacoes-e-Releases). Depois de atualizar, uma janela de
**Novidades** aparece uma vez; você pode desligá-la ou vê-la de novo na aba Privacidade.

## Desinstalar

Use **Aplicativos instalados** do Windows. Seus dados gravados **não** são apagados: use **Excluir tudo** na aba Armazenamento antes de
desinstalar, ou apague a pasta `%LOCALAPPDATA%\DeveloperBlackBox`.

## Em seguida

- [Guarda de Privacidade](PT-Guarda-de-Privacidade): o que é gravado e o que nunca é.
- [Regras de Privacidade](PT-Regras-de-Privacidade): escolha quais programas ficam de fora.
- [Problemas e Perguntas Frequentes](PT-Problemas-e-Perguntas)
