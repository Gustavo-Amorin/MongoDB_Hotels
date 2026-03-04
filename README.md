# MongoDB Hotel Manager

---

## Sobre o Projeto
Este projeto tem como objetivo a criação e manipulação de uma base de dados utilizando o MongoDB. Ele foi desenvolvido como parte de um trabalho acadêmico para a disciplina de Banco de Dados, onde foi explorada a estruturação de dados em JSON e a execução de queries no ambiente **MongoDB Compass**.

## Estrutura do Projeto
A base de dados criada é composta por:
- **2 Collections:**
  - **Hoteis**: Contendo 4 documentos.
  - **Hospedes**: Contendo 50 documentos.

### Consultas Disponíveis (Queries)
1. Listar para uma dada data e hotel específico os quartos livres de um dado tipo.
2. Listar os hotéis que têm restaurantes que sirvam jantares.
3. Escolher uma reserva em particular e listar:
   - Todos os hóspedes (nome e BI);
   - Datas de entrada e saída;
   - Regime de alojamento escolhido e preço total.
4. Mostrar para cada hotel:
   - O número médio de hóspedes associados a cada reserva;
   - O tempo médio das estadas dos hóspedes;
   - Cidade e país, com ordenação por país e cidade.
5. Para cada hóspede que já passou por um hotel da cadeia, mostrar:
   - Dados pessoais;
   - Lista de todas as estadas (hotel, cidade, total de dias e número de acompanhantes).
6. Mostrar uma lista dos hotéis mais populares por mês em cada país:
   - Total de dormidas vendidas (soma de noites de todos os hóspedes);
   - Ordenar por país, mês e total de noites.

---

## Estrutura de Pastas e Arquivos
O projeto segue a seguinte organização:
```
root/
├── dados/          # Contém os arquivos JSON de dados
|   ├── Hotel1.json
|   ├── Hotel2.json
|   ├── Hotel3.json
|   ├── Hotel4.json
|   └── Hospedes.json
├── queries/        # Contém os textos das queries
|   ├── Q1.txt
|   ├── Q2.txt
|   ├── Q3.txt
|   ├── Q4.txt
|   ├── Q5.txt
|   └── Q6.txt
└── estruturaHotel.txt # Documento explicando a estrutura dos hoteis
```

---

## Como Executar o Projeto
### Pré-requisitos
- **MongoDB** instalado no sistema.
- Ferramenta **MongoDB Compass** (opcional, mas recomendada).

### Passo a Passo
1. No **MongoDB Compass**, crie uma nova database com um nome à sua escolha.
2. Crie as duas collections: **HOTEIS** e **HOSPEDES**.
3. Importe os dados JSON localizados na pasta `dados/` para as respectivas collections.
4. Navegue até a collection desejada (exemplo: HOTEIS) e troque de "Document View" para "Aggregation View".
5. Copie e cole os textos das queries (arquivos `Q*.txt`) no painel de queries do MongoDB Compass e execute para visualizar os resultados.

---

## Exemplos de Uso
### dados de hoteis disponiveis:
![dados hoteis](img/HOTEIS.png)
### dados de hospedes disponiveis:
![dados Hospedes](img/HOSPEDES.png)
### resultado da consulta da Query1:
![resultados Query1](img/Q1.png)

---

## Autor
Desenvolvido por [Gustavo Amorin].


