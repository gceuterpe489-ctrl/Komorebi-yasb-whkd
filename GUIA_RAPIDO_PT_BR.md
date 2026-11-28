GUIA RAPIDO - KOMOREBI + YASB + WHKD + RAYCAST
================================================

Instalador / integracao:
Mapax
GitHub: https://github.com/gceuterpe489-ctrl

Este guia foi feito para uso diario. Voce NAO precisa editar codigo.

COMO A INTERFACE SE ORGANIZA
----------------------------
Cada monitor possui 8 areas de trabalho independentes:
P-FOCUS..P-TEMP no monitor principal e S-FOCUS..S-TEMP no secundario.

ALT + 1..8               = alternar workspace no monitor atualmente focado
CTRL + ALT + 1..8        = abrir workspace correspondente no monitor secundario
CTRL + ALT + F1..F8      = enviar janela para workspace do monitor atual (mantem origem)
CTRL + ALT + WIN + F1..F8 = enviar janela para workspace correspondente do secundario

Os combos Ctrl/Alt/Win aceitam qualquer ordem fisica dos modificadores:
voce pode pressionar Alt primeiro e Ctrl depois, ou Ctrl primeiro e Alt depois.
O helper AutoHotkey v2 trata essas combinacoes; WHKD fica com atalhos simples.

Ordem dos workspaces:
1 FOCUS - geral | 2 WEB - navegadores | 3 CODE - programacao | 4 TERM - terminais
5 COMMS - comunicacao | 6 FILES - arquivos | 7 MEDIA - midia | 8 TEMP - temporario

ATALHOS MAIS IMPORTANTES
------------------------
ALT + H / J / K / L         muda o foco entre janelas
CTRL + ALT + H/J/K/L       move a janela na arvore do layout
ALT + Q                     fecha a janela atual
ALT + T                     deixa a janela flutuante / volta ao mosaico
ALT + F                     modo monocle (uma janela em destaque)
CTRL + ALT + R              reaplica o mosaico; helper tambem tenta apos arraste real
CTRL + ALT + ENTER          promove a janela
CTRL + ALT + PGUP/PGDN      ajusta a altura da area
ALT + ,  /  ALT + .         area anterior / proxima
CTRL + ALT + , / .          envia janela para area anterior/proxima, mantendo origem
CTRL + ALT + O              recarrega a configuracao do Komorebi
CTRL + WIN + H / L          monitor anterior / proximo
CTRL + WIN + ALT + H / L    move a janela entre monitores
WIN / RAYCAST               configuravel: Bridge, Native (recomendado) ou Off
ALT + SPACE                 abre o Raycast (atalho alternativo)
Modo Win: Console > Configuracoes / pastas > Tecla Windows / Raycast
ALT + I                     mostra/esconde o overlay WHKD (atalhos simples ALT)

IMPORTANTE SOBRE O IDIOMA DO TECLADO
------------------------------------
Nenhum atalho da interface usa Alt + Shift ou Ctrl + Alt + Shift.
A troca de idioma do Windows nao e alterada pelo instalador.

BARRA SUPERIOR / INFERIOR
-------------------------
- Clique na musica para abrir o painel de midia.
- No painel de midia, o controle vertical ajusta o volume do aplicativo
  que esta tocando a musica.
- O grupo de ferramentas do sistema tem:
  discos, Gerenciador de Tarefas e uma bandeja com CMD / PowerShell /
  Windows Terminal.
- Entre as ferramentas e o relogio ha um botao central do Raycast.
  O icone desse botao pode ser alterado em Temas > Icone do Raycast / Start.
- O relogio fica no centro junto das ferramentas de acesso rapido.

SE ALGO PARECER ESTRANHO
------------------------
Abra o instalador novamente.

[1] SMART REPAIR
    Repara automaticamente a instalacao sem baixar tudo de novo.

[2] Iniciar interface
    Inicia a interface se ela estiver parada.

[3] Parar interface / Windows normal
    Fecha a interface e devolve a barra de tarefas normal do Windows.

[4] Temas
    Escolha entre os 20 temas prontos, separados entre conforto visual
    e temas normais.

[6] Manutencao / diagnostico
    Use se algum icone, fonte ou componente estiver com problema.

[A] Iniciar com o Windows
    Permite ativar ou desativar o inicio automatico da interface.

[B] Transparencia / vidro
    Ajusta separadamente barra, widgets, popups, Explorer, apps e Terminal.
    As abas do Explorer seguem a janela inteira para evitar hooks no Shell.

TEMAS
-----
O tema padrao e SleepyCat Glass - Azul.

CONFORTO VISUAL:
Amber Comfort, Sepia Night, Forest Dusk, Low Blue Night e Warm Paper.

Esses temas usam tons mais quentes, menos saturados ou com menos azul.
Sao apenas preferencias visuais; nao substituem brilho adequado do monitor,
pausas, iluminacao ambiente ou recursos de acessibilidade.

TEMAS NORMAIS:
SleepyCat Glass, Ruby Dark, Pearl Light, Obsidian, Solar Yellow,
Forest Green, Baby Blue, Tokyo Night, Cyberpunk Neon, Oceanic Deep,
Violet Pulse, Sakura Night, Mint Frost, Sunset Glow e Arctic Cyan.

CREDITOS
--------
Este instalador apenas integra/configura ferramentas de terceiros.
Os programas continuam pertencendo aos seus autores e projetos originais.

Komorebi + WHKD : LGUG2Z
YASB             : amnweb
Nerd Fonts       : ryanoasis
Oh My Posh       : JanDeDobbeleer
Fastfetch        : fastfetch-cli
Terminal-Icons   : devblackops
Windows Terminal : Microsoft
Raycast          : Raycast

Cada projeto mantem sua propria licenca e termos de uso.

Bom uso!
