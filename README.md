# Orbe Finanças

Tela **Visão mensal**, recriada a partir do protótipo da Fintech da Fase 2 para a atividade da Fase 4 da FIAP. Todos os valores são demonstrativos.

Como esta entrega apresenta apenas a Visão mensal, o menu oferece atalhos para seções da página. As outras quatro telas do protótipo são Registrar receita, Despesas recorrentes, Gastos variáveis e Compra parcelada.

## Como visualizar a tela

1. Se você estiver no GitHub, use **Code → Download ZIP**. Se já tiver o ZIP da atividade, use esse arquivo.
2. No Windows, clique com o botão direito no ZIP e escolha **Extrair Tudo**.
3. Na pasta extraída que contém `index.html`, dê dois cliques nesse arquivo. Mantenha `estilos.css` e `tailwind.css` na mesma pasta para o layout carregar.

O layout responsivo usa HTML semântico, Tailwind CSS compilado em `tailwind.css` e estilos próprios em `estilos.css`. Para visualizar a tela, basta abrir o arquivo extraído no navegador.

## Como recompilar o Tailwind

Para recompilar o Tailwind depois de alterar as classes no HTML, execute na pasta do projeto com a CLI instalada:

```shell
tailwindcss -i ./tailwind-entrada.css -o ./tailwind.css
```
