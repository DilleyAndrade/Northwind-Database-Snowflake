# Equivalente SQL Básico do Schema Northwind

O banco de dados **Northwind** completo possui as seguintes tabelas:

- Employees
- Orders
- Inventory_transactions
- Order_details_status
- Products
- Order_details
- Purchase_order_details
- Orders_tax_status
- Purchase_orders
- Purchase_order_status
- Strings
- Inventory_transaction_types
- Invoices
- Shippers
- Orders_status
- Customers
- Suppliers  

Esse Script pode ser alterado para qualquer SGBD, atualmente está formatado para o Snowflake.

---

## 🧱 Nomenclatura Utilizadas

- Campos nomeados em **`snake_case`**  
  - Facilita o uso com ORMs como Hibernate e Spring Data  
  - Alguns bancos e sistemas ignoram maiúsculas/minúsculas — CamelCase perde eficiência  
- Chaves primárias nomeadas como **`id`**  
- Chaves estrangeiras nomeadas como:  
  **`fk_nome_da_tabela__tabela_referenciada`**  
- Tipos de dados compatíveis com a maioria dos bancos de dados

---

## 📦 Conjuntos de Dados

Este repositório contém **dois modelos diferentes**:

### **1. Northwind Small**
- Poucas tabelas  
- Mais dados por tabela

### **2. Northwind Extended**
- Mais tabelas  
- Mais relacionamentos  
- Menos dados por tabela

---

## 📁 Arquivos Incluídos

### **Northwind Small**
- `ddl_small.sql` — Script DDL (criação de tabelas e chaves estrangeiras)  
- `dml_small.sql` — Inserts com dados de exemplo

### **Northwind Extended**
- `ddl_full.sql` — Script DDL  
- `dml_full.sql` — Inserts com dados de exemplo


## 🗂️ Diagramas do Schema

### **Northwind Small**
![Northwind Schema](/mer_small.png?raw=true)

### **Northwind Extended**
![Northwind Schema](/mer_extended.png?raw=true)

---
