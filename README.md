# brute-force-medusa-kali

# 🛡️ Simulação de Ataque de Força Bruta com Kali Linux e Medusa

> ⚠️ **Aviso Legal (Disclaimer):** Este projeto foi desenvolvido estritamente para fins educacionais e de auditoria de segurança em um ambiente de laboratório controlado e isolado. O uso das técnicas aqui descritas contra sistemas sem autorização prévia e explícita é ilegal.

## 📌 Sobre o Projeto

Este repositório documenta a execução prática de testes de intrusão focados em **ataques de força bruta (Brute Force)** contra diferentes protocolos e serviços de rede. O objetivo principal é compreender a mecânica desses ataques, analisar a superfície de exposição de credenciais fracas e propor medidas efetivas de mitigação e hardening.

### 🎯 Objetivos de Aprendizagem
* Compreender o funcionamento de ataques de força bruta em serviços distintos (**FTP**, **Web/HTTP** e **SMB**);
* Utilizar o **Kali Linux** e a ferramenta **Medusa** para automação de testes de autenticação em ambiente controlado;
* Documentar processos ofensivos e evidências técnicas de forma estruturada;
* Identificar vulnerabilidades de configuração e propor controles defensivos (Blue Team).

---

## 🖥️ Ambiente de Laboratório

Os testes foram conduzidos em uma rede virtualizada isolada (*Host-Only / NAT Network*):

| Máquina | Sistema Operacional | Função | IP (Exemplo) |
| :--- | :--- | :--- | :--- |
| **Atacante** | Kali Linux | Execução do Medusa e enumeração | 
| **Alvo (Target)** | Metasploitable 2 / Linux | Hospedagem dos serviços vulneráveis (FTP, DVWA, SMB) |

---

## 🛠️ Ferramentas e Arquivos Utilizados

* **Kali Linux:** Distribuição base para testes de segurança.
* **Medusa:** Ferramenta modular e paralela de quebra de login em linha de comando.
* **Wordlists (`/wordlists`):** Dicionários customizados de usuários (`users.txt`) e senhas (`passwords.txt`) utilizados durante a auditoria.

### Parâmetros Principais do Medusa
* `-h`: Endereço IP ou hostname do alvo.
* `-U`: Caminho para a wordlist de usuários (ou `-u` para usuário único).
* `-P`: Caminho para a wordlist de senhas (ou `-p` para senha única).
* `-M`: Módulo do serviço alvo (`ftp`, `http`, `smbnt`, etc.).
* `-m`: Parâmetros específicos do módulo (como caminhos de formulários web).
* `-f`: Interrompe o ataque assim que a primeira credencial válida é encontrada.

---

## 🚀 Execução dos Testes (Passo a Passo)

### 1. Ataque ao Serviço FTP (Porta 21)
O protocolo FTP trafega credenciais em texto claro e, sem bloqueio de tentativas, permite testagem massiva de logins.

**Comando executado:**
```bash
medusa -h 192.168.56.102 -U wordlists/users.txt -P wordlists/passwords.txt -M ftp -f
```

* **Resultado:** O Medusa identificou com sucesso credenciais válidas para acesso ao servidor FTP.
* **Evidência:**
  ![Evidência FTP](images/01-ftp-bruteforce.png)

---

### 2. Ataque a Formulário Web / HTTP (DVWA)
Para aplicações web baseadas em formulários de autenticação (como o *Damn Vulnerable Web Application*), utilizamos o módulo `http` passando o diretório do formulário e a mensagem de falha retornada pelo servidor.

**Comando executado:**
```bash
medusa -h 192.168.56.102 -u admin -P wordlists/passwords.txt -M http -m DIR:/dvwa/login.php -m DENY-SIGNAL:"Login failed" -f
```

* **Resultado:** Ao monitorar a ausência da string `"Login failed"` na resposta HTTP, a ferramenta isolou a senha correta do painel administrativo.
* **Evidência:**
  ![Evidência Web](images/02-web-dvwa-bruteforce.png)

---

### 3. Ataque ao Serviço SMB (Porta 445)
O protocolo SMB (*Server Message Block*), amplamente utilizado para compartilhamento de arquivos em rede, é um alvo crítico para movimentação lateral quando protegido por senhas fracas.

**Comando executado:**
```bash
medusa -h 192.168.56.102 -U wordlists/users.txt -P wordlists/passwords.txt -M smbnt -f
```

* **Resultado:** Comprometimento de conta local via enumeração de credenciais no serviço SMB.
* **Evidência:**
  ![Evidência SMB](images/03-smb-bruteforce.png)

---

## 🛡️ Vulnerabilidades Identificadas e Medidas de Mitigação

Abaixo estão os riscos observados durante a simulação e as contramedidas recomendadas para defesa:

| Vulnerabilidade | Impacto | Medida de Mitigação (Hardening) |
| :--- | :--- | :--- |
| **Ausência de Rate Limiting / Lockout** | Permite milhares de tentativas por minuto sem bloqueio de IP ou conta. | Implementar políticas de bloqueio temporário de conta (*Account Lockout*) e ferramentas como **Fail2Ban** para banir IPs suspeitos. |
| **Política de Senhas Fracas** | Facilita a descoberta rápida via ataques de dicionário simples. | Exigir senhas complexas (mínimo 12+ caracteres, entropia alta) e bloquear senhas vazadas conhecidas. |
| **Falta de Autenticação Multifator (MFA)** | A posse da senha garante acesso total imediato ao serviço. | Habilitar **MFA/2FA** em painéis web e acessos remotos críticos. |
| **Exposição de Protocolos Inseguros** | O FTP envia senhas sem criptografia na rede (risco de *sniffing*). | Substituir FTP por **SFTP** ou **FTPS** e restringir o acesso SMB apenas a sub-redes internas confiáveis via firewall. |

---

## 📚 Conclusão

A prática demonstrou na prática como serviços mal configurados e credenciais previsíveis expõem a infraestrutura a comprometimentos automatizados. A combinação entre ferramentas ofensivas (Medusa) e análise defensiva reforça a importância da defesa em profundidade, monitoramento de logs de autenticação e gestão rigorosa de identidade.
