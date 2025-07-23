# 👋 Olá, você está na Wiki do Prontuário Eletrônico para Policlínicas e Farmácias!

Aqui você vai encontrar todos os documentos existentes de nosso projeto, para otimizar sua busca.

Sprint Report: [Canva](https://www.canva.com/design/DAGhpgiz130/egTuhDOkyuGhuHaLBEiWcg/edit?utm_content=DAGhpgiz130&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

Confira o protótipo: [Figma](https://www.figma.com/design/VhtGGbmfNwb0UPLYDx33U3/Prototipo-Prontuario-Eletronico-para-Farm%C3%A1cias-e-Policl%C3%ADnica?node-id=0-1&t=iwAvSqUn8o1SuAqT-1)

Confira nossa apresentação: [Vídeo da Apresentação](https://drive.google.com/file/d/1PbbS-RKdrfVAxj5--CN__IfIwBzOAMzw/view)

# 🔎 Visão Geral do Projeto

O Prontuário Eletrônico para Policlínicas e Farmácias é uma solução digital projetada para otimizar a gestão de atendimentos e registros clínicos de forma segura e eficiente. O sistema facilita o cadastro de pacientes e profissionais, agendamento de consultas, e geração de prescrições digitais e relatórios multiprofissionais. Com acesso via web, oferece suporte a atendimentos remotos, permitindo o registro de informações no prontuário, independentemente da situação, como em ambulâncias ou atendimentos domiciliares.

Seu principal objetivo é melhorar a experiência de pacientes e profissionais de saúde, aumentando a agilidade, garantindo conformidade com os processos e promovendo um ambiente de atendimento mais eficiente e seguro.

# 👥 Equipe do Projeto
## 1. Fátima Cristina
* Função: UI/UX
* Github: [crissilvacs](https://github.com/crissilvacs)

## 2. José Neto
* Função: Dev Front-End
* Github: [JoseNNeto](https://github.com/JoseNNeto)

## 3. José Mirosmar
* Função: Dev Back-End
* Github: [sudown](https://github.com/sudown)

## 4. Tomas Braz
* Função: DevSecOps
* Github: [Tomas025](https://github.com/Tomas025)

# 📚 Documentação/Marcos

### Contexto de Engenharia de Software
- [Termo de Abertura do Projeto (TAP)](./Termo-de-Abertura-do-Projeto-(TAP))
- [Análise de Concorrência](./Análise-de-Concorrência)
- [Documento de Visão](./Documento-de-Visão)
- [Documento de Requisitos](./Documento-de-Requisitos)
- [Documento de Arquitetura de Desenvolvimento](./Documento-de-Arquitetura-de-Desenvolvimento)
- [Documento de Modelagem de Dados](./Documento-de-Modelagem-de-Dados)
- [Plano de Testes](./Plano-de-Testes)
- [Manual de uso do sistema](./Manual-de-Uso-do-Sistema)
* Processo de Criação dos Testes Unitários:

## Contexto de Segurança
  * [Modelagem de Ameaças](./Documento-de-Modelagem-de-Ameaças)
  * [Guia de Boas Práticas de Desenvolvimento Seguro](./Guia-de-Boas-Práticas-de-Desenvolvimento-Seguro)

## Contexto de Infra
  * [Guia de Execução e Configuração com docker e docker compose](./Guia-de-Execução-e-Configuração-com-Docker-e-Docker-Compose)
  * [Guia DevSecOps (CI/CD e Deploy)](./Guia-DevSecOps)

# 🎯 Marcos 
✅❌
## Contexto de Segurança
  * Zero vulnerability alerts no github:
  * Critérios de Qualidade de Código no SonarQube (Mínimo de 70% de testes, 0 bugs críticos e 0 vulnerabilidades críticas):
  * Certificados SSL atrelado ao domínio com proxy reverso:
  * Cumprir a academia PortSwigger

## Contexto de Infra
  * Aplicação conteinerizada:
  * Início de esteira de CI e CD (lint, testes, análise da imagem (docker scout - 0 vulnerabilidades críticas):
  * Image build e container registry - no seu repo do [github](https://docs.github.com/pt/packages/working-with-a-github-packages-registry/working-with-the-container-registry)):
  * VM rodando como IaaS em uma nuvem:
  * Aplicação conteinerizada rodando nessa VM:
  * Nome de domínio para a aplicação
  * Esteira completa de CI e CD (+ SAST, DAST, portainer):
  * Monitoramento da aplicação e da VM:


