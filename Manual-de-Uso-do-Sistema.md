# Manual de Uso do Sistema (Prontus Vitale): Prontuário Eletrônico para Farmácias e Policlínicas

## 1. Introdução

### 1.1. Objetivo do Sistema

O **Prontuário Eletrônico para Farmácias e Policlínicas** foi desenvolvido para centralizar, automatizar e simplificar a gestão de informações de pacientes, atendimentos, tratamentos e procedimentos, garantindo um controle eficiente e seguro dos dados de saúde em ambientes de farmácias e policlínicas. O sistema visa otimizar o fluxo de trabalho dos profissionais de saúde, facilitar o acesso ao histórico do paciente e agilizar processos como prescrições, exames e agendamentos.

### 1.2. Perfis de Usuário

O sistema possui diferentes perfis, cada um com permissões e visualizações específicas para suas responsabilidades no fluxo de atendimento e gestão de dados de pacientes:

* **Médico/Profissional de Saúde/Farmacêutico/Enfermeiro :** Acesso a prontuários, realização de consultas, prescrições, solicitação de exames, emissão de atestados e acompanhamento de tratamentos.
* **Administrador:** Controle total sobre o sistema, incluindo cadastro e gerenciamento de usuários (profissionais) e configurações gerais.

## 2. Primeiros Passos

### 2.1. Acessando o Sistema

Para acessar o sistema, utilize o link fornecido e insira seu e-mail e senha nos campos indicados.

![Tela de Login do Sistema]

* **Email:** Digite seu endereço de e-mail cadastrado.
* **Senha:** Digite sua senha de segurança.
* **Esqueceu sua senha?:** Clique neste link para iniciar o processo de recuperação de senha.
* **Entrar:** Clique para acessar o sistema.

### 2.2. Recuperação de Senha

Caso você tenha esquecido sua senha ou precise redefini-la, clique em "Esqueceu sua senha?" na tela de login.

![Tela de Recuperação de Senha]

* **Email:** Digite o e-mail cadastrado em sua conta.
* **Código de acesso:** Insira o código de acesso que será enviado para o seu e-mail.
* **Nova senha:** Digite sua nova senha.
* **Confirma nova senha:** Digite novamente sua nova senha para confirmação.
* **Entrar:** Clique para concluir a redefinição da senha e acessar o sistema.

### 2.3. Cadastro de Usuário (Admin)

O cadastro de novos profissionais de saúde no sistema é realizado por um usuário com perfil de **Administrador**.

![Tela de Cadastro de Usuário (Administrador)]

* **Nome Completo:** Preencha o nome completo do novo usuário.
* **Email:** Insira o endereço de e-mail do usuário.
* **CPF:** Digite o CPF do usuário.
* **Confirmar Senha:** Defina uma senha inicial para o usuário e confirme-a.
* **Perfil de Acesso:** Selecione o perfil de acesso do usuário (Médico, Farmacêutico, Enfermeiro, Administrador).
* **Cadastrar:** Clique para finalizar o cadastro do novo usuário.

Após o cadastro, o novo usuário poderá realizar o primeiro acesso conforme descrito na seção 2.1.

## 3. Visão Geral da Interface

### 3.1. Página Inicial (Dashboard)

Ao fazer login, você será direcionado para a **Página Inicial (Início)**. Esta página funciona como um painel de controle que exibe cards com atalhos para as principais funcionalidades e indicadores importantes, como o resumo de atendimentos da semana e a agenda. O conteúdo e os atalhos podem variar ligeiramente de acordo com seu perfil de usuário.

![Página Inicial do Sistema (Dashboard)]

* **Menu Lateral (☰):** Clique no ícone de três barras no canto superior esquerdo para expandir o menu lateral de navegação, que oferece acesso rápido às diferentes seções do sistema (Pacientes, Atendimento, Histórico, Acompanhamento, Relatório do Paciente).
* **Sair:** Botão localizado no canto superior direito para deslogar do sistema.
* **Resumo da Semana:** Exibe o número de atendimentos agendados para cada dia da semana.
* **Agendamento:** Mostra os próximos agendamentos, com horário e nome do paciente.
    * **Ver Estatísticas:** Redireciona para uma tela com estatísticas de atendimentos.
    * **Consultar Agenda:** Redireciona para a tela de agenda completa.
* **Cards de Atalho:** Ícones que levam diretamente para as seções principais do sistema:
    * **Pacientes:** Acessa a lista de pacientes cadastrados.
    * **Atendimento:** Inicia um novo atendimento.
    * **Histórico:** Visualiza o histórico de atendimentos e procedimentos.
    * **Acompanhamento:** Acompanha o andamento de tratamentos.
    * **Relatório do Paciente:** Gera relatórios detalhados dos pacientes.

### 3.2. Menu Lateral de Navegação

Ao clicar no ícone de três barras (☰) na página inicial ou em outras telas, o menu lateral é exibido, permitindo navegar entre as principais seções do sistema.

![Menu Lateral de Navegação Aberto](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2b442_menu_lateral.png)

* **Página inicial:** Retorna ao dashboard principal.
* **Telas de acesso:** Lista as principais telas do sistema, como:
    * **Atendimento:** Iniciar um novo atendimento.
    * **Histórico:** Visualizar o histórico de atendimentos e procedimentos.
    * **Acompanhamento:** Acompanhar o andamento de tratamentos.
    * **Relatório do Paciente:** Gerar relatórios detalhados dos pacientes.
* **João Antônio da Silva (Médico Cardiologista):** Exibe o nome e o perfil do usuário logado.
* **Acesso Público:** Indica o perfil de acesso.
* **Sair:** Desloga do sistema.

## 4. Guia por Perfil de Usuário

### 4.1. Gerenciamento de Pacientes

A seção "Pacientes" permite gerenciar os dados dos pacientes cadastrados no sistema.

![Listagem de Pacientes](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2b3ff_pacientes.png)

* **Pesquisar pacientes:** Campo para buscar pacientes pelo nome ou outros critérios.
* **Listagem de Pacientes:** Tabela que exibe informações básicas dos pacientes, como Nome, CPF, SUS, Nome da Mãe e Endereço.
* **Ver Prontuário / Iniciar Atendimento:** Botões de ação para cada paciente na lista.
    * **Ver Prontuário:** Redireciona para o prontuário detalhado do paciente.
    * **Iniciar Atendimento:** Inicia um novo atendimento para o paciente selecionado.
* **Paginação:** Botões numerados (1, 2, 3, 4, 5) para navegar entre as páginas da listagem de pacientes.
* **Voltar:** Retorna à tela anterior (geralmente a Página Inicial).
* **+ NOVO PACIENTE:** Botão para cadastrar um novo paciente no sistema.

### 4.1.1. Cadastro de Novo Paciente

Para cadastrar um novo paciente, clique no botão **"+ NOVO PACIENTE"** na tela de listagem de pacientes.

![Tela de Cadastro de Novo Paciente](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2b383_novo_paciente.png)

* **Nome Completo:** Campo obrigatório para o nome completo do paciente.
* **CPF:** Campo para o número do CPF.
* **RG:** Campo para o número do RG.
* **SUS:** Campo para o número do Cartão SUS.
* **Data de Nascimento:** Campo para a data de nascimento do paciente.
* **Telefone:** Campo para o telefone de contato.
* **Nome da Mãe:** Campo para o nome da mãe do paciente.
* **Endereço:** Campos para preencher o endereço completo (CEP, Cidade, Estado, Rua, Número, Bairro).
* **Contato de Emergência:** Campos para Nome, Parentesco e Telefone do contato de emergência.
* **+ NOVO CONTATO:** Botão para adicionar mais de um contato de emergência.
* **Cancelar:** Descarta o cadastro e retorna à tela anterior.
* **Salvar:** Salva as informações do novo paciente.

**Pop-up de Confirmação:** Após salvar, um pop-up de confirmação de "Paciente adicionado com sucesso!" será exibido.

![Pop-up de Sucesso ao Adicionar Paciente](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2b383_novo_paciente_popup.png)

* **Fechar:** Clique para fechar o pop-up.

### 4.2. Agendamento

A seção "Agendamento" permite aos profissionais de saúde agendar consultas ou procedimentos para os pacientes. Pode ser acessada pelo botão "Consultar Agenda" na Página Inicial ou por outras rotas no sistema.

![Tela de Agendamento](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2a8f8_agendamento.png)

* **Nome Completo:** Preencha o nome do paciente para o agendamento.
* **Profissional:** Selecione o profissional que realizará o atendimento.
* **Motivo:** Descreva o motivo do agendamento (ex: Consulta de Rotina, Retorno, Procedimento).
* **Data e Hora:** Selecione a data no calendário e a hora na grade de horários disponíveis.
* **Observação:** Campo para adicionar observações relevantes sobre o agendamento.
* **Calendário de Agendamento:** Visualização mensal com os dias da semana e a grade de horários disponíveis.
    * Dias em verde indicam dias com agendamentos.
    * **Hoje:** Botão para retornar ao dia atual no calendário.
    * **Dia / Semana / Mês / Ano:** Opções para mudar a visualização do calendário.
    * Setas para avançar ou retroceder nos meses.
* **Detalhes do Agendamento:** Quando um horário é selecionado, os detalhes do agendamento (hora e nome do paciente) aparecem abaixo do calendário.
* **Cancelar:** Descartar o agendamento.
* **Agendar:** Confirmar e salvar o agendamento.

### 4.3. Acompanhamento de Tratamentos

A seção "Acompanhamento" permite visualizar e gerenciar o status dos tratamentos dos pacientes.

![Tela de Acompanhamento de Tratamentos](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2af87_acompanhamento.png)

* **Status - Todos:** Filtro para exibir tratamentos por status (Todos, Em andamento, Finalizado, Suspenso, etc.).
* **Pesquisar pacientes:** Campo para buscar tratamentos por paciente.
* **Listagem de Acompanhamento:** Tabela que exibe informações como Paciente, Profissional, Início, Tratamento e Status.
* **VER MAIS:** Botão para visualizar os detalhes de um tratamento específico.
* **Voltar:** Retorna à tela anterior.

### 4.3.1. Detalhes do Tratamento (Pop-up)

Ao clicar em **"VER MAIS"** na tela de Acompanhamento, um pop-up com os detalhes do tratamento será exibido.

![Pop-up de Detalhes do Tratamento](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2abe2_detalhes_tratamento.png)

* **Dados do Paciente:** Exibe o nome, CPF, SUS e RG do paciente.
* **Profissional Responsável:** Nome e especialidade do profissional.
* **Status do Tratamento:** Informa o status atual do tratamento.
* **Observações:** Campo para observações gerais sobre o tratamento.
* **Evolução:** Detalhes da evolução do paciente durante o tratamento.
* **Voltar / Cancelar:** Retorna à tela anterior (tela de Acompanhamento).
* **Salvar:** Permite salvar as alterações nas informações do tratamento.

**Pop-up de Confirmação de Acompanhamento Atualizado:** Após salvar as alterações nos detalhes do tratamento, um pop-up de sucesso será exibido.

![Pop-up de Confirmação de Acompanhamento Atualizado](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2abe2_acompanhamento_confirmacao.png)

* **Fechar:** Clique para fechar o pop-up.

## 5. Funcionalidades de Atendimento (Tela de Consulta)

A "Tela de Consulta" é o ambiente principal para o profissional de saúde registrar as informações de um atendimento ao paciente. Pode ser acessada ao clicar em "Iniciar Atendimento" na tela de Pacientes.

![Tela de Consulta](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2b32d_tela_consulta.png)

* **Dados do Paciente:** Exibe as informações básicas do paciente (Nome, CPF, SUS, RG), que são preenchidas automaticamente.
* **Anamnese:** Seção para registrar informações como:
    * Pressão Art.
    * Glicose
    * Temperatura
    * Peso
    * Frequência Cardíaca
    * Frequência Respiratória
    * Tipo Sanguíneo
    * Saturação
    * Altura
    * Antecedentes Patológicos
    * Necessidades Psicobiológicas
* **Neuro:** Seção para registrar informações neurológicas (Bulhas Cardíacas, Pulsos, Subclávio, Ritmo, Taquicardia Ventricular).
* **Cardio:** Seção para registrar informações cardiológicas (Pupilas, Fala, Atopia, Nível de Consciência, Sonolento, Resp, Motora).
* **Alergias:** Campo para listar alergias do paciente.
* **Ant. Patológicos:** Campo para registrar antecedentes patológicos.
* **Medicamentos em Uso:** Campo para listar medicamentos que o paciente está utilizando.
* **Sinais e Sintomas:** Campo para registrar os sinais e sintomas apresentados.
* **Cirurgias Prévias:** Campo para registrar cirurgias anteriores.
* **Hipótese Médica:** Campo para registrar a hipótese diagnóstica.
* **Prescrição de Medicação:** Botão **"Adicionar"** para incluir novas medicações.
* **Prescrição de Exames:** Botão **"Adicionar"** para incluir novos exames.
* **Agendamento:** Botão para agendar um retorno ou novo procedimento.
* **Emitir Atestado:** Botão para emitir um atestado para o paciente.
* **Imprimir:** Botão para imprimir o conteúdo da consulta.
* **Cancelar:** Botão para cancelar o atendimento.
* **Procedimentos:** Botão para registrar procedimentos realizados.

### 5.1. Prescrição de Medicação (Pop-up)

Ao clicar em **"Adicionar"** na seção "Prescrição de Medicação" na tela de consulta.

![Pop-up de Adicionar Prescrição de Medicação](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2b061_pop_up_prescricao_medicacao.png)

* **Nome da Medicação:** Campo para o nome do medicamento.
* **Dosagem:** Campo para a dosagem do medicamento.
* **Observações:** Campo para observações adicionais sobre a prescrição.
* **Voltar:** Cancela a adição da medicação.
* **Adicionar:** Adiciona a medicação à prescrição.

### 5.2. Prescrição de Exames (Pop-up)

Ao clicar em **"Adicionar"** na seção "Prescrição de Exames" na tela de consulta.

![Pop-up de Adicionar Prescrição de Exames](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2b061_pop_up_prescricao_exames.png)

* **Nome do Exame:** Campo para o nome do exame a ser solicitado.
* **Observações:** Campo para observações adicionais sobre o exame.
* **Voltar:** Cancela a adição do exame.
* **Adicionar:** Adiciona o exame à prescrição.

### 5.3. Emissão de Atestado (Pop-up)

Ao clicar em **"Emitir Atestado"** na tela de consulta.

![Pop-up de Emissão de Atestado](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2b061_pop_up_atestado.png)

* **Data da Emissão:** Campo para a data de emissão do atestado.
* **CID:** Campo para o Código Internacional de Doenças (CID).
* **Dias de afastamento:** Campo para o número de dias de afastamento.
* **Período:** Campo para o período do afastamento.
* **Observações:** Campo para observações adicionais no atestado.
* **Voltar:** Cancela a emissão do atestado.
* **Gerar PDF:** Gera o atestado em formato PDF.
* **Salvar:** Salva o atestado no sistema.

## 6. Histórico do Paciente

A tela de "Histórico do Paciente" fornece uma visão consolidada de todos os dados registrados sobre um paciente específico ao longo do tempo, incluindo anamnese, exames, medicações e anotações. Pode ser acessada através do botão "Ver Prontuário" na tela de Pacientes.

![Tela de Histórico do Paciente](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2b3c5_historico_paciente.png)

* **Dados do Paciente:** Informações básicas do paciente (Nome, CPF, SUS, Data de Nascimento).
* **Data de Consulta:** Filtro para selecionar a data da consulta para visualização.
* **Imprimir:** Botão para imprimir o prontuário do paciente.
* **Voltar:** Retorna à tela anterior.
* **Anamnese:** Seção expansível com os dados da anamnese (Pressão Art., Glicose, Temperatura, Peso, etc.).
* **Necessidades Psicobiológicas:** Seção expansível com informações sobre as necessidades psicobiológicas do paciente.
* **Neuro:** Seção expansível com informações neurológicas.
* **Cardio:** Seção expansível com informações cardiológicas.
* **Avaliação e Exame Físico:** Seção expansível com peso, FC, PA e observações.
* **Saúde e Doença:** Seção expansível com antecedentes familiares e pessoais.
* **Alergias:** Lista as alergias registradas.
* **Ante. Patológicos:** Lista os antecedentes patológicos.
* **Medicamentos em uso:** Lista os medicamentos que o paciente está utilizando.
* **Cirurgias Prévias:** Lista as cirurgias anteriores.
* **Sinais e Sintomas:** Lista os sinais e sintomas registrados.
* **Diagnóstico Médico:** Campo com o diagnóstico médico.
* **Prescrição de Exames:** Lista os exames prescritos, com checkboxes para indicar a realização.
* **Prescrição de Medicação:** Lista as medicações prescritas, com checkboxes para indicar a administração.
* **Anotações:** Campo para anotações gerais sobre o paciente.

## 7. Registro de Procedimentos

A tela de "Registro de Procedimentos" permite documentar procedimentos realizados para um paciente.

![Tela de Registro de Procedimentos](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2b007_registro_procedimentos.png)

* **Dados do Paciente:** Informações básicas do paciente (Nome, CPF, SUS, RG), preenchidas automaticamente.
* **Tipo de Procedimento:** Campo para selecionar o tipo de procedimento.
* **Profissional Responsável:** Campo para selecionar o profissional que realizou o procedimento.
* **Medicamentos em uso:** Campo para listar medicamentos utilizados durante o procedimento.
* **Conduta:** Campo para descrever a conduta adotada no procedimento.
* **Observações:** Campo para observações adicionais.
* **REGISTRAR PROCEDIMENTOS:** Botão para salvar o registro do procedimento.
* **IMPRIMIR:** Botão para imprimir o registro do procedimento.
* **CANCELAR:** Botão para cancelar o registro.

**Pop-up de Confirmação:** Após registrar, um pop-up de "Procedimento registrado com sucesso!" é exibido.

![Pop-up de Sucesso ao Registrar Procedimento](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2b007_registro_procedimentos_popup.png)

* **Perfeito:** Clique para fechar o pop-up.

## 8. Histórico Geral de Exames

Esta tela apresenta um histórico de todos os exames realizados pelos pacientes no sistema.

![Tela de Histórico de Exames](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2b007_historico_exames.png)

* **Pesquisar Paciente/Data:** Campo para buscar exames por paciente ou data.
* **Listagem de Exames:** Tabela com informações como Paciente, Profissional, Data, Especialidade, Exame e Status.
* **VER MAIS:** Botão para visualizar os detalhes de um exame específico.
* **Voltar:** Retorna à tela anterior.

### 8.1. Detalhes do Exame (Pop-up)

Ao clicar em **"VER MAIS"** na tela de Histórico de Exames, um pop-up com os detalhes do exame será exibido.

![Pop-up de Detalhes do Exame](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2b007_historico_popup.png)

* **Dados do Paciente:** Exibe o nome, CPF, SUS e RG do paciente.
* **Profissional Solicitante:** Nome e especialidade do profissional que solicitou o exame.
* **Exames:** Lista os exames realizados.
* **Acompanhamento da Solicitação:** Detalhes sobre o acompanhamento do pedido de exame.
* **Voltar:** Retorna à tela anterior (Histórico de Exames).
* **Imprimir:** Imprime os detalhes do exame.

## 9. Relatório do Paciente

A seção "Relatório do Paciente" permite gerar relatórios detalhados dos atendimentos e procedimentos de pacientes específicos.

![Tela de Relatório do Paciente](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2a8f8_relatorio_paciente.png)

* **Pesquisar pacientes:** Campo para buscar relatórios por nome do paciente.
* **Listagem de Relatórios:** Tabela que exibe Paciente, Profissional, Data e Tipo de Atendimento.
* **GERAR RELATÓRIO:** Botão para gerar o relatório completo do atendimento.
* **Voltar:** Retorna à tela anterior.
* **Paginação:** Botões numerados para navegar entre as páginas da listagem de relatórios.

### 9.1. Detalhes do Relatório do Paciente

Ao clicar em "GERAR RELATÓRIO", uma tela com o resumo clínico e o histórico detalhado do paciente será exibida.

![Tela de Detalhes do Relatório do Paciente](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2a89e_relatorio_paciente_detalhes.png)

* **Informações do Paciente:** Exibe nome, CPF e SUS.
* **Resumo Clínico:** Um breve resumo dos últimos atendimentos, diagnósticos, medicações e procedimentos.
* **Histórico:** Tabela detalhada com "Resumo Clínico", "Profissional", "Data" e "Tipo de Atendimento" para cada evento no histórico do paciente.
* **Voltar:** Retorna à tela de listagem de relatórios.

## 10. Estatísticas do Sistema

A tela de "Estatísticas" oferece uma visão geral dos dados de uso do sistema, como atendimentos, procedimentos e usuários ativos. Pode ser acessada através do botão "Ver Estatísticas" na Página Inicial.

![Tela de Estatísticas do Sistema](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2a89e_estatisticas.png)

* **Estatística do Sistema:** Título da seção.
* **Filtro de Data (Hoje - 01/04):** Permite filtrar as estatísticas por período.
* **Especialidade: Todos:** Filtro para visualizar estatísticas por especialidade profissional.
* **Voltar:** Retorna à tela anterior (Página Inicial).
* **Resumo da Semana:** Gráfico de barras mostrando o número de atendimentos por dia da semana.
* **Total de Pacientes Atendidos:** Gráfico de linha que mostra a evolução do número de pacientes atendidos ao longo do tempo.
* **Total de Pacientes por Especialidades:** Gráfico de barras que compara o percentual de pacientes atendidos por cada especialidade.
* **Usuários Ativos no Sistema:** Gráfico de pizza mostrando o percentual de usuários ativos.
* **Cards de Indicadores Chave:**
    * **Total de Atendimentos:** Número total de atendimentos realizados.
    * **Procedimentos Registrados:** Número total de procedimentos registrados.
    * **Agendamentos:** Número total de agendamentos.
    * **Atestados Emitidos:** Número total de atestados gerados.

## 11. Gerenciamento de Profissionais Cadastrados (Admin)

Para usuários com perfil de **Administrador**, esta tela permite gerenciar os profissionais de saúde que têm acesso ao sistema.

![Tela de Profissionais Cadastrados](https://raw.githubusercontent.com/SEU_USUARIO/SEU_REPOSITORIO/main/caminho/para/image_f2b768_profissionais_cadastrados.png)

* **Pesquisar profissionais:** Campo para buscar profissionais por nome ou e-mail.
* **Listagem de Profissionais:** Tabela que exibe Nome, Email, Perfil, Status e Ações.
* **EDITAR:** Botão para editar as informações de um profissional.
* **DESATIVAR/ATIVAR:** Botão para alterar o status do profissional (Ativo/Inativo).
* **+ NOVO CADASTRO:** Botão para cadastrar um novo profissional (conforme descrito na seção 2.3).
* **Paginação:** Botões numerados para navegar entre as páginas da listagem.