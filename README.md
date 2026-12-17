Simulando um Malware em Python e Aprendendo a se Proteger
Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger

🛡️ Python Ransomware Simulation (Educational Project)
Este repositório contém uma implementação educacional e controlada de um ransomware básico desenvolvido em Python. O objetivo principal deste projeto é demonstrar os conceitos fundamentais de criptografia simétrica aplicada a ficheiros, manipulação de diretórios com os.walk e a importância de controlos defensivos de segurança.

⚠️ AVISO LEGAL: Este software foi desenvolvido exclusivamente para fins de estudo, testes em laboratório isolado e aprendizagem em cibersegurança. O autor não se responsabiliza pelo uso indevido deste material.

⚙️ Tecnologias e Bibliotecas
Linguagem: Python 3.x
Biblioteca de Criptografia: cryptography (Fernet - Criptografia simétrica AES)
Sistema Operativo de Testes: Linux / Ubuntu 24.04
📂 Estrutura do Projeto
/malware
│
├── ransomware.py        # Script responsável por gerar a chave e criptografar os dados
├── descriptografar.py   # Script responsável por carregar a chave e restaurar os ficheiros
├── chave.key            # Chave criptográfica gerada automaticamente (NÃO deve ser perdida)
└── LEIA ISSO.txt        # Nota de resgate gerada durante a simulação



# 📧 Automatização do keylogger para enviar por email

Este repositório contém uma implementação educacional de um keylogger desenvolvido em **Python** que interceta eventos de teclado em tempo real e automatiza a exfiltração periódica dos dados recolhidos através do protocolo **SMTP** (envio por correio eletrónico). O projeto destina-se ao estudo de telemetria de endpoints, análise de tráfego de rede e compreensão de canais de comunicação ocultos em cenários de cibersegurança e forense digital.

> **⚠️ AVISO LEGAL:** Este software foi desenvolvido exclusivamente para fins de estudo, testes em laboratório isolado e aprendizagem em cibersegurança. O autor não assume qualquer responsabilidade pelo uso indevido deste material.

---

## ⚙️ Tecnologias e Dependências
* **Linguagem:** Python 3.12
* **Bibliotecas Principais:** 
  * `pynput` (Gestão de eventos de escuta global de teclado)
  * `smtplib` e `email.mime` (Comunicação com servidores de correio eletrónico via SMTP)
  * `threading.Timer` (Execução de rotinas assíncronas e periódicas)
* **Gestão de Ambiente:** Ambiente virtual Python (`.venv`) para cumprimento das restrições PEP 668 do Ubuntu 24.04.

---

## 📂 Estrutura do Projeto

```text
/KEYLOGGER-SMTP
│
├── keylogger_email.pyw  # Script principal de captura e envio automatizado para enviar por email
├── keylogger.pyw        # Script principal de captura e envio automatizado
├── .venv/               # Ambiente virtual isolado com as dependências instaladas
└── README.md            # Documentação técnica do projeto



🔒 Medidas de Mitigação e Defesa
Compreender o funcionamento destes mecanismos ajuda a estruturar defesas eficazes em ambientes corporativos:

Políticas de Backup Imutáveis: Cópias de segurança offline e isoladas são a melhor defesa contra ataques de ransomware.

Monitorização de Integridade (FIM): Ferramentas de detecção que identificam alterações em massa de extensões ou leitura/escrita rápida em diretórios críticos.

Princípio do Menor Privilégio: Restringir permissões de escrita de utilizadores e processos a pastas sensíveis.



🔒 Medidas de Mitigação e Defesa
A análise deste vetor de comunicação permite estruturar defesas eficazes em ambientes corporativos:

Filtros de Tráfego de Saída (Egress Filtering): Bloquear portas SMTP não autorizadas (como a porta 587 ou 465) nas firewalls perimetrais para impedir que estações de trabalho comunique diretamente com servidores de correio externos desconhecidos.

Monitorização de Tráfego de Rede (IDS/IPS): Deteção de tráfego SMTP anómalo gerado por processos de aplicações interpretadas (como interpretadores Python) em endpoints que não devem atuar como clientes de e-mail.

Soluções EDR / XDR: Implementar telemetria avançada para identificar comportamentos anómalos de acesso a APIs de escuta de input e conexões de rede persistentes em segundo plano.
