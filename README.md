<p align="center">
  <img src="https://raw.githubusercontent.com/Rabbit-Developers/Nenu-releases/main/icon.png" width="96" alt="Nenu" />
</p>

<h1 align="center">Nenu</h1>

<p align="center">
  <b>Português</b> · <a href="README.en.md">English</a> · <a href="README.es.md">Español</a>
</p>

<p align="center">
  Uma ilha no topo da tela do Windows 10 e 11.<br/>
  <a href="https://nenu-app.vercel.app">Site</a> ·
  <a href="https://github.com/Rabbit-Developers/Nenu-releases/releases/latest">Baixar a última versão</a>
</p>

---

O Nenu é uma barra preta no topo da tela que cresce com animação de mola para mostrar o que importa agora: a música que está tocando, uma gravação, o clima, o próximo compromisso, um timer, o Claude Code trabalhando. Fora isso, ela fica pequena com o relógio e o clima, e pode se recolher quando você abre um app.

> Antes se chamava **Bloom**. Quem tinha o Bloom pode instalar o Nenu por cima: as configurações vêm junto.

## Download

Na [página da última versão](https://github.com/Rabbit-Developers/Nenu-releases/releases/latest) há dois arquivos:

| Arquivo | Para quem |
| --- | --- |
| `Nenu-Setup-X.Y.Z.exe` | **Instalador** (recomendado). Cria atalho no menu Iniciar, pode abrir junto com o Windows e **se atualiza sozinho**. |
| `Nenu-X.Y.Z-portatil.exe` | **Portátil**. Roda sem instalar, bom para testar. Avisa quando sai uma versão nova. |

**Aviso do Windows (SmartScreen):** como o Nenu ainda não tem certificado de assinatura, o Windows pode mostrar "O Windows protegeu o computador". Clique em **Mais informações → Executar assim mesmo**.

**Atualizações:** a partir da versão 0.2.14, o instalador baixa as versões novas sozinho e instala quando você fecha o Nenu (dá para desligar em Configurações → Sobre). A versão portátil avisa e abre a página para baixar. Quem está numa versão anterior à 0.2.14 precisa instalar a nova uma vez por cima; as configurações são mantidas.

## O que tem

- **Música**: capa, título e app de origem (Spotify, YouTube Music, navegadores…), letra sincronizada, visualizador com o áudio do sistema, controles e barra de progresso arrastável.
- **Gravação**: tela ou só voz, com áudio do sistema e microfone, escolha de resolução, FPS e qualidade. Salva em `Vídeos\Nenu` ou `Música\Nenu`.
- **Clima**: temperatura, previsão por hora, nascer e pôr do sol e alerta de chuva.
- **Agenda**: próximo compromisso com botão para entrar na reunião, mês inteiro e criação de tarefas. Funciona com Google Agenda, Outlook, Notion e Todoist.
- **Produtividade**: Pomodoro e timer com sons configuráveis (inclusive os seus).
- **Calculadora e conversor**: básica, científica, moedas com cotação ao vivo e unidades.
- **Apps rápidos**: seus apps favoritos a um clique.
- **Bandeja e área de transferência**: guarde arquivos arrastando para a ilha e veja o histórico do que você copiou.
- **Sistema**: volume, brilho, bateria e fones/mouses Bluetooth com nível de bateria.
- **Claude Code**: um mascote mostra quando o Claude Code está trabalhando, esperando você ou no limite de uso.
- **Comandos de voz** (opcional, desligado por padrão): segure uma tecla e diga "abrir Spotify". O reconhecimento roda no seu computador; nenhum áudio é enviado para a internet.
- **Personalização**: temas e paletas de cor, estilo entalhe ou flutuante, tamanho, posição, monitor, ordem dos módulos e atalhos globais. Interface em português, inglês e espanhol.

### Atalhos padrão

| Ação | Atalho |
| --- | --- |
| Expandir / recolher | `Ctrl+Alt+Espaço` |
| Tocar / pausar | `Ctrl+Alt+P` |
| Próxima / anterior | `Ctrl+Alt+→` / `Ctrl+Alt+←` |
| Iniciar / parar gravação | `Ctrl+Alt+R` |
| Iniciar / pausar Pomodoro | `Ctrl+Alt+T` |
| Histórico da área de transferência | `Ctrl+Alt+V` |
| Mostrar / ocultar a ilha | `Ctrl+Alt+H` |

Todos podem ser trocados nas Configurações (ícone do Nenu na bandeja do sistema).

## Requisitos

- Windows 10 ou 11, 64 bits.
- O brilho só funciona em telas que o Windows controla (notebooks).
- A bateria de fones Bluetooth aparece quando o aparelho informa esse dado ao Windows.

## Problemas e sugestões

Abra uma [issue](https://github.com/Rabbit-Developers/Nenu-releases/issues) contando a versão do Nenu, a versão do Windows e o que aconteceu.

## Licença

Copyright © 2026 Rabbit Developers. Todos os direitos reservados.

O Nenu é **gratuito para uso pessoal**. O código-fonte não é aberto e não pode ser copiado, modificado nem redistribuído sem autorização.
