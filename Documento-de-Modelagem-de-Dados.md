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
![](https://www.mermaidchart.com/raw/323e2e16-7e62-478b-bcf3-34556a26bce0?theme=dark&version=v0.1&format=svg)
## 5. Descrição das Entidades e Atributos

### 5.1 Paciente

Descrição: Representa os pacientes cadastrados no sistema, com informações pessoais e de contato.

| Atributo   | Descrição                                     |
|------------|-----------------------------------------------|
| **ID**     | Identificador único do paciente (PK)          |
| **nome**   | Nome completo do paciente                     |
| **nomeSocial**| Nome social do paciente|
| **cpf**    | Cadastro de Pessoa Física                     |
|**sus**| Número do SUS do paciente|
|**rg**| RG do paciente|
|**nascimento**| Data de nascimento do paciente|
| **telefone** | Número de telefone de contato               |
| **nomeMae**| Nome da mãe do paciente|
| **cep**| CEP do endereço do paciente  |
| **cidade** | Cidade do endereço do paciente |
| **bairro** | Bairro do endereço do paciente |
| **rua** | Rua do endereço do paciente |
| **numero** | Número do endereço do paciente |
| **nomeEmergencia** | Nome do contato de emergência do paciente|
| **parentescoEmergencia** | Parentesco do contato de emergência do paciente |
| **telefoneEmergencia** | Telefone do contato de emergência do paciente |

### 5.2 Serviço

Descrição: Representa os serviços médicos oferecidos pela policlínica, associados aos pacientes.

| Atributo      | Descrição                                          |
|---------------|----------------------------------------------------|
| **ID**        | Identificador único do serviço (PK)               |
| **id_paciente** | Referência ao paciente que está recebendo o serviço (FK) |
| **nome**      | Nome do serviço médico                             |
| **data_inicio** | Data de início do serviço                         |
| **data_fim**  | Data de término do serviço (opcional)             |

### 5.3 Perfil

Descrição: Representa os diferentes perfis de usuários no sistema, como médicos, enfermeiros e recepcionistas.

| Atributo   | Descrição                                     |
|------------|-----------------------------------------------|
| **ID**     | Identificador único do perfil (PK)            |
| **nome**   | Nome do perfil (exemplo: "Médico", "Enfermeiro", "Recepcionista") |

### 5.4 Agendamento

Descrição: Representa o agendamento de consultas realizadas pelos pacientes.

| Atributo      | Descrição                                          |
|---------------|----------------------------------------------------|
| **ID**        | Identificador único do agendamento (PK)          |
| **id_paciente** | Referência ao paciente que está realizando o agendamento (FK) |
| **id_usuario** | Referência ao usuário que atenderá o paciente (FK) |
| **especialidade** | Especialidade da consulta (ex: clínico geral, cardiologista) |
| **data**      | Data da consulta                                  |
| **hora**      | Hora da consulta                                  |
| **status**    | Status do agendamento (ex: agendado, cancelado, realizado) |

### 5.5 Registro Médico

Descrição: Representa os registros médicos gerados a partir dos serviços prestados aos pacientes.

| Atributo         | Descrição                                      |
|------------------|------------------------------------------------|
| **ID**           | Identificador único do registro médico (PK)    |
| **id_servico**   | Referência ao serviço médico prestado ao paciente (FK) |
| **diagnostico**  | Diagnóstico do paciente                        |
| **condutas**     | Condutas adotadas pelo profissional            |
| **necessidade_internacao** | Indica se o paciente necessita de internação |

### 5.6 Prescrição

Descrição: Representa as prescrições de medicamentos feitas pelos profissionais de saúde.

| Atributo         | Descrição                                      |
|------------------|------------------------------------------------|
| **ID**           | Identificador único da prescrição (PK)         |
| **id_registro_medico** | Referência ao registro médico associado (FK) |
| **id_usuario**   | Referência ao usuário que fez a prescrição (FK) |
| **nome_medicamento** | Nome do medicamento prescrito                  |
| **posologia**    | Dosagem e forma de uso do medicamento          |
| **tipo**         | Tipo de medicação (ex: oral, injetável)        |

### 5.7 Encaminhamento

Descrição: Representa os encaminhamentos feitos por profissionais de saúde para outros serviços ou especialistas.

| Atributo          | Descrição                                          |
|-------------------|----------------------------------------------------|
| **ID**            | Identificador único do encaminhamento (PK)        |
| **id_registro_medico** | Referência ao registro médico associado (FK)     |
| **id_usuario**    | Referência ao usuário que fez o encaminhamento (FK) |
| **motivo**        | Razão para o encaminhamento                       |
| **duracao_esperada** | Duração esperada do tratamento ou acompanhamento  |

### 5.8 Orientações Médicas

Descrição: Representa as orientações médicas fornecidas pelos profissionais de saúde aos pacientes, para instruções sobre cuidados, tratamentos e procedimentos.

| Atributo          | Descrição                                          |
|-------------------|----------------------------------------------------|
| **ID**            | Identificador único da orientação (PK)            |
| **id_registro_medico** | Referência ao registro médico associado (FK)     |
| **id_usuario**    | Referência ao usuário que forneceu a orientação (FK) |
| **descricao**     | Texto com a descrição da orientação médica         |
| **data**          | Data em que a orientação foi fornecida            |

### 5.9 **Nota Multiprofissinal**

Descrição: Representa as notas adicionadas por múltiplos profissionais de saúde, relacionadas a um paciente. Essas notas podem ser usadas para registrar observações importantes durante o acompanhamento do paciente.

| Atributo         | Descrição                                      |
|------------------|------------------------------------------------|
| **ID**           | Identificador único da nota (PK)              |
| **PatientId**    | Referência ao paciente relacionado à nota (FK) |
| **UserId**       | Referência ao usuário (profissional de saúde) que fez a anotação (FK) |
| **Text**         | Texto com o conteúdo da nota                   |
| **Date**         | Data em que a nota foi registrada             |

### 5.10 **Anamnesia**

Descrição: Representa a anamnesia registrada do paciente.

| Atributo                      | Tipo      | Descrição                                                                 |
|-------------------------------|-----------|---------------------------------------------------------------------------|
| ID                            | int       | Identificador único da anamnese (PK).                                      |
| PressaoArterial               | decimal   | Pressão arterial do paciente.                                              |
| Glicose                       | decimal   | Nível de glicose no sangue do paciente.                                   |
| Temperatura                   | decimal   | Temperatura corporal do paciente.                                         |
| FrequenciaRespiratoria        | decimal   | Frequência respiratória do paciente.                                      |
| TipoSanguineo                 | string    | Tipo sanguíneo do paciente.                                               |
| Peso                          | decimal   | Peso do paciente.                                                         |
| FrequenciaCardiaca            | decimal   | Frequência cardíaca do paciente.                                           |
| SaturacaoOximetrica           | decimal   | Saturação de oxigênio no sangue do paciente.                              |
| Altura                        | decimal   | Altura do paciente.                                                       |
| TipoAlergias                  | string    | Tipo de alergias do paciente.                                             |
| TipoAntecedentesPatologicos   | string    | Tipo de antecedentes patológicos do paciente.                             |
| TipoMedicacaoEmUso            | string    | Tipo de medicação em uso pelo paciente.                                   |
| HipoteseMedica                | string    | Hipótese médica sobre a condição do paciente.                             |
| CirurgiasAnteriores          | string    | Cirurgias anteriores do paciente.                                         |
| ID_RegistroMedico             | int       | Identificador do registro médico associado à anamnese (FK).               |
| StatusClassificacao           | string    | Status de classificação da anamnese (ex: completa, incompleta).            |
| SinaisESintomas               | string    | Sinais e sintomas observados no paciente.                                 |

### 5.11 **Certificados Médicos**

Descrição: Representa os certificados médicos/atestados emitidos pelo profissional.

| Atributo              | Tipo    | Descrição                                                           |
|-----------------------|---------|---------------------------------------------------------------------|
| ID                    | int     | Identificador único do atestado (PK).                               |
| ID_RegistroMedico     | int     | Identificador do registro médico associado ao atestado (FK).       |
| ID_Profissional       | int     | Identificador do profissional de saúde que emitiu o atestado (FK). |
| Texto                 | text    | Texto do atestado médico.                                           |
| DataEmissao           | date    | Data de emissão do atestado médico.                                 |

### 5.12 **Usuario**

Descrição: Representa o usuario do sistema.

| Atributo              | Tipo    | Descrição                                                           |
|-----------------------|---------|---------------------------------------------------------------------|
| ID                    | int     | Identificador único do usuario(PK).                               |
| PerfilId       | int     | Identificador do perfil (FK). |
| Nome                 | text    | Nome do usuario.                                           |

# 6. Relacionamentos

Os relacionamentos entre as entidades no sistema são fundamentais para garantir a integridade e a comunicação entre os dados. Abaixo estão descritos os principais relacionamentos entre as entidades.

## 6.1 Relacionamento entre Paciente e Serviço

- **Tipo de Relacionamento**: 1:N (Um paciente pode receber vários serviços)
- **Descrição**: Cada paciente pode estar associado a vários serviços médicos. Esse relacionamento é representado pela chave estrangeira **id_paciente** na entidade **Serviço**, que se refere ao **ID** da entidade **Paciente**.

## 6.2 Relacionamento entre Paciente e Agendamento

- **Tipo de Relacionamento**: 1:N (Um paciente pode ter vários agendamentos)
- **Descrição**: Cada paciente pode realizar vários agendamentos de consultas. O relacionamento é representado pela chave estrangeira **id_paciente** na entidade **Agendamento**, que se refere ao **ID** da entidade **Paciente**.

## 6.3 Relacionamento entre Agendamento e Usuário

- **Tipo de Relacionamento**: N:1 (Vários agendamentos podem ser associados a um único usuário)
- **Descrição**: Cada agendamento de consulta é associado a um **Usuário** (como médico ou outro profissional de saúde). Esse relacionamento é representado pela chave estrangeira **id_usuario** na entidade **Agendamento**, que se refere ao **ID** da entidade **Usuário**.

## 6.4 Relacionamento entre Paciente e Registro Médico

- **Tipo de Relacionamento**: 1:N (Um paciente pode ter vários registros médicos)
- **Descrição**: Cada paciente pode ter vários registros médicos associados aos serviços que recebeu. O relacionamento é representado pela chave estrangeira **id_servico** na entidade **Registro Médico**, que se refere ao **ID** da entidade **Serviço**, e esse serviço está relacionado ao **Paciente** através do **ID**.

## 6.5 Relacionamento entre Registro Médico e Prescrição

- **Tipo de Relacionamento**: 1:N (Um registro médico pode ter várias prescrições)
- **Descrição**: Cada registro médico pode gerar várias prescrições de medicamentos. Esse relacionamento é representado pela chave estrangeira **id_registro_medico** na entidade **Prescrição**, que se refere ao **ID** da entidade **Registro Médico**.

## 6.6 Relacionamento entre Registro Médico e Encaminhamento

- **Tipo de Relacionamento**: 1:N (Um registro médico pode ter vários encaminhamentos)
- **Descrição**: Cada registro médico pode gerar vários encaminhamentos para outros serviços ou especialistas. Esse relacionamento é representado pela chave estrangeira **id_registro_medico** na entidade **Encaminhamento**, que se refere ao **ID** da entidade **Registro Médico**.

## 6.7 Relacionamento entre Registro Médico e Orientações Médicas

- **Tipo de Relacionamento**: 1:N (Um registro médico pode gerar várias orientações médicas)
- **Descrição**: Cada registro médico pode gerar várias orientações médicas fornecidas aos pacientes. Esse relacionamento é representado pela chave estrangeira **id_registro_medico** na entidade **Orientações Médicas**, que se refere ao **ID** da entidade **Registro Médico**.

## 6.8 Relacionamento entre Nota Multiprofissinal e Paciente

- **Tipo de Relacionamento**: N:1 (Várias notas podem ser associadas a um único paciente)
- **Descrição**: Cada nota registrada por um profissional de saúde está associada a um paciente. Esse relacionamento é representado pela chave estrangeira **PatientId** na entidade **MultiProfessionalNotes**, que se refere ao **ID** da entidade **Paciente**.

## 6.9 Relacionamento entre Nota Multiprofissinal e Usuário

- **Tipo de Relacionamento**: N:1 (Várias notas podem ser associadas a um único usuário)
- **Descrição**: Cada nota registrada é associada a um usuário (profissional de saúde). Esse relacionamento é representado pela chave estrangeira **UserId** na entidade **MultiProfessionalNotes**, que se refere ao **ID** da entidade **Usuário**.

## 6.10 Relacionamento entre Usuário e Perfil

- **Tipo de Relacionamento**: 1:N (Um usuário pode ter apenas um perfil, mas um perfil pode ser associado a vários usuários)
- **Descrição**: Cada usuário é associado a um perfil, que define seu tipo (como médico, enfermeiro, recepcionista). Esse relacionamento é representado pela chave estrangeira **id_perfil** na entidade **Usuário**, que se refere ao **ID** da entidade **Perfil**.

## 6.11 Relacionamento entre Registro Médico e Anamnese

- **Tipo de Relacionamento**: 1:1 (Um registro médico tem uma anamnese)
- **Descrição**: Cada registro médico pode estar associado a uma única anamnese. Esse relacionamento é representado pela chave estrangeira **id_registro_medico** na entidade **Anamnese**, que se refere ao **ID** da entidade **Registro Médico**.

## 6.12 Relacionamento entre Registro Médico e Certificados Médicos (Atestados)

- **Tipo de Relacionamento**: 1:N (Um registro médico pode gerar vários atestados)
- **Descrição**: Cada registro médico pode gerar vários atestados médicos. Esse relacionamento é representado pela chave estrangeira **id_registro_medico** na entidade **Certificados Médicos**, que se refere ao **ID** da entidade **Registro Médico**.


# 7 Conclusão

O modelo apresentado reflete os principais requisitos do sistema Polifarm, permitindo a rastreabilidade e organização das interações entre pacientes, profissionais de saúde, e serviços médicos. Ele guiará a construção do banco de dados relacional, atendendo aos requisitos de gestão e operacionalização da policlínica.