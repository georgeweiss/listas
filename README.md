# Listas — demonstração

Versão de demonstração (vitrine) do app **Listas**: três listas fixas — Compras,
Pendências e Ideias de apps — cada uma com sua contagem separada, sem total geral
misturando as listas.

## O que esta versão faz

- Itens ticáveis, editáveis, com adicionar, excluir e buscar.
- Arrastar pela alça ≡ pra reordenar itens e categorias.
- Dados de exemplo salvos só no navegador (`localStorage`).
- Área "Falar com o Muzera" no topo, em modo demonstração: o pedido escrito ou
  ditado pelo microfone do teclado entra na lista citada.

## O que a versão completa faz (e esta não)

A versão completa roda dentro do Muse, com servidor e banco sincronizado.
Nela, você grava um áudio falando o pedido, a transcrição é feita no servidor
(Whisper na Groq, com a chave guardada em cofre) e o item entra sozinho na
lista e categoria certas. Também há widget na tela inicial do iPhone com as
contagens separadas e os próximos itens.

Esta página é estática de propósito: sem servidor, sem banco, sem chave de API
embutida e sem nenhum dado pessoal real.
