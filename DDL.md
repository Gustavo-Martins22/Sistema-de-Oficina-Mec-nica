CREATE DATABASE Oficina;

USE Oficina;



\-- Tabela Cliente

CREATE TABLE Clientes (

&#x20;   id\_cliente INT AUTO\_INCREMENT PRIMARY KEY,

&#x20;   nome VARCHAR(100) NOT NULL,

&#x20;   cpf CHAR(11) UNIQUE NOT NULL,

&#x20;   contato VARCHAR(20)

);



\-- Tabela Equipe

CREATE TABLE Equipes (

&#x20;   id\_equipe INT AUTO\_INCREMENT PRIMARY KEY,

&#x20;   nome\_equipe VARCHAR(45)

);



\-- Tabela Mecânico

CREATE TABLE Mecanicos (

&#x20;   id\_mecanico INT AUTO\_INCREMENT PRIMARY KEY,

&#x20;   nome VARCHAR(100) NOT NULL,

&#x20;   especialidade VARCHAR(45),

&#x20;   id\_equipe INT,

&#x20;   CONSTRAINT fk\_mecanico\_equipe FOREIGN KEY (id\_equipe) REFERENCES Equipes(id\_equipe)

);



\-- Tabela Veículo

CREATE TABLE Veiculos (

&#x20;   id\_veiculo INT AUTO\_INCREMENT PRIMARY KEY,

&#x20;   placa CHAR(7) UNIQUE NOT NULL,

&#x20;   modelo VARCHAR(45),

&#x20;   id\_cliente INT,

&#x20;   CONSTRAINT fk\_veiculo\_cliente FOREIGN KEY (id\_cliente) REFERENCES Clientes(id\_cliente)

);



\-- Tabela Ordem de Serviço

CREATE TABLE Ordens\_Servico (

&#x20;   id\_os INT AUTO\_INCREMENT PRIMARY KEY,

&#x20;   data\_emissao DATE NOT NULL,

&#x20;   valor\_total DECIMAL(10,2),

&#x20;   status ENUM('Aberto', 'Em análise', 'Autorizado', 'Finalizado', 'Cancelado') DEFAULT 'Aberto',

&#x20;   id\_veiculo INT,

&#x20;   id\_equipe INT,

&#x20;   CONSTRAINT fk\_os\_veiculo FOREIGN KEY (id\_veiculo) REFERENCES Veiculos(id\_veiculo),

&#x20;   CONSTRAINT fk\_os\_equipe FOREIGN KEY (id\_equipe) REFERENCES Equipes(id\_equipe)

);

