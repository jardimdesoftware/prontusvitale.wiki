# User Stories – Prontuário Eletrônico para Policlínicas e Farmácias

## 1. Login e Acesso ao Sistema

### US01: Login com E-mail e Senha
**Como** um profissional de saúde,  
**quero** fazer login com meu e-mail e senha,  
**para** acessar o sistema com segurança e iniciar meu atendimento.  

**Detalhamento:**
- Tela de login com validação de e-mail e senha.
- Redirecionamento para o painel correspondente ao perfil de acesso.

### US02: Mensagem para Usuário Não Cadastrado
**Como** um usuário não cadastrado,  
**quero** ser informado sobre como obter acesso ao sistema,  
**para** saber com quem devo entrar em contato.  

**Detalhamento:**
- Mensagem clara orientando a procurar o administrador da instituição.

---

## 2. Primeiro Acesso de Profissionais

### US03: Cadastro Inicial com Perfil
**Como** administrador,  
**quero** cadastrar um novo profissional de saúde com seu respectivo perfil,  
**para** habilitá-lo ao uso do sistema.  

**Detalhamento:**
- Campos obrigatórios: nome, e-mail, especialidade, perfil de acesso.
- Envio automático de e-mail com link de ativação e definição de senha.

---

## 3. Gestão de Pacientes e Prontuário

### US04: Cadastro de Pacientes
**Como** recepcionista,  
**quero** cadastrar novos pacientes,  
**para** que seus dados estejam disponíveis para os profissionais de saúde.  

**Detalhamento:**
- Formulário com CPF, nome, telefone, endereço, dados clínicos iniciais.

### US05: Acesso ao Prontuário por CPF
**Como** médico,  
**quero** acessar o prontuário do paciente via CPF,  
**para** visualizar seu histórico clínico completo.  

**Detalhamento:**
- Histórico com exames, consultas, prescrições e atestados.

## 4. Prescrições e Atestados

### US06: Emissão de Prescrição Digital
**Como** médico,  
**quero** emitir prescrições digitalmente,  
**para** agilizar a entrega de medicamentos ao paciente.  

**Detalhamento:**
- Assinatura digital.

### US07: Emissão de Atestado Médico
**Como** médico,  
**quero** emitir atestados pelo sistema,  
**para** facilitar o processo de comprovação para o paciente.  

**Detalhamento:**
- Formulário padronizado com motivo, CID e tempo de afastamento.

---

## 5. Agendamento e Atendimento

### US08: Agendamento de Consultas
**Como** recepcionista,  
**quero** agendar consultas para os pacientes,  
**para** organizar o fluxo de atendimento da clínica.  

**Detalhamento:**
- Escolha de especialidade, profissional, data e hora.
- Tempo de consulta configurável por especialidade.

### US09: Visualização de Agenda
**Como** profissional de saúde,  
**quero** visualizar minha agenda de atendimentos,  
**para** me preparar para os pacientes do dia.  

**Detalhamento:**
- Listagem com nome do paciente, horário e tipo de consulta.

---

## 6. Acesso Mobile e Atendimento Remoto

### US10: Registro em Atendimento Domiciliar
**Como** profissional de saúde,  
**quero** registrar informações de atendimento remoto (ambulância ou domicílio),  
**para** manter o prontuário atualizado mesmo fora da clínica.  

**Detalhamento:**
- Acesso mobile.

---

## 7. Segurança e Acesso

### US11: Gerenciamento de Acessos
**Como** administrador,  
**quero** controlar os níveis de acesso de cada usuário,  
**para** garantir a segurança dos dados.  

**Detalhamento:**
- Perfis com permissões específicas (visualizar, editar, assinar).

### US12: Registro de Auditoria
**Como** administrador,  
**quero** consultar o histórico de ações realizadas no sistema,  
**para** fins de auditoria e conformidade com a LGPD.  

**Detalhamento:**
- Logs com data, hora, usuário e ação realizada.


_Essas histórias de usuário orientam o desenvolvimento do sistema de prontuário eletrônico, garantindo que ele atenda às reais necessidades dos profissionais envolvidos._
