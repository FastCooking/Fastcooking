# Regras de negócio
- O QR Code inicia uma sessão para a mesa, mas a comanda só é criada quando o primeiro pedido é realizado.
- Se nenhuma interação ocorrer em até 10 minutos, a sessão é encerrada automaticamente e a mesa volta ao estado Livre.
- Existe uma única comanda por mesa/sessão, sem divisão por cliente.
- Tanto o cliente quanto o garçom podem adicionar itens à mesma comanda.
- Todos os itens adicionados são enviados para a cozinha com status Pendente.
- Apenas garçons e gerentes podem cancelar itens caso ainda estejam pendentes.
- A cozinha controla a evolução dos itens (Pendente → Em preparo → Pronto → Entregue).
- A comanda permanece aberta até que o pagamento seja confirmado.
- Após o pagamento, a comanda é fechada, a sessão da mesa é encerrada e a mesa retorna ao estado Livre.