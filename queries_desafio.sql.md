SELECT v.placa, v.modelo, c.nome AS proprietario 

FROM Veiculos v 

INNER JOIN Clientes c ON v.id\_cliente = c.id\_cliente;



SELECT status, COUNT(\*) AS total 

FROM Ordens\_Servico 

GROUP BY status;



SELECT id\_os, valor\_total 

FROM Ordens\_Servico 

WHERE valor\_total > 500 

ORDER BY valor\_total DESC;

