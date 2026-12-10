# AgendaVest

**Aplicativo para consulta, acompanhamento e organização de vestibulares.**

O AgendaVest é um projeto desenvolvido como Trabalho de Conclusão de Curso (TCC), com o objetivo de reunir informações sobre vestibulares em um só lugar e ajudar estudantes a acompanhar processos seletivos e organizar sua rotina.

O sistema conta com um aplicativo mobile para Android e uma área administrativa web. Sua proposta é facilitar a consulta de vestibulares, datas importantes, provas anteriores e informações sobre universidades.

---

## Objetivo

Oferecer aos estudantes uma plataforma de consulta e organização de informações relacionadas aos vestibulares, reduzindo a necessidade de procurar esses dados em diferentes fontes.

## Funcionalidades

### Aplicativo mobile

- **Acesso como visitante:** permite explorar funcionalidades públicas sem criar uma conta.
- **Cadastro e autenticação:** criação de conta, login e recuperação de senha.
- **Consulta de vestibulares:** visualização dos processos seletivos disponíveis.
- **Pesquisa e filtros:** busca de vestibulares e filtragem conforme a situação dos processos seletivos.
- **Situação dos vestibulares:** identificação de inscrições em breve, abertas ou encerradas, além de processos seletivos finalizados.
- **Agenda pessoal:** permite adicionar vestibulares para acompanhá-los e removê-los quando necessário.
- **Calendário:** visualização dos vestibulares adicionados à agenda e de suas datas importantes.
- **Provas anteriores:** consulta de provas e gabaritos disponíveis, organizados por ano e fase.
- **Mapa interativo:** pesquisa de cursos e consulta de universidades, localização, distância e notas de corte disponíveis.
- **Perfil:** alteração de informações pessoais, foto e senha, envio de sugestões e exclusão da conta.

> **Importante:** adicionar um vestibular à agenda significa que o usuário deseja acompanhá-lo pelo AgendaVest. Isso não representa uma inscrição oficial no processo seletivo.

### Área administrativa web

A área administrativa permite que a equipe responsável acesse um ambiente de gerenciamento e mantenha as informações utilizadas pelo aplicativo.

Entre os recursos disponíveis estão:

- Visualização de indicadores gerais do sistema.
- Cadastro, consulta, atualização e exclusão de vestibulares.
- Gerenciamento de cursos e provas anteriores.
- Consulta e gerenciamento de usuários cadastrados.
- Visualização das sugestões enviadas pelos usuários.
- Execução de processos de coleta automatizada de informações.

### Web Scraping

O projeto possui processos de coleta automatizada de informações de vestibulares e provas anteriores, contemplando fontes como FUVEST e UNICAMP. Os registros também podem ser cadastrados ou atualizados manualmente pela área administrativa.

---

## Tipos de acesso

### Visitante

Pode explorar funcionalidades públicas, como consultar, pesquisar e filtrar vestibulares e utilizar o mapa interativo. As funcionalidades pessoais ou restritas solicitam autenticação.

### Usuário cadastrado

Tem acesso às funcionalidades de acompanhamento pessoal, incluindo os detalhes dos vestibulares, provas anteriores, agenda, calendário e gerenciamento do próprio perfil.

### Administrador

Acessa a área administrativa para consultar e gerenciar as informações do sistema, como vestibulares, cursos, provas, usuários e sugestões.

---

## Tecnologias utilizadas

| Parte do projeto | Tecnologias |
|---|---|
| Aplicativo mobile | React Native e Expo |
| Componentes mobile | React Native Paper |
| Backend | Node.js e Express |
| Banco de dados | MySQL |
| Autenticação | JSON Web Token (JWT) |
| Área administrativa web | Next.js e React |
| Estilização web | Tailwind CSS |
| Mapa | Leaflet, WebView e localização do dispositivo |

---

## Abrangência

O projeto foi desenvolvido com foco inicial em vestibulares e instituições da região Sudeste do Brasil:

- São Paulo;
- Rio de Janeiro;
- Minas Gerais;
- Espírito Santo.

A disponibilidade de informações depende dos dados cadastrados no sistema.

---

## Organização do projeto

O AgendaVest é dividido em três partes principais:

- **Mobile:** aplicativo utilizado pelos estudantes.
- **Backend:** API responsável pelas regras de negócio, autenticação e comunicação com o banco de dados.
- **Web administrativa:** interface utilizada para acessar os recursos de gerenciamento.

A comunicação entre esses componentes ocorre por meio da API, enquanto o MySQL armazena as informações utilizadas pelo sistema.

### Arquitetura do sistema

```mermaid
flowchart TD
    A["Aplicativo Android<br/>React Native + Expo"]
    B["Área administrativa web<br/>Next.js + React + Tailwind CSS"]
    C["Backend / API<br/>Node.js + Express"]
    D[("Banco de dados<br/>MySQL")]

    A <--> C
    B <--> C
    C <--> D
```

---

## Banco de dados

O projeto utiliza o MySQL para armazenar e organizar as informações necessárias ao funcionamento da plataforma.

Entre as principais tabelas estão:

| Tabela | Descrição |
|---|---|
| `usuarios` | Dados das contas cadastradas. |
| `adms` | Dados dos administradores. |
| `vestibulares` | Informações dos processos seletivos. |
| `provas_anteriores` | Provas e gabaritos vinculados aos vestibulares. |
| `universidades` | Informações das instituições de ensino. |
| `cursos` | Cursos e informações acadêmicas. |
| `ibge_municipios` | Dados de municípios utilizados nas pesquisas de localização. |
| `inscricoes` | Registros dos vestibulares adicionados à agenda pessoal dos usuários. |
| `sugestao` | Sugestões enviadas pelos usuários. |

O banco de dados utilizado pelo projeto é identificado como `agendavest`.

---

## Como executar o projeto

### Pré-requisitos

- Node.js e npm;
- MySQL Server;
- Cliente para gerenciamento do banco de dados, como MySQL Workbench;
- Android Studio com emulador Android ou dispositivo Android;
- Navegador para acessar a área administrativa web.

### 1. Banco de dados

1. Instale e inicie o servidor MySQL.
2. Crie o banco de dados utilizado pelo projeto ou restaure o backup disponibilizado.
3. Execute o script SQL para criar as tabelas e importar os dados necessários.
4. Separe as credenciais de acesso ao banco para configurar o backend.

> **Atenção:** antes de executar um backup, verifique seu conteúdo. Alguns arquivos SQL contêm comandos que excluem e recriam o banco de dados, substituindo os dados existentes.

### 2. Backend

1. Acesse a pasta do backend.
2. Instale as dependências:

   ```bash
   npm install
   ```

3. Configure as variáveis de ambiente em um arquivo `.env`, conforme os nomes utilizados pelo projeto. Informe os dados de conexão com o MySQL, a porta da API e as chaves necessárias para autenticação.
4. Inicie o servidor utilizando o script definido no `package.json` (por exemplo, `npm start` ou `npm run dev`).

Exemplo ilustrativo de configuração:

```env
PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=seu_usuario
DB_PASSWORD=sua_senha
DB_NAME=agendavest
```

### 3. Aplicativo mobile

1. Acesse a pasta do aplicativo.
2. Instale as dependências:

   ```bash
   npm install
   ```

3. Configure `EXPO_PUBLIC_API_URL` para apontar para o backend em execução.
4. Inicie o Expo:

   ```bash
   npx expo start
   ```

5. Abra o aplicativo em um emulador Android ou dispositivo compatível, seguindo as opções apresentadas pelo Expo.

Exemplos de endereço da API:

- **Emulador Android do Android Studio:** `http://10.0.2.2:3000`
- **Dispositivo físico:** `http://IP_DA_MAQUINA:3000`, utilizando o endereço IP do computador que executa o backend.

> Ao testar em um celular físico, o dispositivo e o computador precisam estar conectados a uma rede que permita a comunicação entre eles. O endereço `localhost` no celular aponta para o próprio aparelho, não para o computador.

### 4. Área administrativa web

1. Acesse a pasta da aplicação web.
2. Instale as dependências:

   ```bash
   npm install
   ```

3. Configure a variável `NEXT_PUBLIC_API_URL` para apontar para o endereço do backend. Exemplo para execução local, considerando a API na porta 3000:

   ```env
   NEXT_PUBLIC_API_URL=http://localhost:3000
   ```

4. Inicie o ambiente de desenvolvimento:

   ```bash
   npm run dev
   ```

5. Acesse o endereço local informado pelo Next.js no terminal.

> Os nomes e caminhos das pastas, as variáveis de ambiente e os comandos de inicialização devem ser conferidos nos arquivos de configuração e nos respectivos `package.json` do repositório.

---

## Segurança e configuração

- As senhas dos usuários não devem ser armazenadas em texto simples.
- O acesso às funcionalidades restritas depende de autenticação.
- O token de autenticação é utilizado para identificar o usuário autenticado.
- As credenciais do banco de dados e as chaves privadas devem permanecer em arquivos de ambiente locais.
- Não publique o arquivo `.env` nem inclua senhas, tokens ou outras informações secretas no repositório.
- Quando necessário, disponibilize um arquivo `.env.example` contendo apenas os nomes das variáveis e valores fictícios.

---

## Testes e pesquisa de aceitação

Durante o desenvolvimento, as requisições da API foram verificadas com o Thunder Client. O projeto também passou por testes funcionais para verificar o comportamento das funcionalidades implementadas.

Como parte da avaliação da proposta, foi realizada uma pesquisa de aceitação por meio de um questionário online, direcionado a pessoas relacionadas aos vestibulares e ao ingresso no ensino superior. A pesquisa obteve **107 respostas válidas**.

Foram avaliados os seguintes aspectos:

- Utilidade do aplicativo;
- Facilidade de uso e clareza da interface;
- Intenção de utilização;
- Intenção de recomendação.

Os resultados contribuíram para compreender a receptividade da proposta e as expectativas do público-alvo.

---

## Limitações e observações

- O aplicativo mobile foi desenvolvido para dispositivos Android.
- A cobertura de vestibulares e instituições depende das informações cadastradas e está inicialmente concentrada na região Sudeste do Brasil.
- A agenda do aplicativo é um recurso de acompanhamento pessoal e não realiza a inscrição oficial do estudante nos vestibulares.
- A disponibilidade de provas, gabaritos, editais e demais informações depende dos registros e das fontes disponíveis.
- Recursos como notificações podem ser considerados para versões futuras, mas não fazem parte das funcionalidades disponíveis nesta versão.

---

## Autoria

Projeto desenvolvido como Trabalho de Conclusão de Curso por:

- **Asheley Cristiny Gomes Tombolo**
- **Beatriz Vasconcelo Giacomini Aragão**

**TCC • 2026**

---

**AgendaVest — informações sobre vestibulares e organização em um só lugar.**
