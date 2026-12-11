# 💰 Meu Controle

Aplicação web para **organizar empréstimos, acompanhar parcelas e controlar recebimentos**. O sistema reúne os dados dos clientes, o calendário de vencimentos e um resumo financeiro em uma interface simples e responsiva.

## ✨ Funcionalidades

- **Acesso por conta:** login com e-mail e senha usando Firebase Authentication.
- **Cadastro de clientes:** nome, telefone, valor emprestado e total combinado.
- **Parcelamento flexível:** parcelas diárias, semanais, quinzenais ou mensais.
- **Acompanhamento de pagamentos:** marque parcelas como pagas e consulte o histórico.
- **Controle de atrasos:** destaque para parcelas vencidas e valores pendentes.
- **Resumo financeiro:** total emprestado, a receber, recebido e quantidade de parcelas atrasadas.
- **Gestão de clientes:** pesquisa, consulta individual, edição de valores e quantidade de parcelas.
- **Sincronização na nuvem:** armazenamento dos dados por usuário com Cloud Firestore.
- **Persistência local:** uso do navegador para manter uma cópia dos dados.

## 🧰 Tecnologias

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)

- **HTML5** — estrutura da aplicação.
- **CSS3** — estilos e layout responsivo.
- **JavaScript** — regras de negócio, cálculos e interações.
- **Firebase Authentication** — autenticação de usuários.
- **Cloud Firestore** — sincronização e armazenamento em nuvem.
- **LocalStorage** — persistência local no navegador.

## 🚀 Como executar

A aplicação é composta por arquivos estáticos e pode ser executada localmente:

1. Faça o clone do repositório:
   ```bash
   git clone https://github.com/Mendessrd/meu-controle.git
   ```
2. Entre na pasta:
   ```bash
   cd meu-controle
   ```
3. Abra o arquivo `index.html` no navegador ou utilize a extensão **Live Server** no Visual Studio Code.

> **Configuração do Firebase:** para utilizar o login e a sincronização, configure um projeto Firebase próprio, habilite o método de autenticação por e-mail/senha e o Cloud Firestore. Depois, atualize o objeto `firebaseConfig` no final do arquivo `index.html` com os dados do seu projeto.

## 🔐 Segurança

A configuração web do Firebase fica no código do navegador e não deve ser tratada como segredo. A proteção dos dados depende das regras do Cloud Firestore e das permissões de autenticação. Configure regras para que cada usuário autenticado só possa acessar os próprios documentos (por exemplo, validando o UID em `usuarios/{uid}`). **Não publique credenciais privadas ou chaves de serviço no repositório.**

Antes de utilizar com dados reais, revise as regras do Firebase, teste o isolamento entre contas e mantenha backups.

## 📌 Status

Projeto em desenvolvimento e aprimoramento contínuo.

## 👨‍💻 Autor

**Levi Mendes Rodrigues**

- GitHub: [@Mendessrd](https://github.com/Mendessrd)

---

Se este projeto foi útil ou interessante, deixe uma ⭐ no repositório!
