# Exercício Flexbox

## Descrição

### O que faz
Página que exibe oito cubos organizados em uma grade de 2 linhas por 4 colunas. Cada cubo tem quatro caixinhas coloridas, e cada um as organiza de um jeito diferente:

| Cubo | Organização das caixinhas |
|---|---|
| 1 | Em linha, no canto, com espaço entre elas |
| 2 | Em coluna invertida (a mais escura em cima) |
| 3 | Em coluna, centralizadas e espalhadas de cima a baixo |
| 4 | Em linha, centralizadas no meio do cubo |
| 5 | Em linha, no canto inferior direito |
| 6 | A segunda caixinha cresce e ocupa o espaço livre |
| 7 | A terceira caixinha fica branca |
| 8 | Caixinhas maiores, quebrando em 2 linhas de 2 |

### Com o que foi construído
- **HTML5**: estrutura pronta (`index.html`), que não pode ser alterada. Usa as classes `container`, `cubo1` a `cubo8` e `caixinhas`.
- **CSS3**: toda a estilização está no arquivo `style.css`.
  - **Flexbox**: `display: flex`, `flex-direction`, `justify-content`, `align-items`, `align-content`, `flex-wrap`, `flex-grow`, `flex-shrink` e `gap`.
  - **CSS Grid**: organiza os oito cubos na página.
  - **Seletor `:nth-child`**: define as cores das caixinhas e escolhe caixinhas específicas.

### Por que foi construído
Exercício de prática de Flexbox do curso. O objetivo é simular uma situação real de trabalho: fazer manutenção em um projeto que já existe, estilizando um HTML pronto **somente com CSS**, sem mexer na estrutura. Cada cubo pede uma solução diferente, e o resultado final deve ficar igual à imagem de referência do exercício.

## Instruções de instalação

### Pré-requisitos
- Um navegador atualizado (Google Chrome, Firefox, Edge ou similar).
- Um editor de código, como o **VS Code** (opcional, só para editar).
- Não precisa instalar bibliotecas, frameworks nem servidor.

### Passos
1. Baixe ou clone o projeto.
2. Confirme que os arquivos estão **na mesma pasta**:

```
ExercicioFlexbox/
├── index.html
├── style.css
└── README.md
```

### Casos específicos
- O arquivo de estilo deve se chamar exatamente `style.css`, em minúsculo, porque é assim que o `index.html` o chama.
- Se o estilo não aparecer, confira se os dois arquivos estão na mesma pasta e recarregue a página com **Ctrl + F5**.

## Instruções de uso

1. Abra o `index.html` no navegador (dois cliques no arquivo ou **Open with Live Server** no VS Code).
2. Veja os oito cubos organizados em 2 linhas de 4 e compare com a imagem de referência do exercício.
3. Para alterar o visual, edite **somente** o `style.css`. O `index.html` não deve ser modificado.
4. Salve com **Ctrl + S** e atualize o navegador para ver as mudanças.
