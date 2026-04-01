INSERT INTO Clientes (nome, cpf, contato) VALUES 

('João Silva', '12345678901', '11999998888'),

('Maria Oliveira', '98765432100', '11977776666');



INSERT INTO Equipes (nome\_equipe) VALUES ('Equipe Beta'), ('Equipe Delta');



INSERT INTO Veiculos (placa, modelo, id\_cliente) VALUES 

('ABC1234', 'Fiat Uno', 1),

('XYZ5678', 'VW Golf', 2);



INSERT INTO Ordens\_Servico (data\_emissao, valor\_total, status, id\_veiculo, id\_equipe) VALUES 

('2026-03-31', 450.00, 'Aberto', 1, 1),

('2026-03-30', 1200.00, 'Finalizado', 2, 2);

