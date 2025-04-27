# 1 Introdução

Este documento apresenta o Modelo Entidade-Relacionamento (ER) para o sistema de gestão da Policlínica, denominado Polifarm. O objetivo deste modelo é descrever as entidades, seus atributos e os relacionamentos entre elas, servindo como base para a implementação do banco de dados relacional que sustentará o sistema. A aplicação visa otimizar o gerenciamento de pacientes, agendamentos, serviços médicos e interações entre profissionais de saúde e pacientes, promovendo uma gestão mais eficiente e segura.

# 2 Escopo

O sistema Polifarm foi projetado para gerir as operações de uma policlínica, centralizando as informações de pacientes, serviços médicos, agendamentos, profissionais de saúde, e documentos associados. As funcionalidades incluem agendamento de consultas, registros médicos, emissão de receitas, encaminhamentos, e geração de relatórios. Além disso, o sistema permitirá o acompanhamento do histórico médico dos pacientes, promovendo a integração entre diversos profissionais e a transparência no atendimento.

# 3 Minimundo

O sistema Polifarm objetiva informatizar e facilitar o gerenciamento de pacientes e serviços médicos em uma policlínica. Os principais usuários do sistema incluem pacientes, médicos, enfermeiros, coordenadores administrativos e equipe de recepção. Cada usuário terá um perfil específico de acesso, como médico, paciente, coordenador ou recepcionista, e o sistema permitirá a gestão dos seguintes processos:

Agendamento de consultas médicas

Acompanhamento de histórico médico

Prescrição de medicamentos

Emissão de relatórios médicos e administrativos

Encaminhamentos entre diferentes profissionais de saúde

# 4 Diagrama Entidade-Relacionamento (ER)

Este diagrama ilustra as entidades envolvidas no sistema e os relacionamentos entre elas, abordando os fluxos de dados entre pacientes, médicos, serviços, agendamentos e outros registros relevantes.
https://www.mermaidchart.com/raw/323e2e16-7e62-478b-bcf3-34556a26bce0?theme=dark&version=v0.1&format=svg
# 5 Descrição das Entidades e Atributos

5.1 Paciente

Descrição: Representa os pacientes cadastrados no sistema, com informações pessoais e de contato.
Atributos:

ID (PK): Identificador único do paciente.

nome: Nome completo do paciente.

cpf: Cadastro de Pessoa Física.

endereco: Endereço completo do paciente.

telefone: Número de telefone de contato.

5.2 Serviço

Descrição: Representa os serviços médicos oferecidos pela policlínica, associados aos pacientes.
Atributos:

ID (PK): Identificador único do serviço.

id_paciente (FK): Referência ao paciente que está recebendo o serviço.

nome: Nome do serviço médico.

data_inicio: Data de início do serviço.

data_fim: Data de término do serviço (opcional).

5.3 Profissional

Descrição: Representa os profissionais de saúde que prestam serviços médicos aos pacientes.
Atributos:

ID (PK): Identificador único do profissional.

nome: Nome completo do profissional.

id_perfil (FK): Perfil de acesso do profissional (por exemplo, médico, enfermeiro).

especialidade: Especialidade do profissional.

5.4 Perfil

Descrição: Representa os diferentes perfis de usuários no sistema, como médicos, enfermeiros e recepcionistas.
Atributos:

ID (PK): Identificador único do perfil.

nome: Nome do perfil (exemplo: "Médico", "Enfermeiro", "Recepcionista").

5.5 Agendamento

Descrição: Representa o agendamento de consultas realizadas pelos pacientes.
Atributos:

ID (PK): Identificador único do agendamento.

id_paciente (FK): Referência ao paciente que está realizando o agendamento.

id_profissional (FK): Referência ao profissional de saúde que atenderá o paciente.

especialidade: Especialidade da consulta (ex: clínico geral, cardiologista).

data: Data da consulta.

hora: Hora da consulta.

status: Status do agendamento (ex: agendado, cancelado, realizado).

5.6 Registro Médico

Descrição: Representa os registros médicos gerados a partir dos serviços prestados aos pacientes.
Atributos:

ID (PK): Identificador único do registro médico.

id_servico (FK): Referência ao serviço médico prestado ao paciente.

diagnostico: Diagnóstico do paciente.

condutas: Condutas adotadas pelo profissional.

necessidade_internacao: Indica se o paciente necessita de internação.

5.7 Prescrição

Descrição: Representa as prescrições de medicamentos feitas pelos profissionais de saúde.
Atributos:

ID (PK): Identificador único da prescrição.

id_registro_medico (FK): Referência ao registro médico associado.

id_profissional (FK): Referência ao profissional que fez a prescrição.

nome_medicamento: Nome do medicamento prescrito.

posologia: Dosagem e forma de uso do medicamento.

tipo: Tipo de medicação (ex: oral, injetável).

5.8 Encaminhamento

Descrição: Representa os encaminhamentos feitos por profissionais de saúde para outros serviços ou especialistas.
Atributos:

ID (PK): Identificador único do encaminhamento.

id_registro_medico (FK): Referência ao registro médico associado.

id_profissional (FK): Referência ao profissional que fez o encaminhamento.

motivo: Razão para o encaminhamento.

duracao_esperada: Duração esperada do tratamento ou acompanhamento.

5.9 Orientações Médicas

Descrição: Representa as orientações médicas fornecidas pelos profissionais de saúde aos pacientes, para instruções sobre cuidados, tratamentos e procedimentos.
Atributos:

ID (PK): Identificador único da orientação.

id_registro_medico (FK): Referência ao registro médico associado.

id_profissional (FK): Referência ao profissional que forneceu a orientação.

descricao: Texto com a descrição da orientação médica.

data: Data em que a orientação foi fornecida.

#6. Relacionamentos

6.1 Paciente - Serviço
Cardinalidade: Um-para-Muitos.
Detalhes: Cada paciente pode ter vários serviços médicos prestados.

6.2 Serviço - Registro Médico
Cardinalidade: Um-para-Muitos.
Detalhes: Cada serviço gerará um ou mais registros médicos.

6.3 Profissional - Agendamento
Cardinalidade: Um-para-Muitos.
Detalhes: Cada profissional pode atender vários agendamentos.

6.4 Paciente - Agendamento
Cardinalidade: Um-para-Muitos.
Detalhes: Cada paciente pode realizar vários agendamentos.

6.5 Registro Médico - Prescrição
Cardinalidade: Um-para-Muitos.
Detalhes: Cada registro médico pode ter várias prescrições associadas.

6.6 Registro Médico - Encaminhamento
Cardinalidade: Um-para-Muitos.
Detalhes: Cada registro médico pode gerar vários encaminhamentos.

6.7 Profissional - Prescrição
Cardinalidade: Um-para-Muitos.
Detalhes: Cada profissional pode gerar várias prescrições.

6.8 Profissional - Encaminhamento
Cardinalidade: Um-para-Muitos.
Detalhes: Cada profissional pode gerar vários encaminhamentos.

6.9 Paciente - Orientações Médicas
Cardinalidade: Um-para-Muitos.
Detalhes: Cada paciente pode receber várias orientações médicas.

6.10 Profissional - Orientações Médicas
Cardinalidade: Um-para-Muitos.
Detalhes: Cada profissional pode fornecer várias orientações médicas.

7. Conclusão

O modelo apresentado reflete os principais requisitos do sistema Polifarm, permitindo a rastreabilidade e organização das interações entre pacientes, profissionais de saúde, e serviços médicos. Ele guiará a construção do banco de dados relacional, atendendo aos requisitos de gestão e operacionalização da policlínica.