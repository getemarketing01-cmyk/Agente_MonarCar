# Atendimento Monarcar

Página de teste da Lia, a assistente virtual que atende os clientes da Monarcar no WhatsApp.

- `index.html`: apresentação, conversa no estilo WhatsApp e a ficha que o vendedor recebe.
- `img/avatar.svg`: símbolo da marca.
- `catalogo.json`: produtos do site com preço e disponibilidade, consultados pelo agente. Para atualizar os preços, troque este arquivo.
- A página conversa com o servidor do agente pelo endereço em `AGENTE`. A chave em `CHAVE` é pública. As instruções do agente e as chaves privadas ficam só no servidor.
- Cada conversa usa uma sessão e um telefone fictício próprios.
