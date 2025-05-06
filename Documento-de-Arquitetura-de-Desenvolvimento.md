# 1. API
A API segue os princípios da Clean Architecture, proposta por Robert C. Martin (Uncle Bob). A estrutura foi desenhada para garantir baixo acoplamento, alta coesão e facilitar a manutenção e evolução do sistema.

A arquitetura é dividida em camadas concêntricas, com dependências direcionadas de fora para dentro. Cada camada possui uma responsabilidade bem definida, conforme ilustrado abaixo:


🧠 Domain – Regras de Negócio
Contém as entidades e a lógica central do negócio. Essa camada é isolada de detalhes externos, como frameworks, bancos de dados ou protocolos de comunicação. Nenhuma dependência externa é permitida nesta camada.

🎯 Application – Casos de Uso e Interfaces
Responsável por orquestrar os casos de uso da aplicação. Define os serviços da aplicação, manipulando as entidades do domínio e coordenando o fluxo de dados entre as camadas. As interfaces (gateways) para acesso a recursos externos também são definidas aqui, permitindo que a lógica de aplicação dependa de abstrações.

🔌 Infrastructure – Implementações Técnicas
Contém as implementações concretas das interfaces da camada de aplicação. Aqui estão os repositórios de acesso a banco de dados, serviços externos, configurações e utilitários relacionados à infraestrutura.

🌐 API – Interface com o mundo externo
Responsável por expor os endpoints da aplicação. Lida com a comunicação HTTP, autenticação/autorização, serialização de dados e conversão entre DTOs e entidades da aplicação. Essa camada apenas consome os casos de uso definidos na camada de aplicação.

🧭 Diagrama de Camadas
![image](https://github.com/user-attachments/assets/72bb6ee9-977d-4cd9-8256-e4368d4d9f01)

# 2. Next Folders

O projeto utiliza o framework Next.js, estruturado com base no App Router. A seguir, são descritas as principais pastas do projeto front-end, com suas respectivas responsabilidades:

### 🗂️ app/ – Roteamento e estrutura da aplicação
A pasta _app/_ é responsável pela definição das rotas da aplicação, utilizando o novo sistema de roteamento do Next.js (App Router). Cada subdiretório dentro de app/ representa uma rota, podendo conter arquivos como:

* **page.tsx** – define a interface principal da rota;
* **layout.tsx** – define a estrutura comum compartilhada entre sub-rotas;
* **loading.tsx** – indica o estado de carregamento da página;
* **error.tsx** – lida com erros de renderização da rota;
* **not-found.tsx** – exibe conteúdo personalizado para rotas inexistentes.

Esse modelo favorece a composição de layouts reutilizáveis e melhora a organização da navegação e renderização de páginas assíncronas.

### 🧩 components/ – Componentes reutilizáveis
A pasta _components/_ concentra os componentes de interface reutilizáveis da aplicação. Esses componentes são elementos isolados da UI, como botões, modais, headers, cards, entre outros, que podem ser utilizados em múltiplas páginas.

Essa separação promove a reutilização de código e facilita a manutenção e evolução da interface

### 📂 public/ - Arquivos estáticos
A pasta _public/_ armazena arquivos estáticos que precisam ser acessíveis diretamente via URL. Exemplos comuns incluem:

* Imagens (PNG, SVG, JPEG);
* Fontes personalizadas;
* Arquivos PDF;
* Ícones.

Os arquivos aqui presentes são servidos diretamente pelo servidor Next.js e podem ser acessados, por exemplo, como _/logo.png_.

### 🌐 services/ – Serviços e chamadas de API
A pasta _services/_ centraliza os serviços de comunicação com APIs externas ou módulos de lógica de negócio relacionados a dados externos. Geralmente contém arquivos como:

* **api.ts** – configuração do cliente HTTP;
* **authService.ts**, **userService.ts** – serviços específicos para autenticação ou usuários.

Essa organização facilita a separação de responsabilidades, isolando a camada de dados da camada de apresentação.

### 🧠 utils/ – Funções utilitárias
A pasta _utils/_ agrupa funções utilitárias e auxiliares utilizadas em diversas partes do sistema. Esses utilitários são funções puras, geralmente responsáveis por:

* Formatação de datas e valores;
* Manipulação de strings;
* Validações simples.

Esse padrão contribui para manter o código limpo, evitando repetição e concentrando lógica de apoio em um único local.

# 3. Diagrama de Container

O diagrama de container ilustra a arquitetura de software do sistema, mostrando como os contêineres se comunicam e distribuem responsabilidades. No diagrama abaixo podemos ver a comunicação entre os container do Prontuário Eletrônico para Policlínicas e Farmácias: 

<img width="100%" alt="{5B18D3E7-F1EF-4A48-8FD5-341B830CC805}" src="https://github.com/user-attachments/assets/f4d37240-27ae-4481-865e-1f2236999a04" />

# 4. Diagrama de Fluxo
## 4.1 Fluxo Geral do Sistema
![CadastrarPaciente2](https://github.com/user-attachments/assets/d0230042-2e5b-48aa-a9c5-4e534171298b)
## 4.2 Cadastro de Paciente
![CadastrarPaciente](https://github.com/user-attachments/assets/905f9bc6-88e6-4736-bd5e-ec78c1222e7f)
## 4.3 Realizar Consulta
![RealizarConsulta2](https://github.com/user-attachments/assets/da4fb408-d387-4665-9ceb-c3670546e0a5)
## 4.4 Acompanhamento Multiprofissional
![WhatsApp Image 2025-03-30 at 21 24 03](https://github.com/user-attachments/assets/e8ae97d8-cb75-49c9-ad97-46391181a9aa)
