# 🔐 Desafio de Projeto - Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux

## 🎯 Objetivo
Documentar os estudos e testes realizados em ambiente controlado sobre ataques de força bruta e medidas de prevenção, como parte do **Bootcamp Santander Cibersegurança: do Zero à Prática** da [DIO](https://web.dio.me/track/bootcamp-santander-ciberseguranca-do-zero-a-pratica).

> ⚠️ **Aviso:** Todos os testes descritos foram realizados exclusivamente em ambiente de laboratório isolado para fins educacionais.

---

## 🖥️ Ambiente de Laboratório

- **Virtualizador:** VirtualBox
- **Tipo de Rede:** Host-Only (rede interna isolada)
- **Sub-rede:** `[ex: 192.168.56.0/24]`

| Máquina (VM) | Função | Sistema Operacional | Endereço IP | Observações |
| :--- | :--- | :--- | :--- | :--- |
| **Kali Linux** | Máquina Atacante | Kali Linux | `[ex: 192.168.56.102]` | Ferramenta Medusa instalada |
| **Metasploitable 2** | Máquina Alvo | Ubuntu (vulnerável) | `[ex: 192.168.56.101]` | Serviços FTP, SMB e DVWA |

*(Opcional: adicione aqui um print da configuração de rede ou do `ifconfig`/`ip a`)*
`![Configuração do Ambiente](images/ambiente.png)`

---

## 🧪 Cenários Estudados

### 1. Serviço FTP
- **O que é:** *(explique brevemente o que é o protocolo FTP e por que senhas fracas são um risco)*
- **O que foi observado:** *(descreva o que você testou/aprendeu na aula)*
- **Evidência:** `![Teste FTP](images/ftp.png)`

### 2. Formulário Web (DVWA)
- **O que é:** *(explique brevemente o que é o DVWA e como funciona a autenticação em formulários web)*
- **O que foi observado:** *(descreva o que você testou/aprendeu)*
- **Evidência:** `![Teste DVWA](images/dvwa.png)`

### 3. Serviço SMB
- **O que é:** *(explique brevemente o que é o SMB e o conceito de password spraying)*
- **O que foi observado:** *(descreva o que você testou/aprendeu)*
- **Evidência:** `![Teste SMB](images/smb.png)`

---

## 🛡️ Medidas de Mitigação e Prevenção
- Uso de senhas fortes e políticas de complexidade.
- Limitação de tentativas de login (*rate limiting*) e bloqueio temporário de conta.
- Autenticação multifator (MFA).
- Desativar serviços ou portas que não estejam em uso.

---

## 📚 Aprendizados e Referências
- *(Liste aqui o que você aprendeu de mais importante neste desafio)*
- [Bootcamp Santander Cibersegurança: do Zero à Prática (DIO)](https://web.dio.me/track/bootcamp-santander-ciberseguranca-do-zero-a-pratica)
- [Documentação do Kali Linux](https://www.kali.org/)
- [DVWA](http://www.dvwa.co.uk/)
