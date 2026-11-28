# Komorebi + YASB + WHKD para Windows

**Uma configuração de desktop tiling para Windows baseada em Komorebi, YASB, WHKD, AutoHotkey v2 e Raycast.**

Mantido por [Mapax](https://github.com/gceuterpe489-ctrl).

**Versão estável: V6.1.4** · [English README](./README.md) · [Guia em português](./GUIA_RAPIDO_PT_BR.md)

> Este repositório publica o par de instaladores estáveis V6.1.4. As versões V6.1.x posteriores foram experimentais e não fazem parte desta release estável.

## Visão geral

O projeto integra e configura ferramentas existentes para oferecer ao Windows um fluxo de trabalho com gerenciamento tiling, navegação por teclado e workspaces, inspirado em ambientes Linux. Ele não substitui o Windows nem redistribui os aplicativos de terceiros junto ao instalador: os componentes compatíveis são baixados e configurados por seus canais oficiais.

## Componentes

| Ferramenta | Função |
|---|---|
| [Komorebi](https://github.com/LGUG2Z/komorebi) | Gerenciador tiling de janelas e workspaces |
| [YASB](https://github.com/amnweb/yasb) | Barra de desktop, widgets e controles do sistema |
| [WHKD](https://github.com/LGUG2Z/whkd) | Daemon de atalhos para combinações simples com Alt |
| [AutoHotkey v2](https://www.autohotkey.com/) | Ponte de atalhos com modificadores e helper de retile após arraste/redimensionamento |
| [Raycast para Windows](https://www.raycast.com/windows) | Launcher e ferramentas de produtividade |
| [Nerd Fonts](https://github.com/ryanoasis/nerd-fonts) | Fontes e glifos de ícones |
| [Oh My Posh](https://github.com/JanDeDobbeleer/oh-my-posh) | Personalização do prompt |
| [Fastfetch](https://github.com/fastfetch-cli/fastfetch) | Exibição de informações do sistema |
| [Terminal-Icons](https://github.com/devblackops/Terminal-Icons) | Ícones de arquivos no PowerShell |
| [Windows Terminal](https://github.com/microsoft/terminal) | Aplicativo de terminal |

## Recursos

- Gerenciamento tiling com foco e operações de layout pelo teclado.
- Oito workspaces nomeados por monitor (`FOCUS`, `WEB`, `CODE`, `TERM`, `COMMS`, `FILES`, `MEDIA`, `TEMP`). Com dois monitores configurados, o perfil oferece oito workspaces `P-*` no principal e oito `S-*` no secundário.
- Ponte AutoHotkey v2 para combinações `Ctrl`, `Alt` e `Win`; a ordem física de pressionamento dos modificadores não importa.
- Helper leve de mouse que solicita um novo retile ao terminar um arraste/redimensionamento real de janela.
- Barras YASB com indicadores de workspace, informações do sistema, mídia, notificações e widgets configuráveis.
- Integração Raycast, temas, transparência, manutenção, reparo, diagnóstico e controle de inicialização.

O comportamento exato depende da versão do Windows, topologia dos monitores, versões dos componentes de terceiros e opções selecionadas no instalador.

## Downloads estáveis — V6.1.4

Escolha **um** instalador:

| Idioma | Instalador | Guia rápido |
|---|---|---|
| English | [English installer](./Mapax_Komorebi_YASB_Raycast_Interface_Installer_V6_1_4_ENGLISH.bat) | [English guide](./QUICK_GUIDE_EN.md) |
| Português (Brasil) | [Instalador em português](./Komorebi_YASB_WHKD_Raycast_Interface_Installer_V6_1_4_MAPAX.bat) | [Guia em português](./GUIA_RAPIDO_PT_BR.md) |

Os mesmos arquivos devem ser anexados à **Release V6.1.4** do GitHub para facilitar o download dos instaladores.

## Instalação

1. Baixe o instalador no idioma desejado.
2. Revise o arquivo `.bat` antes de executá-lo.
3. Clique com o botão direito e escolha **Executar como administrador**.
4. Selecione **`[1] Instalar / SMART REPAIR`** para a configuração recomendada.
5. Siga as instruções. Reinicie ou encerre a sessão somente se o instalador solicitar.

Conexão com a internet e WinGet / App Installer são recomendados para baixar dependências e verificar atualizações.

## Requisitos e compatibilidade

- Windows de 64 bits (x64/AMD64; compatibilidade ARM64 depende da disponibilidade de pacotes upstream compatíveis).
- Windows 10 21H2 ou posterior usando o perfil de compatibilidade legacy do instalador, ou uma versão suportada do Windows 11.
- Privilégios de administrador para instalar e configurar recursos do sistema.
- Acesso à internet para baixar dependências e verificar atualizações.
- WinGet / App Installer recomendado.

Windows 10 Home e Pro encerraram o suporte padrão em 14 de outubro de 2025. O perfil legacy do instalador não estende o suporte de segurança da Microsoft. Edições LTSC seguem seu próprio ciclo de vida.

### Ambiente de referência testado

O mantenedor confirmou a configuração V6.1.4 no Windows 10 Pro, build 19045, 64 bits, com dois monitores. Esse é um ambiente de referência, não uma garantia para todas as combinações de hardware e software.

## Workspaces padrão

| Índice | Workspace | Uso sugerido |
|---:|---|---|
| 1 | `FOCUS` | Trabalho geral |
| 2 | `WEB` | Navegadores e aplicativos web |
| 3 | `CODE` | Desenvolvimento |
| 4 | `TERM` | Terminais e linha de comando |
| 5 | `COMMS` | Comunicação |
| 6 | `FILES` | Gerenciamento de arquivos |
| 7 | `MEDIA` | Mídia e entretenimento |
| 8 | `TEMP` | Tarefas temporárias |

O monitor principal usa o prefixo `P-`; o secundário usa `S-`.

## Principais atalhos

| Atalho | Ação |
|---|---|
| `Alt + 1..8` | Alternar workspace no monitor em foco |
| `Ctrl + Alt + 1..8` | Focar o workspace correspondente no monitor secundário |
| `Ctrl + Alt + F1..F8` | Enviar a janela para um workspace do monitor atual, mantendo a origem em foco |
| `Ctrl + Alt + Win + F1..F8` | Enviar a janela para o workspace correspondente do monitor secundário |
| `Alt + H/J/K/L` | Mudar o foco entre janelas |
| `Ctrl + Alt + H/J/K/L` | Mover a janela na árvore do layout |
| `Alt + Q` | Fechar a janela em foco |
| `Alt + T` | Alternar entre flutuante e mosaico |
| `Alt + F` | Modo monocle |
| `Ctrl + Alt + R` | Reaplicar o mosaico |
| `Ctrl + Alt + Enter` | Promover a janela em foco |
| `Ctrl + Alt + PgUp/PgDn` | Ajustar a altura da área em foco |
| `Alt + ,` / `Alt + .` | Workspace anterior / próximo no monitor atual |
| `Ctrl + Alt + ,` / `Ctrl + Alt + .` | Enviar a janela para workspace anterior / próximo, mantendo a origem em foco |
| `Ctrl + Alt + O` | Recarregar a configuração do Komorebi |
| `Ctrl + Win + H/L` | Alternar para monitor anterior / próximo |
| `Ctrl + Win + Alt + H/L` | Mover a janela em foco entre monitores |
| `Alt + Space` | Abrir Raycast (atalho alternativo) |
| `Alt + I` | Mostrar/ocultar o overlay WHKD (atalhos simples com Alt) |

As combinações com múltiplos modificadores são gerenciadas pelo AutoHotkey v2 e podem ser pressionadas em qualquer ordem física. Nenhum atalho da interface usa `Alt + Shift` ou `Ctrl + Alt + Shift`, preservando a troca de idioma do teclado do Windows.

Consulte o [guia rápido em português](./GUIA_RAPIDO_PT_BR.md) ou o [guia em inglês](./QUICK_GUIDE_EN.md).

## Créditos e marcas

Este é um projeto independente de integração e configuração. As ferramentas upstream, seus nomes, marcas, autoria e licenças pertencem aos respectivos proprietários. Mapax não é afiliado nem endossado pelos projetos ou mantenedores upstream. Consulte a licença e os termos de cada projeto antes de redistribuir ou utilizar comercialmente.

## Solução de problemas

- Execute **SMART REPAIR** para verificar e reparar a configuração gerenciada.
- Use a seção de manutenção / diagnóstico do instalador para consultar o estado dos componentes e os logs.
- Ao abrir uma issue, inclua a versão do instalador, edição/build do Windows, erro exato e diagnóstico relevante, removendo caminhos pessoais ou outras informações privadas.
- Para problemas dentro de um aplicativo upstream, consulte também o rastreador oficial de issues do projeto correspondente.

Projeto e mantenedor: [github.com/gceuterpe489-ctrl](https://github.com/gceuterpe489-ctrl).

## Licença

Ainda não foi escolhida uma licença independente para o instalador e os scripts originais Mapax. Até que exista um arquivo `LICENSE`, todos os direitos sobre esses arquivos originais permanecem reservados ao autor; não presuma que estejam licenciados para redistribuição, modificação ou uso comercial. Os softwares de terceiros continuam sob suas respectivas licenças.
