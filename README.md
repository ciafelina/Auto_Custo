# Alto Custo

Academic team project · Projeto acadêmico em equipe · Grupo 5 — Univesp

[Português (Brasil)](#português-brasil)

Alto Custo is a web application for managing medication inventory and pickup requests. A Delphi/Horse API and SQL Server support a web frontend built with HTML, CSS, and JavaScript.

- Patients can check available medications and follow their own requests.
- Staff can manage inventory, approve requests, and record medication pickups. The system reserves stock when a request is created and adjusts it if the request is canceled.
- The application includes role-based access, low-stock alerts, and password recovery by email.

## Português (Brasil)

O Alto Custo é uma aplicação web para gestão de estoque de medicamentos e solicitações de retirada. O projeto reúne uma API em Delphi com Horse e SQL Server e uma interface em HTML, CSS e JavaScript.

- Pacientes podem consultar os medicamentos disponíveis e acompanhar suas próprias solicitações.
- A equipe pode gerenciar o estoque, aprovar solicitações e registrar retiradas. O sistema reserva o saldo ao criar um pedido e ajusta o estoque em caso de cancelamento.
- A aplicação oferece controle de acesso por perfil, alertas de estoque baixo e recuperação de senha por e-mail.

## Demo · Demonstração

The stock screen after a patient submits a request for two units. The interface shows the confirmation and the updated balance. Captured locally with fictional data and simulated API responses.

Tela de estoque após o envio de uma solicitação de duas unidades. A interface mostra a confirmação do pedido e o saldo atualizado. Captura local com dados fictícios e respostas simuladas da API.

![Confirmação de solicitação e saldo de estoque no Alto Custo](docs/solicitacao-demo.png)

## Local setup · Execução local

1. Prepare a development SQL Server database and configure the API. / Prepare um banco SQL Server de desenvolvimento e configure a API. [Guide / Guia](docs/configuracao.md)
2. Build and run the Delphi project. / Compile e execute o projeto Delphi. [ProjetoFaculdade.dpr](ProjetoFaculdade.dpr)
3. Serve the frontend locally and configure the API address. / Sirva o frontend localmente e configure o endereço da API. [Frontend](Front_End/) · [API address / Endereço da API](Front_End/config.js)

## Documentation · Documentação

- Automated tests / Testes automatizados. [Test guide / Guia de testes](tests/README.md)
- Password recovery / Recuperação de senha. [Flow / Fluxo](docs/recuperacao-senha.md) · [QA checklist / Roteiro de QA](docs/qa-recuperacao-senha.md)
- Deployment history / Histórico de publicação. [Deployment notes / Notas de publicação](docs/deploy-alto-custo.md)
- Team walkthrough / Apresentação da equipe. [Changes and walkthrough / Melhorias e roteiro](docs/explicacao-melhorias-grupo-5.md)
- Local configuration and secrets / Configuração local e segredos. [Repository guide / Guia do repositório](docs/seguranca-repositorio.md)
