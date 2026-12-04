<div align="center">

<img src="./images/icon.png" width="112" alt="Ícone do TelunKey" />

# TelunKey

**Troca de janelas no macOS · Teclado e trackpad**

Segure uma tecla de gatilho e digite de uma a três teclas para chegar a qualquer app ou janela. Deslize no trackpad para posicioná-la.

[![Versão mais recente](https://img.shields.io/github/v/release/telungit/TelunKey?label=release)](https://github.com/telungit/TelunKey/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-black?logo=apple)

[telunkey.shop](https://www.telunkey.shop)

[Instalar](#install) · [Feedback](#feedback)

[简体中文](./README.md) | [繁體中文](./README.zh-Hant.md) | [English](./README.en.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Español](./README.es.md) | Português | [हिन्दी](./README.hi.md) | [Русский](./README.ru.md) | [Français](./README.fr.md) | [Deutsch](./README.de.md) | [العربية](./README.ar.md)

</div>

## Teclas diretas

Mantenha pressionada uma tecla de gatilho (Command esquerda / direita, Option esquerda / direita ou Espaço) e digite de uma a três teclas atribuídas a um app. Se não estiver aberto, ele abre; com uma janela, ela vem para a frente; com várias, aparece o seletor. As atribuições ficam visíveis enquanto a tecla de gatilho estiver pressionada.

<img src="./images/en/hint.png" width="100%" alt="Menu de dicas listando todas as atribuições enquanto a tecla de gatilho está pressionada" />

## Seletor pelo teclado

O seletor organiza as miniaturas na ordem do teclado: 1–0, Q–P, A–L, Z–M, com até 36 janelas por página. Pressione o número ou a letra correspondente para selecionar uma janela.

- Espaço: volta para a última janela usada
- Janelas de outras mesas mostram em qual mesa estão
- [ e ] trocam de página, Esc cancela, ou é só clicar

<img src="./images/en/picker.png" width="100%" alt="Seletor de janelas" />

## Gestos de gatilho

Segure a tecla de ativação e deslize com um, dois ou três dedos habilitados para posicionar a janela sob o cursor em metades, quartos ou maximizá-la.

- Cima, baixo, esquerda, direita: metades. Quatro diagonais: quartos
- Para cima e depois para baixo sem levantar: maximizar, mantendo a barra de menus e o Dock
- Entre na zona de cancelamento para cancelar; volte para escolher de novo

<p align="center"><img src="./images/en/gestures.png" width="380" alt="Ajustes de gestos de gatilho" /></p>

## Seleção de janelas e gestos globais

Mantenha três dedos no trackpad para ver janelas de todas as mesas e telas. Para ver apenas as de um app, aponte para uma de suas janelas e mantenha quatro dedos no trackpad.

Deslize até uma janela e levante os dedos para a selecionar. Levante-os sobre uma área vazia para cancelar.

Associe atalhos ou ações de janela a deslizes e movimentos de ida e volta com três dedos. Experimente as associações no modo de prática.

Deslize três dedos para a esquerda e volte para a direita, ou faça o inverso. Em uma instalação nova, ambos os gestos enviam ⌘R para recarregar a página no navegador.

Se o macOS usar um gesto de deslize ou arrasto com três dedos, siga o link para o ajuste correspondente. O TelunKey verifica novamente quando você volta. Toques e cliques continuam disponíveis. Conflitos com o toque para pesquisar são indicados separadamente.

## Envie a janela para outra tela

Aponte para a janela e pressione o trackpad com três dedos. Quando a borda ficar realçada, solte e clique na tela de destino no mapa. Pressione Esc para cancelar.

Também é possível segurar a tecla de ativação e manter um, dois ou três dedos no trackpad, conforme os gestos habilitados. Deslize até a tela desejada e levante os dedos para confirmar. A janela mantém a posição relativa na área disponível.

- Move a janela para a mesa visível na tela de destino; janelas em tela cheia e telas exibindo um app em tela cheia ficam de fora
- Você pode voltar antes de confirmar; levante os dedos na tela de origem ou num espaço vazio, solte a tecla de ativação antes ou pressione Esc para cancelar

## Funcionamento e configurações

Escrito inteiramente em Swift, sem dependências de terceiros, e fica na barra de menus. As configurações ficam no seu Mac e podem ser importadas e exportadas; a interface está disponível em 12 idiomas.

https://github.com/user-attachments/assets/bf6afeee-3813-410c-87db-9696f364cea7

<a id="install"></a>

## Primeiros passos

Requer macOS 14 ou posterior e [Homebrew](https://brew.sh/):

```bash
brew install --cask telungit/tap/telunkey
```

Na primeira abertura, um assistente guia você pelas permissões, teclas de gatilho, atalhos e gestos.

Abra a Oficina de Ações no terceiro passo da configuração ou no topo do painel da barra de menus. Selecione um app e digite de uma a três teclas. Por exemplo, atribua B ao navegador e teste mantendo a tecla de ativação pressionada e apertando B. A edição gratuita permite associar até cinco apps diferentes.

Atualize pelo próprio app ou execute:

```bash
brew upgrade --cask --greedy telungit/tap/telunkey
```

## Permissões

| Permissão | Para quê |
| --- | --- |
| Acessibilidade (obrigatória) | Detectar teclas de gatilho e gestos; alternar e posicionar janelas |
| Gravação de tela (opcional) | Miniaturas das janelas; sem ela, aparecem os ícones dos apps e a troca continua funcionando |

<a id="feedback"></a>

## Feedback

- [GitHub Issues](https://github.com/telungit/TelunKey/issues)
- [Telegram](https://t.me/telungram)
