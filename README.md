<div align="center">

# 🌍 Horizon Earth

**Aplicação desktop em JavaFX com globo 3D, agenda de contatos e sistema de login**

Projeto didático de Programação Orientada a Objetos do IFCE, evoluído individualmente após o fim da disciplina.

![Versão](https://img.shields.io/badge/vers%C3%A3o-3.0.3-blue?style=flat-square)
![Java](https://img.shields.io/badge/Java-17%2B-orange?style=flat-square&logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-desktop-5382a1?style=flat-square)
![Maven](https://img.shields.io/badge/build-Maven-c71a36?style=flat-square&logo=apachemaven&logoColor=white)
![Banco](https://img.shields.io/badge/banco-H2%20local-1f6feb?style=flat-square)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-green?style=flat-square)

[Sobre](#-sobre-o-projeto) •
[Origem acadêmica](#-origem-acadêmica) •
[Autoria](#-autoria-e-créditos) •
[Funcionalidades](#-funcionalidades) •
[Executar](#-como-executar) •
[Desenvolvimento](#-desenvolvimento) •
[Estrutura](#-estrutura-do-projeto) •
[Licença](#-licença)

</div>

---

## 📖 Sobre o projeto

O **Horizon Earth** reúne, em um único programa desktop, três projetos que nasceram separados dentro da equipe: autenticação de usuários, exploração de um globo 3D e uma agenda de contatos.

O login é a porta de entrada. Depois de autenticado, o usuário acessa uma janela única com duas abas, **Globo 3D** e **Agenda de contatos**. A opção **Sair** encerra a sessão e volta à tela de autenticação.

## 🎓 Origem acadêmica

Este projeto foi elaborado como **trabalho didático da disciplina de Programação Orientada a Objetos**, no **Instituto Federal do Ceará (IFCE)**, no **Ensino Médio com curso Técnico Integrado em Informática**.

A base foi construída em equipe, na organização [Horizon-Earth](https://github.com/Horizon-Earth). Depois da conclusão da disciplina, as funcionalidades passaram a ser modificadas e evoluídas individualmente por [@CaioStack](https://github.com/CaioStack), neste repositório.

## 👥 Autoria e créditos

| Módulo | Origem | Responsável atual |
|---|---|---|
| 🔐 **LoginSystem** (cadastro, login, sessão e login com Google) | Desenvolvido **inteiramente** por [@CaioStack](https://github.com/CaioStack) | [@CaioStack](https://github.com/CaioStack) |
| 🌐 **HorizonSoftware** (globo 3D, busca, clima e marcadores) | Criado pelos membros da equipe, na organização [Horizon-Earth](https://github.com/Horizon-Earth) | Modificado por [@CaioStack](https://github.com/CaioStack) |
| 📇 **Agenda de Contatos** | Criada pelos membros da equipe, na organização [Horizon-Earth](https://github.com/Horizon-Earth) | Modificada por [@CaioStack](https://github.com/CaioStack) |

> As funcionalidades criadas em equipe continuam creditadas aos seus autores originais. As alterações feitas depois da disciplina são de responsabilidade do mantenedor deste repositório.

## ✨ Funcionalidades

### 🔐 LoginSystem
- Cadastro e login local
- Controle de sessão do usuário
- Autenticação Google opcional, com OAuth 2.0 e PKCE

### 🌐 Globo 3D (HorizonSoftware)
- Globo 3D interativo
- Busca de cidades e países
- Clima atual e previsão de sete dias
- Marcadores no globo

### 📇 Agenda de Contatos
- Cadastro, pesquisa, edição e remoção de contatos

## 🛠️ Tecnologias

| Categoria | Tecnologia |
|---|---|
| Linguagem | Java 17+ |
| Interface | JavaFX (FXML e CSS) |
| Banco de dados | H2 embutido, com persistência local |
| Build e testes | Maven |
| CI | GitHub Actions |
| Autenticação externa | Google OAuth 2.0 com PKCE (opcional) |

## 🚀 Como executar

O pacote distribuído já inclui as dependências Java, o JavaFX e o banco H2. **Não é preciso** instalar MySQL, Docker ou Maven, nem configurar senhas ou rodar scripts SQL.

**Único requisito:** Java Runtime (JRE) **17 ou superior**.

### Passo a passo

1. Abra a aba [**Actions**](https://github.com/CaioStack/HorizonEarth/actions) do repositório e baixe o artefato do seu sistema:
   - `horizon-earth-3.0.3-windows` para Windows
   - `horizon-earth-3.0.3-Linux` para Linux
2. Extraia o arquivo, se necessário.
3. Abra um terminal na pasta do arquivo e execute:

```bash
java -jar horizon-earth-3.0.3.jar
```

> Use o pacote gerado para o mesmo sistema operacional do seu computador. O JavaFX inclui componentes nativos específicos de cada plataforma, por isso o CI publica um JAR para Windows e outro para Linux.

### 💾 Banco de dados automático

No primeiro uso, o aplicativo cria sozinho as tabelas de login e de contatos. Os dados ficam salvos na pasta do usuário:

| Sistema | Caminho |
|---|---|
| Windows | `%USERPROFILE%\.horizon-earth\data` |
| Linux | `~/.horizon-earth/data` |

Fechar e abrir o programa não apaga contas nem contatos. Os arquivos em `database/login/` e `database/agenda/` apenas documentam a estrutura criada pelo aplicativo e não precisam ser executados.

### 🔑 Login com Google (opcional)

O cadastro e o login tradicionais funcionam sem nenhuma configuração externa. A autenticação Google exige credenciais OAuth 2.0 próprias, do tipo **Aplicativo para computador (Desktop)**. Sem elas, basta usar usuário e senha.

### 🌐 Internet

A busca de locais e a consulta meteorológica do globo precisam de conexão. O banco local, o cadastro, o login tradicional e a Agenda funcionam offline.

## 🧪 Desenvolvimento

Para compilar e rodar os testes automatizados:

```bash
mvn --batch-mode clean verify
```

O JAR é gerado em `target/horizon-earth-3.0.3.jar`. Para validar classes, recursos e a inicialização real do banco empacotado:

```bash
java -jar target/horizon-earth-3.0.3.jar --smoke-test
```

Resultado esperado:

```text
HORIZON_DATABASE_OK
HORIZON_SMOKE_TEST_OK
```

## 📂 Estrutura do projeto

```text
HorizonEarth/
├── src/main/java/
│   ├── br/edu/principal/               # Aplicação e globo 3D
│   ├── loginsystem/                    # Autenticação, sessão e banco local
│   └── com/mycompany/agendacontatos/   # Agenda de contatos
├── resources/
│   ├── icons/                          # Ícones do login e do Horizon
│   ├── images/                         # Imagens
│   ├── style.css                       # Estilo do login
│   └── com/mycompany/agendacontatos/   # FXML, CSS e imagens da Agenda
├── database/
│   ├── login/                          # Documentação do esquema de usuários
│   └── agenda/                         # Documentação do esquema de contatos
├── docs/                               # Documentação
├── support/                            # Arquivos de apoio
├── .github/workflows/                  # Pipeline de CI
└── pom.xml                             # Configuração do Maven
```

## 🤝 Contribuindo

Sugestões e correções são bem-vindas.

1. Faça um fork do projeto
2. Crie uma branch: `git checkout -b feature/minha-melhoria`
3. Faça o commit: `git commit -m "feat: descreve a melhoria"`
4. Envie para o seu fork: `git push origin feature/minha-melhoria`
5. Abra um Pull Request

## 📄 Licença

Distribuído sob a licença **MIT**. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 🙏 Agradecimentos

- Ao **IFCE** e aos professores do curso Técnico Integrado em Informática
- Aos colegas da organização [Horizon-Earth](https://github.com/Horizon-Earth), que construíram a base deste projeto

---

<div align="center">

Mantido por [@CaioStack](https://github.com/CaioStack)

</div>
