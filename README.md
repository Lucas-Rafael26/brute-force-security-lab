# brute-force-security-lab
Laboratório prático de cibersegurança: simulação controlada de ataques de força bruta utilizando Kali Linux, Medusa e ambientes vulneráveis.

# Laboratório de Ataques de Força Bruta com Kali Linux e Medusa

## 1. Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio prático da DIO (Digital Innovation One), com o objetivo de compreender ataques de força bruta, técnicas de autenticação e medidas de prevenção em ambientes controlados.

Foram realizadas simulações utilizando Kali Linux, Medusa e ambientes vulneráveis, explorando diferentes serviços e mecanismos de autenticação.

**Objetivo:** compreender o funcionamento dos ataques de força bruta, identificar possíveis vulnerabilidades e estudar estratégias de mitigação.

## 2. Ambiente de laboratório

O laboratório foi configurado utilizando máquinas virtuais no VirtualBox, em uma rede isolada, permitindo a realização dos testes sem exposição de sistemas externos.

| Componente | Descrição |
|---|---|
| Virtualização | Oracle VirtualBox |
| Sistema operacional | Kali Linux |
| Máquina vulnerável | Metasploitable 2 |
| Aplicação web | DVWA |
| Ferramenta principal | Medusa |
| Rede | Host-Only |

## 3. Ferramentas utilizadas

- **Kali Linux:** distribuição Linux voltada para testes de segurança e auditoria.
- **Medusa:** ferramenta utilizada para realizar testes automatizados de autenticação em diferentes serviços.
- **Metasploitable 2:** ambiente intencionalmente vulnerável para práticas de segurança.
- **DVWA:** aplicação web vulnerável utilizada para estudar falhas comuns de segurança.

## 4. Reconhecimento e identificação de serviços

Antes das simulações, foi realizado um reconhecimento da máquina Metasploitable 2 utilizando o Nmap, com o objetivo de identificar portas abertas e serviços disponíveis no ambiente de laboratório.

**Comando utilizado:**

```bash
nmap -sV IP_DA_METASPLOITABLE
```

**Resultados identificados:**

| Porta | Serviço | Estado |
|---|---|---|
| 21/tcp | FTP | Open |
| 139/tcp | NetBIOS/SMB | Open |
| 445/tcp | SMB | Open |

**Análise:**

O reconhecimento permitiu identificar serviços de rede ativos na máquina vulnerável, fornecendo informações importantes para compreender a superfície de exposição do ambiente.

A identificação dessas portas auxiliou na preparação dos cenários de testes envolvendo autenticação FTP e SMB.

### 4.1. Ataque de força bruta em FTP

**Objetivo:** compreender como funciona um ataque de força bruta contra um serviço FTP.

**Procedimento:** foi utilizada a ferramenta Medusa, juntamente com uma lista de possíveis senhas, para simular tentativas automatizadas de autenticação no serviço FTP do ambiente de laboratório.

**Verificação adicional — Acesso anônimo FTP**

Durante a análise do serviço FTP, foi realizado um teste de autenticação utilizando o usuário `anonymous`.

O servidor aceitou a autenticação e permitiu a execução do comando `ls`, retornando as seguintes respostas:

- `200 PORT command successful`
- `150 Here comes the directory listing`
- `226 Directory send OK`

**Resultado:** foi confirmado o acesso anônimo ao serviço FTP e a possibilidade de listar o conteúdo do diretório disponibilizado pelo servidor.

**Análise de segurança:** permitir acesso anônimo pode expor arquivos e informações do servidor a usuários não autenticados. A configuração deve ser avaliada e, quando desnecessária, desabilitada.


### 4.2. Tentativas automatizadas de autenticação no DVWA

**Objetivo:** compreender como ataques automatizados podem explorar mecanismos de autenticação em aplicações web.

**Procedimento:** foram realizadas tentativas automatizadas de autenticação no DVWA, utilizando uma lista de possíveis credenciais e observando as respostas da aplicação.

**Resultados:** A simulação foi bem-sucedida, permitindo identificar a vulnerabilidade no mecanismo de autenticação da aplicação e realizar acesso utilizando as credenciais identificadas durante o exercício.

**Análise:** O cenário demonstrou os riscos associados à ausência ou insuficiência de mecanismos de proteção contra tentativas automatizadas de login.

### 4.3. Password Spraying e enumeração de usuários em SMB

**Objetivo:** compreender o funcionamento do password spraying e da enumeração de usuários em serviços SMB.

**Enumeração de compartilhamentos SMB**

Foi utilizado o SMBClient para identificar os compartilhamentos disponibilizados pelo servidor SMB da máquina Metasploitable 2.

**Comando utilizado:**

```bash
smbclient -L //IP_DA_METASPLOITABLE -N
```

**Resultado:** foi possível listar os compartilhamentos SMB sem fornecer credenciais de autenticação.

Entre os compartilhamentos identificados estavam `tmp`, `opt`, `print$` e `IPC$`.

**Análise de segurança:** a possibilidade de enumerar compartilhamentos sem autenticação pode revelar informações sobre a estrutura do servidor e aumentar a superfície de exposição. É importante restringir permissões e limitar o acesso anônimo aos recursos SMB.

**Verificação adicional — Acesso anônimo ao compartilhamento SMB**

Após identificar os compartilhamentos disponíveis, foi realizado um teste de conexão ao compartilhamento `tmp` utilizando o SMBClient.

**Comando utilizado:**

```bash
smbclient //IP_DA_METASPLOITABLE/tmp -N
```

**Resultado:** o servidor permitiu estabelecer uma sessão SMB sem o fornecimento de credenciais, apresentando a mensagem `Login successful`.

**Análise de segurança:** o acesso anônimo a compartilhamentos SMB pode permitir que usuários não autenticados acessem recursos disponibilizados pelo servidor. É fundamental configurar corretamente as permissões de compartilhamento e restringir o acesso de convidados.

## 5. Medidas de prevenção e mitigação

Com base nos cenários estudados, algumas medidas importantes de segurança incluem:

- Utilizar senhas fortes e exclusivas.
- Implementar políticas de bloqueio ou limitação de tentativas de autenticação.
- Adotar autenticação multifator (MFA), quando disponível.
- Monitorar logs de autenticação e identificar atividades suspeitas.
- Desabilitar serviços desnecessários.
- Restringir o acesso a serviços como FTP e SMB.
- Aplicar atualizações de segurança regularmente.
- Implementar políticas de proteção contra password spraying.

## 6. Aprendizados

A realização deste laboratório permitiu explorar diferentes cenários de autenticação e compreender como ferramentas de auditoria podem ser utilizadas para identificar fragilidades em ambientes computacionais.

Os testes demonstraram a importância de políticas adequadas de senhas, monitoramento de acessos e mecanismos de proteção contra tentativas automatizadas de autenticação.

Além da prática com ferramentas como Kali Linux e Medusa, o projeto proporcionou contato com ambientes vulneráveis e metodologias de testes de segurança.

## 7. Considerações finais

Este projeto foi desenvolvido exclusivamente para fins educacionais, em ambiente virtual controlado e isolado.

Todas as simulações foram realizadas em máquinas próprias de laboratório, com o objetivo de aprofundar conhecimentos em segurança da informação e práticas de auditoria.

---

**Projeto desenvolvido por:** Lucas Rafael

**Plataforma:** DIO - Digital Innovation One

**Área de estudo:** Cibersegurança | Ethical Hacking | Segurança da Informação
