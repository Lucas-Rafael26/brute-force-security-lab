# 🔐 Laboratório de Ataques de Força Bruta com Kali Linux e Medusa

> Projeto prático desenvolvido durante a Formação em Cibersegurança da DIO, com o objetivo de compreender ataques contra mecanismos de autenticação, identificar serviços expostos e analisar medidas de proteção em um ambiente virtual controlado.

## 🎯 1. Sobre o projeto

Este laboratório foi desenvolvido para estudar, na prática, como ataques de força bruta e técnicas relacionadas podem explorar mecanismos de autenticação vulneráveis.

As atividades foram realizadas em um ambiente isolado, utilizando Kali Linux como máquina de testes e Metasploitable 2 como máquina-alvo. Também foi utilizada a aplicação DVWA para a prática de autenticação web.

O projeto teve como objetivos:

- Identificar serviços de rede expostos.
- Compreender o funcionamento de ataques de força bruta.
- Utilizar a ferramenta Medusa em cenários de autenticação.
- Praticar Password Spraying e enumeração de usuários.
- Validar acessos anônimos em serviços FTP e SMB.
- Identificar riscos e propor medidas de mitigação.

## 🖥️ 2. Ambiente utilizado

| Componente | Descrição |
|---|---|
| Virtualização | Oracle VirtualBox |
| Máquina de testes | Kali Linux |
| Máquina-alvo | Metasploitable 2 |
| Aplicação web | DVWA (Damn Vulnerable Web Application) |
| Ferramenta de ataque | Medusa |
| Reconhecimento | Nmap |
| Rede | Host-Only |

O modo de rede Host-Only foi utilizado para manter a comunicação entre as máquinas virtuais em uma rede isolada, sem expor os testes a sistemas externos.

## 🛠️ 3. Ferramentas utilizadas

- **Kali Linux:** distribuição Linux voltada para testes de segurança.
- **Nmap:** ferramenta de reconhecimento e identificação de serviços.
- **Medusa:** ferramenta para testes automatizados de autenticação.
- **Metasploitable 2:** máquina virtual intencionalmente vulnerável, utilizada em treinamentos.
- **DVWA:** aplicação web vulnerável para estudos de segurança.

## 🔎 4. Reconhecimento e identificação de serviços

Antes dos testes de autenticação, foi realizado o reconhecimento da máquina-alvo utilizando o Nmap.

Comando utilizado:

```bash
nmap -sV IP_DA_METASPLOITABLE
```

A opção `-sV` permite identificar versões dos serviços disponíveis nas portas abertas.

### Serviços identificados

| Porta | Serviço | Finalidade |
|---|---|---|
| 21/tcp | FTP | Transferência de arquivos |
| 139/tcp | NetBIOS/SMB | Compartilhamento de recursos |
| 445/tcp | SMB | Compartilhamento de arquivos e comunicação |

A identificação desses serviços permitiu direcionar os testes para mecanismos de autenticação e configurações que poderiam representar riscos de segurança.

## 🧪 5. Cenários práticos

### 5.1. Teste de autenticação FTP

O primeiro cenário envolveu o serviço FTP da máquina Metasploitable 2.

Foi realizado um teste de autenticação anônima para verificar se o serviço permitia conexões sem credenciais individuais.

**Resultado observado:**

- A conexão com o serviço FTP foi estabelecida.
- A autenticação utilizando o usuário `anonymous` foi aceita.
- Foi possível executar o comando `ls` e receber a listagem do diretório.

A resposta do servidor confirmou que a sessão anônima estava ativa e que a listagem do diretório foi processada.

**Análise:**

A possibilidade de acesso anônimo pode representar um risco quando o serviço disponibiliza informações ou arquivos que deveriam exigir autenticação.

O cenário demonstra a importância de revisar as permissões e desabilitar acessos anônimos quando não forem necessários.

### 5.2. Teste de autenticação web com DVWA

O segundo cenário utilizou a aplicação DVWA, acessada pelo navegador do Kali Linux.

O objetivo foi estudar a vulnerabilidade de autenticação web e a utilização de ferramentas automatizadas para testar combinações de credenciais.

**Resultado observado:**

O exercício de autenticação automatizada foi concluído com sucesso durante a prática orientada, permitindo identificar credenciais válidas e compreender como uma aplicação com proteção insuficiente pode ser exposta a tentativas automatizadas.

**Análise:**

Formulários de autenticação sem mecanismos adequados de proteção podem ser vulneráveis a tentativas repetidas de login.

Entre as medidas de proteção estão limitação de tentativas, atrasos progressivos, monitoramento de eventos e autenticação multifator.

### 5.3. Password Spraying e enumeração SMB

O terceiro cenário envolveu o serviço SMB disponibilizado pela máquina Metasploitable 2.

O exercício abordou a enumeração de usuários e o conceito de Password Spraying.

**Password Spraying** é uma técnica que consiste em testar uma ou poucas senhas contra diferentes contas, em vez de testar muitas senhas contra um único usuário.

Essa abordagem pode dificultar a identificação de tentativas maliciosas quando os mecanismos de proteção monitoram apenas falhas consecutivas por conta.

**Validação do serviço SMB:**

Foi realizada uma consulta aos compartilhamentos disponíveis:

```bash
smbclient -L //IP_DA_METASPLOITABLE -N
```

O parâmetro `-N` permite realizar a tentativa sem fornecer senha.

**Resultado observado:**

A consulta retornou compartilhamentos disponíveis no serviço SMB, incluindo:

- `tmp`
- `opt`
- `print$`
- `IPC$`

Em seguida, foi testado o acesso ao compartilhamento `tmp`:

```bash
smbclient //IP_DA_METASPLOITABLE/tmp -N
```

O servidor retornou a confirmação de login bem-sucedido, demonstrando que foi possível estabelecer uma sessão sem fornecer credenciais.

**Análise:**

A enumeração de compartilhamentos e a possibilidade de acesso anônimo podem revelar informações sobre a estrutura do ambiente e permitir acesso indevido a recursos.

O resultado reforça a necessidade de restringir permissões, revisar compartilhamentos e exigir autenticação adequada.

## 📊 6. Resultados e aprendizados

Durante o laboratório, foram observados diferentes aspectos da segurança de autenticação:

| Cenário | Resultado documentado |
|---|---|
| Reconhecimento com Nmap | Serviços FTP e SMB identificados |
| FTP anônimo | Autenticação aceita e listagem de diretório validada |
| DVWA | Exercício de autenticação automatizada concluído com sucesso durante a prática |
| SMB | Enumeração de compartilhamentos e acesso anônimo ao `tmp` validados |
| Password Spraying | Técnica praticada no cenário SMB |

Um dos principais aprendizados foi compreender que a segurança de um serviço não depende apenas da complexidade das senhas, mas também de suas configurações, permissões, mecanismos de autenticação e monitoramento.

Também foi possível perceber a importância de validar os resultados obtidos pelas ferramentas, diferenciando uma tentativa de autenticação de um acesso efetivamente confirmado.

## 🛡️ 7. Medidas de mitigação

Com base nos riscos observados, algumas medidas importantes de proteção são:

- **Senhas fortes:** utilizar senhas longas, únicas e difíceis de adivinhar.
- **Limitação de tentativas:** implementar bloqueios temporários ou atrasos após falhas consecutivas.
- **Autenticação multifator (MFA):** adicionar uma segunda etapa de verificação.
- **Restrição de acesso:** limitar o acesso a serviços FTP e SMB apenas a usuários e redes autorizados.
- **Desativação de acessos anônimos:** impedir conexões sem autenticação quando não forem necessárias.
- **Monitoramento:** registrar e analisar tentativas de autenticação malsucedidas.
- **Atualizações:** manter sistemas e serviços atualizados para reduzir vulnerabilidades conhecidas.

## 📚 8. Conhecimentos desenvolvidos

A realização deste laboratório contribuiu para o desenvolvimento de conhecimentos práticos em:

- Fundamentos de redes e serviços.
- Linux e utilização do terminal.
- Reconhecimento de serviços com Nmap.
- Testes de autenticação com Medusa.
- Conceitos de força bruta e Password Spraying.
- Enumeração de serviços SMB.
- Identificação de configurações inseguras.
- Análise de riscos e medidas defensivas.

## ⚠️ 9. Aviso de uso responsável

Este projeto foi realizado exclusivamente para fins educacionais, em ambiente virtual isolado e controlado.

As técnicas demonstradas devem ser utilizadas somente em sistemas próprios ou mediante autorização expressa para testes de segurança.

O objetivo é compreender o funcionamento dessas ameaças e desenvolver conhecimentos para identificar, prevenir e mitigar riscos de segurança.

## 👨‍💻 Autor

**Lucas Rafael**

Estudante de Cibersegurança | Formação DIO

[GitHub – Lucas-Rafael26](https://github.com/Lucas-Rafael26)
