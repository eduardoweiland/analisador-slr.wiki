## Navegação

A interface do analisador SLR é dividida em três páginas distintas. A navegação entre essas páginas é feita através de links na barra superior:

![Navegação](https://cloud.githubusercontent.com/assets/1799015/16546580/6d702928-4125-11e6-8fcc-e382b3ee3d80.png)

## Início

Nessa página é feita a **construção da gramática** que será analisada. No lado esquerdo da página é configurado o alfabeto da linguagem (símbolos não-terminais, símbolos terminais e símbolo de início de produção). No lado direito são inseridas as regras de produção da gramática.

> **Exemplo**
>
> ![Página Início](https://cloud.githubusercontent.com/assets/1799015/16546603/e7022b10-4125-11e6-9119-9b4c222e62d8.png)

Erros de validação (e.g. utilizar um símbolo não existente em uma regra de produção) são exibidos em destaque logo abaixo do campo que possui o erro.

> **Exemplo**
>
> ![Exemplo de erro de validação](https://cloud.githubusercontent.com/assets/1799015/16546616/67c1d5ca-4126-11e6-8d68-6fa2ca42e325.png)

O analisador já inclui algumas gramáticas de exemplo, que podem ser utilizadas selecionando-as no menu de exemplos. A gramática selecionada será carregada nos campos da tela, permitindo modificações antes da análise.

> **Exemplo**
>
> ![Gramáticas de exemplo](https://cloud.githubusercontent.com/assets/1799015/16546618/a481a116-4126-11e6-805d-d32b1608ab22.png)

## Análise

A análise sintática da gramática é executada automaticamente ao entrar nessa página. Dessa forma, a página Análise é utilizada apenas para **exibição dos resultados da análise**, incluindo todos os passos intermediários.

Essa página é dividida em três seções: **Preparação da gramática**, **Conjunto canônico de itens LR(0)** e **Tabela sintática**.

> **Exemplos**
>
> ![Preparação da gramática](https://cloud.githubusercontent.com/assets/1799015/16546644/bbe72bb8-4127-11e6-9487-18bd6bc68c27.png)
> ![Conjunto canônico de itens LR(0)](https://cloud.githubusercontent.com/assets/1799015/16546645/bbe7bcfe-4127-11e6-9782-a8b00a68e171.png)
> ![Tabela sintática](https://cloud.githubusercontent.com/assets/1799015/16546646/bbf1750a-4127-11e6-8b1e-b34e362836ee.png)

## Reconhecedor

O reconhecedor permite ao usuário **inserir uma senteça e testar como ela seria reconhecida pela gramática**. A saída conterá todos os passos do reconhecimento, indicando as ações executadas em cada um.

> **Exemplo**
>
> ![Sentença reconhecida](https://cloud.githubusercontent.com/assets/1799015/16546672/65c8e612-4128-11e6-9cda-3de513a605fa.png)

Caso a sentença não seja reconhecida, a saída irá indicar isso e irá exibir todos os passos executados até o momento em que foi identificado que a sentença era inválida.


> **Exemplo**
>
> ![Sentença não reconhecida](https://cloud.githubusercontent.com/assets/1799015/16546673/65c97942-4128-11e6-9bed-04a6d779bbc4.png)
