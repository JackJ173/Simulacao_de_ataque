# Ataques de Força Bruta com Medusa e Kali Linux (DIO)

Este repositório documenta um laboratório prático de **ataques de força bruta** utilizando **Kali Linux**, a ferramenta **Medusa** e ambientes vulneráveis como **Metasploitable 2** e **DVWA**.

O objetivo é **entender na prática** como funcionam ataques de brute force e password spraying em serviços como **FTP**, **SMB** e **aplicações web**, além de propor **medidas de mitigação**.

---

## 🧠 Objetivos de Aprendizagem

- Compreender ataques de força bruta em diferentes serviços (FTP, Web, SMB);
- Utilizar o Kali Linux e o Medusa em um ambiente controlado;
- Documentar processos técnicos de forma clara e organizada;
- Reconhecer vulnerabilidades comuns e boas práticas de defesa;
- Utilizar o GitHub como portfólio para registrar estudos e evidências.

---

## 🏗️ Topologia do Ambiente

Ambiente montado no **VirtualBox**, com rede **Host-Only** (isolada da internet).

| Host            | SO               | IP             | Papel     |
|-----------------|------------------|----------------|-----------|
| Kali            | Kali Linux       | 192.168.56.10  | Atacante  |
| Metasploitable2 | Linux vulnerável | 192.168.1.22   | Alvo FTP/SMB |
| DVWA (opcional) | Linux/PHP        | 192.168.1.22   | Alvo Web |

---

## ⚙️ Configuração das VMs

### Kali Linux

- Sistema: Kali Linux (64 bits)
- Rede: `Host-only Adapter`
- Teste de conexão:

```bash
ping 192.168.56.20
