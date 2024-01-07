select * from `big-bison-410402.Ecommerce.cliente`

select * from `big-bison-410402.Ecommerce.pedido`

select * from `big-bison-410402.Ecommerce.item_pedido`

select * from `big-bison-410402.Ecommerce.produto`


-- analise demografica

SELECT COUNT(*) as total_clientes
       , AVG(EXTRACT(YEAR FROM CURRENT_DATE()) - EXTRACT(YEAR FROM data_nascimento)) as idade_media
FROM big-bison-410402.Ecommerce.cliente;

-- Frequência de Compra por Cliente

SELECT c.id_cliente, COUNT(DISTINCT p.id_pedido) AS frequencia_compra
FROM big-bison-410402.Ecommerce.cliente c
LEFT JOIN big-bison-410402.Ecommerce.pedido p ON c.id_cliente = p.id_cliente
GROUP BY c.id_cliente
ORDER BY frequencia_compra;

-- Ticket Médio dos Pedidos

SELECT AVG(valor) AS ticket_medio
FROM big-bison-410402.Ecommerce.pedido;

-- Lifetime Value (LTV) do Cliente

SELECT c.id_cliente, SUM(p.valor) AS valor_total_compras, COUNT(DISTINCT p.id_pedido) AS num_pedidos, AVG(p.valor) AS ticket_medio,
       EXTRACT(YEAR FROM CURRENT_DATE()) - EXTRACT(YEAR FROM c.data_nascimento) AS idade, 
       SUM(p.valor) / COUNT(DISTINCT p.id_pedido) AS LTV
FROM big-bison-410402.Ecommerce.cliente c
LEFT JOIN big-bison-410402.Ecommerce.pedido p ON c.id_cliente = p.id_cliente
GROUP BY c.id_cliente, idade
ORDER BY valor_total_compras desc

-- Produtos Mais Vendidos

SELECT ip.id_produto, p.nome_produto, COUNT(*) AS total_vendas
FROM big-bison-410402.Ecommerce.item_pedido ip
JOIN big-bison-410402.Ecommerce.produto p ON ip.id_produto = p.id_produto
GROUP BY ip.id_produto, p.nome_produto
ORDER BY total_vendas DESC;


-- Produtos mais populares e seus preços médios

SELECT p.id_produto, nome_produto, COUNT(*) as total_vendas, AVG(preco) as preco_medio
FROM big-bison-410402.Ecommerce.item_pedido ip
JOIN big-bison-410402.Ecommerce.produto p ON ip.id_produto = p.id_produto
GROUP BY p.id_produto, nome_produto
ORDER BY total_vendas DESC;

-- Quantidade média de itens por pedido

SELECT AVG(quantidade) as media_itens_por_pedido
FROM big-bison-410402.Ecommerce.item_pedido;

-- Relação entre idade dos clientes e valor total gasto em pedidos

SELECT c.id_cliente, EXTRACT(YEAR FROM CURRENT_DATE()) - EXTRACT(YEAR FROM c.data_nascimento) as idade, SUM(p.valor) as total_gasto
FROM big-bison-410402.Ecommerce.cliente c
JOIN big-bison-410402.Ecommerce.pedido p ON c.id_cliente = p.id_cliente
GROUP BY c.id_cliente, idade
ORDER BY total_gasto DESC;





