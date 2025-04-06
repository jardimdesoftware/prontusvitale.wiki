# 1. Introdução

# 2. Clean Architecture
A API do Polifarm é estruturada com base no padrão de Clean Architecture, com o objetivo de garantir uma separação clara de responsabilidades, maior facilidade de testes e escalabilidade. Essa abordagem promove um design desacoplado, onde as regras de negócio não dependem de detalhes de infraestrutura, como frameworks, bancos de dados ou bibliotecas externas.

🔁 Camadas Principais
🧠 Domain/ – Regras de Negócio
Contém as entidades do domínio, interfaces de repositórios e tipos genéricos como ResultPattern<T> e Notification. Essa camada é o núcleo do sistema e não depende de nenhuma tecnologia externa.

🎯 Application/ – Casos de Uso
Responsável pela lógica de aplicação. Contém os casos de uso que coordenam o fluxo da lógica de negócio. Essa camada consome interfaces da camada Domain, sem depender de detalhes de implementação.

🏗️ Infrastructure/ – Implementações Técnicas
Agrupa a implementação concreta das dependências externas, como repositórios com Entity Framework, serviços de autenticação, envio de e-mails, etc. Depende de bibliotecas e frameworks.

🌐 API/ – Interface HTTP
Expõe os endpoints da aplicação por meio de Controllers. Realiza a orquestração entre entrada de dados (requisições), validações e casos de uso. Também é responsável por lidar com erros e formatar as respostas.

🧭 Diagrama de Camadas
![image](https://github.com/user-attachments/assets/72bb6ee9-977d-4cd9-8256-e4368d4d9f01)

# 3. Next Folders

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

# 4. Diagrama de Container

# 5. Diagrama de Fluxo

# 6. Conclusão