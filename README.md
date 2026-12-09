# OficinaX — Controle de Oficina Mecânica

Sistema web de gestão para oficinas mecânicas desenvolvido em **Laravel 12**, focado no controle operacional do dia a dia: clientes, veículos (inclusive veículos cadastrados sem vínculo prévio de cliente), peças/produtos, serviços e ordens de serviço (OS).

## O que o projeto faz hoje

* **Painel (`Visão Geral`):** indicadores de clientes, veículos, fornecedores, peças/produtos, serviços, OS em andamento e total de OS, além da listagem rápida das últimas ordens de serviço com acesso direto para edição/encerramento (incluindo identificação visual por marca/ano e indicador de cor quando cadastrado).
* **Clientes e Veículos:** cadastro e manutenção de clientes e veículos (`marca`, `modelo`, `placa`, `ano`, `KM atual`, `cor`, `combustível`), permitindo cadastrar veículos sem cliente vinculado e associá-los posteriormente ou no momento da OS.
* **Ordens de Serviço (OS):** criação, edição, filtragem por situação (`Aberto`, `Aguardando pagamento`, `Concluído`, `Concretizado`, `Cancelado`), atualização rápida de status e cálculo de totais (serviço + peças, só serviço ou só peça).
* **Peças, Serviços e Fornecedores:** gestão do catálogo de itens e serviços utilizados nas ordens de serviço.

## Requisitos

* **PHP** `^8.2` com extensões padrão do Laravel (`BCMath`, `Ctype`, `JSON`, `Mbstring`, `OpenSSL`, `PDO`, `Tokenizer`, `XML`, `SQLite3` / `PDO_SQLITE`)
* **Composer** `2.x`
* **Node.js / npm** (caso vá compilar assets front-end)
* **Banco de dados:** SQLite (padrão local), MySQL/MariaDB, PostgreSQL ou SQL Server

## Como rodar localmente

### 1. Clone o repositório

```bash
git clone [https://github.com/RodrigoTF/OficinaX-Laravel12.git](https://github.com/RodrigoTF/OficinaX-Laravel12.git)
cd OficinaX-Laravel12
Agradeço a FATEC Zona Sul por oferecer esta oportunidade em construir este software para a matéria Laboratório de Engenharia de Software.

## Licença
A estrutura do Oficina Mecânica é um software de código aberto licenciado sob a [licença MIT](/LICENSE).
