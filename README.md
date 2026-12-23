# Barber Connect

Plataforma web de agendamento para barbearias, desenvolvida como TCC (Trabalho de Conclusão de Curso) entre 2023 e 2024. Clientes encontram barbearias, veem os serviços e preços e agendam um horário; as barbearias parceiras têm um portal próprio para acompanhar a agenda.

## Funcionalidades

**Cliente**
- Cadastro com preenchimento automático do endereço pelo CEP (API ViaCEP)
- Login com sessão PHP; senhas armazenadas com `password_hash` e conferidas com `password_verify`
- Lista de barbearias cadastradas
- Página de cada barbearia com os serviços agrupados por categoria e ordenados por preço
- Agendamento de um serviço com escolha de data e horário (requisição AJAX ao backend)
- "Meus agendamentos", com os próximos horários marcados
- "Minha conta", para editar dados pessoais e senha

**Barbearia parceira**
- Cadastro (nome fantasia, CNPJ, endereço) e login separados dos clientes
- Portal "Minha loja" com os serviços e categorias da barbearia
- Agenda com os próximos agendamentos (cliente, serviço e valor)
- Tela de horários de funcionamento

**Outros**
- Landing page com apresentação do projeto, histórico e equipe
- Recuperação de senha por e-mail com PHPMailer (em desenvolvimento)

## Tecnologias

- PHP com MySQLi (parte das consultas usa prepared statements)
- MySQL
- HTML, CSS e JavaScript, com jQuery (AJAX) e Bootstrap 5
- PHPMailer 6.8.1 (via Composer, em `backend/vendor`)
- API ViaCEP

## Estrutura do projeto

```
barberconnect/
├── initial.php              # landing page
├── login.php, cadastro.php  # acesso do cliente
├── loginparceiro.php, cadastroparceiro.php   # acesso da barbearia
├── barbearias.php           # lista de barbearias
├── telaBarber.php           # serviços de uma barbearia
├── telaFinalizar.php        # escolha de data/horário e agendamento
├── agendaUser.php, minhaConta.php           # área do cliente
├── index4.php, agenda.php, horario.php      # portal do parceiro
├── backend/                 # conexão, login, cadastro, agendamento e consultas
└── assets/                  # css, js, imagens e fontes
```

## Como executar

Pré-requisitos: servidor Apache com PHP (por exemplo, XAMPP) e MySQL.

1. Copie a pasta do projeto para o diretório `htdocs` do servidor.
2. Crie no MySQL o banco `barberconnect` com as tabelas usadas pelo backend (`cliente`, `barbearia`, `categoria`, `item`, `agendamento`, `horario`). O script de criação do banco não está neste repositório.
3. Ajuste host, usuário e senha em `backend/conexao.php`. O padrão é `localhost:3307`, usuário `root`, banco `barberconnect`.
4. Acesse `http://localhost/barberconnect/initial.php`.

## Autores

- Aquiles Ascar ([@aquilesascar](https://github.com/aquilesascar))
- Rhuan Victor ([@RhuanAzevedo](https://github.com/RhuanAzevedo))

Trabalho de Conclusão de Curso (TCC) do curso Técnico em Informática do IFMG – Campus Ouro Branco.
