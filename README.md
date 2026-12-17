# Segurança de Endpoints: conceitos e defesa

Material educacional sobre riscos associados a ransomware e captura não autorizada de teclas, com foco em prevenção, deteção e resposta a incidentes.

## Objetivos

- Reconhecer comportamentos suspeitos em endpoints e tráfego de rede.
- Entender por que backups isolados e testados são essenciais.
- Aplicar o princípio do menor privilégio e boas práticas de proteção de credenciais.
- Preparar uma resposta segura a incidentes sem executar malware.

## Riscos abordados

### Ransomware

Ransomware pode impedir o acesso a dados e tentar extorquir a vítima. A criptografia de ficheiros, quando usada indevidamente, pode causar perda de dados. Este repositório não contém código para localizar, alterar ou cifrar ficheiros.

### Captura de teclas e exfiltração

Keyloggers podem recolher informação digitada e enviá-la para terceiros. A captura de entrada e o envio de dados são invasivos; este repositório não contém código para monitorizar teclados, recolher dados ou comunicar com servidores de e-mail.

## Medidas defensivas

- Manter cópias de segurança offline ou imutáveis e testar regularmente a restauração.
- Usar contas sem privilégios administrativos no trabalho diário.
- Manter sistemas e aplicações atualizados e usar proteção de endpoint.
- Monitorizar alterações anómalas em ficheiros e processos inesperados.
- Restringir conexões de saída, incluindo tráfego SMTP não autorizado.
- Guardar credenciais em gestores de senhas; nunca as incluir no código ou em repositórios.
- Em caso de suspeita, isolar o dispositivo da rede e contactar a equipa responsável por resposta a incidentes. Não pagar nem apagar evidências antes de receber orientação.

## Exercícios seguros

1. Elabore uma lista de ativos e identifique quais precisam de cópias de segurança.
2. Escreva um plano de resposta para um endpoint que apresente alterações de ficheiros em massa.
3. Analise registos fornecidos pelo seu próprio ambiente de laboratório, sem recolher entradas de teclado nem dados pessoais.
4. Configure alertas para processos inesperados que tentem iniciar conexões SMTP.

## Escopo

Este é um recurso de conscientização e defesa. Não inclui malware, credenciais, amostras de dados, ferramentas de captura ou instruções para executar ações destrutivas. Qualquer exercício prático deve usar dados fictícios e sistemas autorizados.
