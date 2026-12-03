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

Sem tecla de ativação. Associe deslizes e movimentos de ida e volta com três dedos, bem como toques, duplos toques e cliques físicos com três ou quatro dedos a atalhos, teclas individuais, cliques do meio ou operações de janela; mantenha três dedos apoiados para escolher uma janela do app sob o cursor, ou quatro para movê-la para outra tela. As operações de janela atuam na janela fixada sob o cursor e contam com um modo de prática que apenas pré-visualiza sem executar.

- **Manter dois dedos para selecionar uma janela (todas as apps)**
- **Manter três dedos para selecionar uma janela (app atual)**

O seletor com dois dedos mostra todas as janelas num só ecrã sempre que possível. Se as pré-visualizações ficarem demasiado pequenas, deslize dois dedos para percorrer apenas a lista de janelas. Ambos os gestos incluem janelas de todas as secretárias e ecrãs. Com três dedos, só aparecem as janelas da app sob o ponteiro. As janelas que receberam o foco mais recentemente aparecem primeiro. Um pequeno ponto acompanha o movimento dos dedos. Deslize até um cartão, faça uma pausa e levante os dedos. Ao percorrer a lista, clique com o botão direito em qualquer ponto para fechar o seletor e continuar na janela atual. Pode desativar a seleção com dois dedos nas definições dos gestos globais. A deslocação e o zoom com dois dedos continuam a funcionar como habitualmente. Os dois seletores usam a mesma duração de toque. Se a lista de janelas ainda estiver a carregar, o painel mostra um indicador.

Se houver conflito com o deslize, o arrasto ou a pesquisa do sistema com três dedos, o TelunKey lista apenas os itens ativos e abre diretamente a página correspondente dos Ajustes do Sistema, verificando novamente ao voltar sem alterar nada por conta própria. Até que o conflito seja resolvido, os deslizes e o toque prolongado com três dedos ficam inativos, enquanto toques e cliques continuam disponíveis.

## Mantenha o toque para mudar de ecrã

À esquerda, à direita ou acima? Um toque prolongado abre um mapa fiel à disposição de telas do macOS; deslize até a tela desejada e levante os dedos para mover a janela mantendo sua proporção na área útil.

- Mantenha quatro dedos apoiados para escolher a tela (os deslizes comuns de quatro dedos continuam no macOS); você também pode segurar a tecla de ativação e usar o gesto habilitado de um a três dedos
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

Na primeira abertura, um assistente guia você pelas permissões, teclas de gatilho, atalhos e gestos. Atualize pelo próprio app ou execute:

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
