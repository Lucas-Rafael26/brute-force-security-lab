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

## 4. Cenários de testes realizados

### 4.1. Ataque de força bruta em FTP

**Objetivo:** compreender como funciona um ataque de força bruta contra um serviço FTP.

**Procedimento:** foi utilizada a ferramenta Medusa, juntamente com uma lista de possíveis senhas, para simular tentativas automatizadas de autenticação no serviço FTP do ambiente de laboratório.

**Resultados:** [Adicionar resultado observado durante a simulação.]

**Análise:** serviços que permitem tentativas ilimitadas de autenticação podem estar sujeitos a ataques de força bruta, especialmente quando utilizam senhas fracas.

### 4.2. Tentativas automatizadas de autenticação no DVWA

**Objetivo:** compreender como ataques automatizados podem explorar mecanismos de autenticação em aplicações web.

**Procedimento:** foram realizadas tentativas automatizadas de autenticação no DVWA, utilizando uma lista de possíveis credenciais e observando as respostas da aplicação.

**Resultados:** [Adicionar resultado observado durante a simulação.]

**Análise:** aplicações web sem mecanismos adequados de proteção podem ser vulneráveis a tentativas repetidas de autenticação.

### 4.3. Password Spraying e enumeração de usuários em SMB

**Objetivo:** compreender o funcionamento do password spraying e da enumeração de usuários em serviços SMB.

**Procedimento:** foram realizadas simulações de enumeração de usuários e tentativas controladas de autenticação no serviço SMB do ambiente vulnerável.

**Resultados:** [Adicionar resultado observado durante a simulação.]

**Análise:** a utilização de senhas fracas ou compartilhadas entre diferentes contas pode aumentar os riscos de comprometimento. A enumeração de usuários também pode fornecer informações úteis para um atacante.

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
