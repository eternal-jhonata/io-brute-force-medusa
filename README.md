# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o **Bootcamp Santander Cibersegurança (DIO)**. O objetivo é demonstrar, em ambiente controlado e isolado, como funcionam ataques de força bruta e *password spraying* contra os serviços **FTP**, **Web (DVWA)** e **SMB**, além de documentar medidas de prevenção e mitigação.

> ⚠️ **Aviso Legal:** Todos os testes aqui descritos foram realizados exclusivamente em um ambiente de laboratório local e isolado (VirtualBox). A execução dessas técnicas contra sistemas sem autorização expressa é ilegal.

---

## 🛠️ Ambiente de Laboratório

* **Hipervisor:** VirtualBox
* **Rede:** Rede Interna (*Host-Only Adapter*) para isolamento total da internet
* **Máquina Atacante:** Kali Linux (`192.168.56.101`)
* **Máquina Alvo:** Metasploitable 2 (`192.168.56.102`)
* **Ferramentas utilizadas:** Nmap, Medusa e navegador web

---

## 1. Reconhecimento Inicial

Antes de iniciar os testes de credenciais, foi realizada uma varredura com o **Nmap** para identificar as portas e serviços ativos no alvo:

```bash
nmap -sV -p 21,80,139,445 192.168.56.102
