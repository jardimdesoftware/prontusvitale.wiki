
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
- **Enfermeiro:**vpensar numa descricao
- **Profissional de Saúde:** vpensar numa descricao 
- **Paciente:** Acesso restrito às próprias informações.  

---

### 2.2 Requisitos Funcionais  

| Requisito | História do Usuário | Prioridade | Critério de Aceitação | Cenários |  
|-----------|----------------------|------------|------------------------|----------|  
| Cadastro de Pacientes | Como recepcionista, quero cadastrar pacientes com dados pessoais e histórico clínico, para registrar os atendimentos. | Essencial | O sistema aceita dados como nome, CPF, endereço, histórico médico. | Cenário: paciente é cadastrado com sucesso e aparece na lista de busca. |  
| Cadastro de Profissionais | Como administrador, quero cadastrar médicos, farmacêuticos e recepcionistas, para controlar o acesso ao sistema. | Essencial | Profissionais são cadastrados com perfil definido (médico, farmacêutico, recepção). | Cenário: administrador cria novo usuário com perfil médico. |  
| Agendamento de Consultas | Como recepcionista, quero agendar consultas por especialidade, data e horário. | Essencial | O sistema exibe disponibilidade e confirma agendamentos. | Cenário: consulta agendada e confirmada com notificação. |  
| Registro de Atendimento | Como profissional de saúde, quero registrar informações clínicas em cada atendimento. | Essencial | Permite salvar queixas, diagnósticos, condutas e prescrições. | Cenário: médico registra atendimento completo com sucesso. |  
| Emissão de Prescrições | Como médico, quero gerar prescrições digitais com validade legal. | Essencial | Prescrição possui assinatura digital e QR Code. | Cenário: prescrição é gerada. |  
| Histórico do Paciente | Como profissional, quero acessar o histórico clínico do paciente. | Essencial | Exibe todos os atendimentos anteriores com detalhes. | Cenário: médico revisa evolução do tratamento de um paciente. |  
| Controle de Permissões | Como administrador, quero definir permissões por perfil. | Essencial | Cada usuário acessa apenas as funções permitidas. | Cenário: recepcionista não tem acesso a prescrições. |  

---

### 2.3 Requisitos Não Funcionais  

- **Desempenho:** O sistema deve responder rapidamente as principais operações.  
- **Segurança:** Deve garantir proteção de dados conforme a LGPD, com autenticação segura e trilhas de auditoria.  
- **Usabilidade:** Interface amigável e de fácil navegação, com baixa curva de aprendizado.  
- **Escalabilidade:** Suporte à adição de novas funcionalidades e perfis sem reestruturação.  
- **Compatibilidade:** Funciona em navegadores modernos (Chrome, Firefox, Safari).    
