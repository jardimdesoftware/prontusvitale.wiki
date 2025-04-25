
# Documento de Requisitos

---

## 1. Introdução  

### 1.1 Justificativa

O avanço da tecnologia na área da saúde tem promovido a necessidade de soluções digitais que otimizem a gestão de atendimentos e o armazenamento seguro de dados clínicos. Nesse contexto, propõe-se o desenvolvimento de um Sistema de Prontuário Eletrônico voltado para o uso em policlínicas e farmácias, com o objetivo de informatizar o processo de atendimento, reduzir o uso de documentos físicos e facilitar o acompanhamento do histórico de saúde dos pacientes.

O Prontuário Eletrônico para Policlínicas e Farmácias é um sistema desenvolvido para otimizar a gestão de atendimentos e registros clínicos, garantindo segurança, eficiência e acessibilidade. Ele permite o cadastro de pacientes e profissionais, o agendamento de consultas, a geração de prescrições digitais e relatórios multiprofissionais, além de oferecer suporte a atendimentos remotos, como registros de informações em ambulâncias ou atendimentos domiciliares. O sistema será desenvolvido de forma a garantir a conformidade com a legislação vigente, como a Lei Geral de Proteção de Dados (LGPD), assegurando o sigilo e a integridade das informações.

### 1.2 Objetivos  
Este documento descreve os requisitos do sistema de Prontuário Eletrônico para Farmácias e Policlínicas. Seu propósito é fornecer clareza tanto para os desenvolvedores, durante a implementação, quanto para os usuários e gestores, ao compreenderem as funcionalidades e escopo do sistema.

### 1.3 Escopo  
O sistema proposto visa digitalizar o processo de atendimento clínico, permitindo o cadastro de pacientes e profissionais, agendamento de consultas, emissão de prescrições, registro de atendimentos e geração de relatórios. O foco está em garantir acessibilidade, segurança e facilidade de uso, mesmo fora do ambiente hospitalar.

---

## 2. Descrição Geral  

### 2.1 Perfis de Usuários  

- **Administrador/Gestão:** Responsável pela criação e gerenciamento de usuários, permissões e manutenção básica do sistema.  
- **Médico:** Registra atendimentos, emite prescrições, acessa histórico do paciente.  
- **Recepcionista:** Cadastra pacientes e agenda consultas.  
- **Enfermeiro:** Realiza triagem e alguns tratamentos.
- **Profissional de Saúde:** Realiza os acompanhamentos e alguns tratamentos.
- **Paciente:** Acesso restrito às próprias informações.  

---

### 2.2 Requisitos Funcionais  

| ID | Requisito | História do Usuário | Prioridade | Critério de Aceitação | 
|----|-----------|----------------------|------------|------------------------|
| RF01 | Cadastro de Pacientes | Como recepcionista, quero cadastrar pacientes com seus dados pessoais e histórico básico, para que seja possível iniciar atendimentos e manter um registro clínico confiável. | Essencial | O sistema aceita nome, CPF, endereço, telefone e histórico resumido. |
| RF02 | Triagem | Como enfermeiro, quero registrar sinais vitais e queixas iniciais do paciente, para preparar o atendimento médico. | Essencial | Permite salvar temperatura, pressão, frequência cardíaca, e observações. |
| RF03 | Registro Clínico | Como médico, quero registrar detalhes do atendimento clínico, incluindo anamnese, para documentar o quadro do paciente. | Essencial | Campos para anamnese, diagnóstico, condutas e internação. |
| RF04 | Emissão de Prescrições | Como médico, quero gerar prescrições digitais com medicamento e posologia, para orientar o paciente de forma legal e segura. | Essencial | Permite escolher medicamentos convencionais ou especiais e informar sua posologia.|
| RF05 | Emissão de Atestados | Como médico, quero emitir atestados personalizados conforme a necessidade do paciente, para justificar condições clínicas. | Essencial | Campo de texto livre com validade legal. |
| RF06 | Prontuário Integrado (CROSS) | Como profissional, quero acessar a plataforma CROSS por link, para encaminhar pacientes de alta complexidade. | Desejável | Link funcional visível no sistema para acesso à plataforma externa. |
| RF07 | Histórico de Exames | Como profissional, quero visualizar a aba com histórico de exames do paciente, para acompanhar sua evolução. | Essencial | Listagem por data com tipo de exame e resultado (se houver). |  
| RF08 | Acompanhamento e Tratamentos | Como profissional de saúde, quero registrar acompanhamentos com data, nome e especialidade, para documentar a evolução do tratamento. | Essencial | Campo de texto livre com data e identificação automática do profissional. |
| RF09 | Cadastro de Usuários | Como administrador, quero cadastrar usuários com níveis de acesso (Admin, Gestão, Recepção, Médico, Enfermeiro, Profissional de Saúde), para manter a organização e segurança do sistema. | Essencial | Sistema permite definir o perfil de acesso ao cadastrar. |
| RF10 | Agendamento de Consultas | Como recepcionista, quero agendar consultas por especialidade, data e horário, para organizar o fluxo de atendimentos. | Essencial | Exibe a disponibilidade dos profissionais e confirma o agendamento. |  
| RF11 | Acesso por CPF | Como profissional, quero acessar o prontuário do paciente pelo CPF, para tornar o atendimento mais ágil. | Essencial | Campo de busca por CPF com retorno direto ao prontuário. |  
| RF12 | Relatórios do Paciente | Como profissional, quero gerar relatórios sobre o histórico e atendimentos do paciente, para análise clínica ou administrativa. | Essencial | Geração automática com opção de exportação. |  
| RF13 | Estatísticas do Sistema | Como gestor, quero ver dados como número de pacientes por dia, tipos de atendimento e profissionais ativos, para auxiliar na gestão da unidade. | Desejável | Dashboard com gráficos e filtros de análise. |
| RF14 | Assinatura Digital | Como profissional, quero assinar digitalmente documentos clínicos, para garantir validade legal e segurança. | Desejável | Sistema exige autenticação para assinatura e gera QR Code. | 
| RF15 | Acessibilidade | Como usuário com deficiência, quero acessar o sistema com recursos acessíveis, para garantir usabilidade inclusiva. | Desejável | Compatível com leitores de tela, alto contraste e navegação por teclado. |

---

### 2.3 Requisitos Não Funcionais  

- **Desempenho:** O sistema deve responder rapidamente as principais operações.  
- **Segurança:** Deve garantir proteção de dados conforme a LGPD, com autenticação segura e trilhas de auditoria.  
- **Usabilidade:** Interface amigável e de fácil navegação, com baixa curva de aprendizado.  
- **Escalabilidade:** Suporte à adição de novas funcionalidades e perfis sem reestruturação.  
- **Compatibilidade:** Funciona em navegadores modernos (Chrome, Firefox, Safari). 

## 3 User stories

| ID   | Requisito Funcional                | História de Usuário                                                                                  | Critério de Avaliação                                                                                  | Cenário                                                                                         |
|------|------------------------------------|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|
| US01 | RF01 – Cadastro de Pacientes       | Como recepcionista, quero cadastrar pacientes com nome, nome social, nome da mãe, CPF, endereço e telefone, para iniciar o atendimento. | O sistema aceita e valida nome, CPF, endereço e telefone; exibe mensagem de sucesso.                  | Recepcionista cadastra paciente e vê registro na lista de busca.                                |
| US02 | RF01 – Cadastro de Pacientes       | Como recepcionista, quero editar dados cadastrais de um paciente, para corrigir informações.         | Alterações são salvas e refletidas imediatamente no cadastro.                                          | Recepcionista altera telefone e vê o novo número salvo.                                         |
| US03 | RF01 – Cadastro de Pacientes       | Como recepcionista, quero buscar pacientes por CPF ou nome, para agilizar o atendimento.              | Busca retorna resultados correspondentes.                                     | Recepcionista digita CPF e obtém o prontuário correto.                                       |
| US04 | RF02 – Triagem                     | Como enfermeiro, quero registrar sinais vitais (pressão, temperatura, FC), para preparar a consulta. | Todos os campos de sinais vitais necessário para o atual atendimento devem ser preenchidos e salvos.                         | Triagem salva com sucesso.                                         |
| US05 | RF02 – Triagem                     | Como enfermeiro, quero anotar alergias, antecedentes patológicos, medicamentos em uso, cirurgias prévias e sinais e sintomas, para orientar o médico.                   | Campo necessários preenchidos e salvos corretamente.                           | Enfermeiro registra “dor abdominal há 2 dias” e vê a anotação no prontuário.                    |
| US06 | RF03 – Registro Clínico            | Como médico, quero realizar o registro clinico documentando necessidades psicobiológicas, Neurológicas e Cardiológicas.           | Campos necessários são preenchidos e salvos no prontuário.                                                 | Médico preenche anamnese e vê o texto salvo na ficha clínica.                                   |
| US07 | RF03 – Registro Clínico            | Como médico, quero registrar a orientação do tratamento. | Conduta deve permitir seleção de itens pré-definidos e texto livre; deve ser salva.                   | Médico registra ibuprofeno e repouso, e vê a conduta salva.                                      |
| US08 | RF03 – Registro Clínico            | Como médico, quero solicitar encaminhamento com justificativa, para casos que exigem cuidado prolongado. | Solicitação inclui motivo e duração prevista; registro aparece no histórico.                           | Médico solicita encaminhamento e vê entrada no histórico.            |
| US09 | RF04 – Emissão de Prescrições      | Como médico, quero gerar prescrições digitais com medicamento, posologia e forma de uso.             | Deve conter campos para medicamento, tipo (convencional/especial) e posologia. | Médico emite prescrição digital e pode imprimir.                          |
| US10 | RF04 – Emissão de Prescrições      | Como médico, quero diferenciar medicamentos convencionais de especiais na prescrição, para maior segurança. | Sistema apresenta opção de seleção do tipo de medicamento e marca visualmente a categoria.          | Médico escolhe medicamento especial e vê o indicador de “Especial” na prescrição.               |
| US11 | RF05 – Emissão de Atestados        | Como médico, quero emitir atestados com texto livre, para justificar afastamentos.                   | Texto livre e datas de início/fim devem ser preenchidos e atestado anexado ao prontuário.             | Médico gera atestado de 3 dias por condição clínica e vê o PDF disponível para download.        |
| US12 | RF06 – Prontuário Integrado (CROSS)| Como médico, quero acessar a plataforma Cross via link no prontuário, para encaminhar casos complexos. | Link deve abrir em nova aba e registro de encaminhamento é salvo no histórico.                        | Médico clica no link e a plataforma Cross abre em nova aba.                                     |
| US13 | RF07 – Histórico de Exames         | Como profissional de saúde, quero consultar o histórico de exames do paciente, para avaliar resultados. | Lista exibe data, tipo de exame e resultado (quando houver) em ordem cronológica.                     | Profissional acessa aba de exames e vê hemograma de 01/04/2025 com resultado “normal”.          |
| US14 | RF07 – Histórico de Exames         | Como profissional de saúde, quero anexar laudos de novos exames no prontuário, para completar o histórico. | Upload de PDF ou imagem é permitido e arquivo anexado aparece na lista de exames.                    | Técnico anexa PDF de radiografia e vê link para download no prontuário.                         |
| US15 | RF08 – Acompanhamento e Tratamentos| Como fisioterapeuta, quero registrar observações de tratamento com data e meu nome, para documentar evolução. | Cada anotação deve registrar texto, data e identificação do profissional.                              | Fisioterapeuta anota “alongamento diário” e vê entrada com data e nome.                         |
| US16 | RF08 – Acompanhamento e Tratamentos| Como enfermeiro, quero consultar todas as anotações multiprofissionais, para entender o histórico de cuidados.| Sistema mostra ordenação cronológica e identifica o profissional em cada entrada.                    | Enfermeiro abre seção de acompanhamento e vê entradas da fisioterapia e nutrição.              |
| US17 | RF09 – Cadastro de Usuários        | Como administrador, quero cadastrar novo usuário com perfil (Admin, Gestão, Médico, etc.), para definir acessos. | Perfil selecionado em lista e permissão correspondente.                          | Admin cria “Dr. João” com perfil Médico e verifica acesso restrito.                             |
| US18 | RF09 – Cadastro de Usuários        | Como administrador, quero editar ou desativar usuários, para manter o sistema seguro.                 | Alterações de perfil e status (ativo/inativo) são aplicadas e registradas no log.                     | Admin desativa recepcionista e ela perde acesso imediatamente.                                 |
| US19 | RF10 – Agendamento de Consultas    | Como recepcionista, quero agendar consulta por especialidade, data e horário, para organizar atendimentos.| Sistema exibe disponibilidade e confirma agendamento; conflitos são sinalizados.                      | Recepcionista agenda cardiologia para 20/04/2025 às 14h e recebe confirmação.                   |
| US20 | RF10 – Agendamento de Consultas    | Como recepcionista, quero cancelar ou reagendar consultas, para ajustar imprevistos.                  | Opções de cancelar e reagendar atualizam a agenda.                             | Paciente liga e recepcionista reagenda consulta para outra data.                               |
| US21 | RF11 – Acesso por CPF              | Como profissional de saúde, quero buscar prontuário pelo CPF, para agilizar atendimento.              | Busca retorna prontuário completo.                                                  | Médico digita CPF e acessa histórico do paciente sem precisar do nome.                         |
| US22 | RF12 – Relatórios do Paciente      | Como gestor, quero gerar relatório completo do histórico de um paciente, para análise clínica.        | Relatório reúne registros clínicos, prescrições e acompanhamentos; permite exportar PDF.               | Gestor seleciona paciente e baixa relatório em PDF.                                           |
| US23 | RF12 – Relatórios do Paciente      | Como profissional, quero filtrar relatórios por período, para focar em atendimentos específicos.       | Filtros de data de início e fim limitam corretamente o conteúdo gerado.                               | Profissional gera relatório de atendimentos entre 01/04/2025 e 15/04/2025.                     |
| US24 | RF13 – Estatísticas do Sistema     | Como gestor, quero ver número de pacientes atendidos por dia e por especialidade, para avaliar demanda.| Dashboard mostra contadores diários e por especialidade em tempo real.                              | Gestor acessa painel e vê que 12 pacientes foram atendidos hoje em Clínica Geral.             |
| US25 | RF13 – Estatísticas do Sistema     | Como gestor, quero exportar estatísticas em CSV ou XLS, para análise externa.                         | Botão de exportação gera arquivo com colunas corretas e dados completos.                             | Gestor baixa CSV com dados de abril de 2025.                                                 |
| US26 | RF14 – Assinatura Digital          | Como profissional de saúde, quero assinar digitalmente documentos, para garantir validade legal.      | Assinatura exige 2FA que valida documento.                                             | Médico assina prescrição e sua assinatura é reconhecida                      |
| US27 | RF14 – Assinatura Digital          | Como sistema, quero validar assinatura digital ao acessar documento, para garantir autenticidade.      | QR Code ou hash é conferido e exibe status “válido” ou “inválido”.                                   | Usuário escaneia QR Code e vê mensagem de “assinatura válida”.                                |
| US28 | RF15 – Acessibilidade              | Como usuário com deficiência visual, quero navegar por teclado e atalhos, para acessar o sistema.       | Todas as funções principais são acionáveis via teclado sem uso de mouse.                              | Usuário navega pelo menu principal usando somente Tab e Enter.                               |
| US29 | RF15 – Acessibilidade              | Como usuário com leitor de tela, quero que o conteúdo seja narrado corretamente, para interagir sem barreiras. | Elementos têm labels ARIA e estrutura semântica compatível; leitor exibe informações-chave.           | Usuário abre prontuário e ouve campos corretamente narrados pelo leitor de tela.              |

