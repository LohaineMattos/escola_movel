# Avaliação Prática: Sistema de Turmas e Atividades Mobile

## Objetivo
Desenvolver um sistema que permita ao professor:
- Autenticar-se no sistema;
- Visualizar, registrar e excluir suas turmas;
- Registrar atividades relacionadas às turmas;
- Sair do sistema de forma segura.

---

## Requisitos de Infraestrutura

Para rodar o sistema corretamente, o ambiente deve atender aos seguintes requisitos:

### 1. Banco de Dados
- **SGBD:** MySQL  
- **Versão recomendada:** 8.0 ou superior  
- **Observação:** Criar um banco de dados específico para o projeto com usuário e senha configurados.

### 2. Servidor / Sistema Operacional
- **Sistema Operacional:** Windows 10/11
- **Servidor de Aplicação:** Node.js  
- **Versão recomendada do Node.js:** 18 ou superior

### 3. Linguagens e Frameworks
- **Back-end:** JavaScript (Node.js, Express, Prisma ORM)  
- **Front-end:** React Native (Expo), TypeScript
- **Banco de Dados:** MySQL  


---

## Instalação e Teste do Sistema

Siga os passos abaixo para configurar e testar o sistema localmente:

### 1. Clonar o Repositório

```bash
git clone https://github.com/GuilhermeCanina/escolaavaliacao.git
cd escolaavaliacao
```

### 2. Instalar Dependências

```bash
npm install
ou
npm i
```

### 3. Configurar Banco de Dados
- Crie um banco de dados MySQL específico para o projeto.  
- Configure usuário e senha no arquivo `.env`:

```env
DATABASE_URL="mysql://root@localhost:3306/nome_do_banco"
```

### 4. Rodar Migrations do Prisma

```bash
npx prisma migrate dev --name init
```

### 5. Iniciar o Servidor

```bash
npm run dev
```

O servidor estará disponível em `http://localhost:3001`.

### 6. Testar o Sistema
- Acesse pelo navegador ou utilize o **Insomnia/Postman** para testar a API.  
- Funcionalidades para testar:
  - Cadastro, listagem, edição e exclusão de turmas;
  - Cadastro, listagem, edição e exclusão de atividades;
  - Login e logout do professor.


## Telas

### Login

<img width="315" height="694" alt="image" src="https://github.com/user-attachments/assets/11cf8578-0193-4833-8d35-2175785b6b50" />

### Login-Erro

<img width="316" height="663" alt="image" src="https://github.com/user-attachments/assets/1da33056-e848-483a-ba7a-0c794586bc24" />

### Turmas

<img width="319" height="691" alt="image" src="https://github.com/user-attachments/assets/6ec5e69c-47eb-4a4d-a0fe-09867ae4021e" />

### Cadastro-turmas

<img width="323" height="694" alt="image" src="https://github.com/user-attachments/assets/10d61cbe-8b64-4e6c-9494-639b1cef93f0" />

### Excluir Turma

<img width="315" height="674" alt="image" src="https://github.com/user-attachments/assets/609457ef-b310-4bc6-88e1-b493f2563e88" />

### Atividades

<img width="317" height="701" alt="image" src="https://github.com/user-attachments/assets/e19704d2-7be6-4827-8d1c-4e9d4dbc7253" />

### Cadastro-atividades

<img width="317" height="703" alt="image" src="https://github.com/user-attachments/assets/96c4d2e1-9009-4c5e-b081-bd8174dea42d" />

#### Feito por: Lohaine Vitória de Mattos Silva
 
