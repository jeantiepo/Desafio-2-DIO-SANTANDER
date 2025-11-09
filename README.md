# Desafio 2 DIO SANTANDER CIBERSEGURANÇA 2025

Este projeto foi desenvolvido como parte de um desafio educacional com o objetivo de compreender o funcionamento prático de malwares, especificamente **Ransomware** e **Keylogger**, utilizando Python em um ambiente controlado e seguro.

**AVISO IMPORTANTE**
Todo o código e informação contidos neste repositório são estritamente para **fins educacionais e de pesquisa em segurança**. O uso destes scripts para atividades maliciosas, ilegais ou antiéticas é estritamente proibido. O autor não se responsabiliza por qualquer mau uso do material aqui apresentado.

## Objetivos do Projeto

* Compreender o mecanismo de criptografia de arquivos usado por ransomwares.
* Entender como keyloggers capturam e exfiltram dados.
* Refletir e documentar estratégias de defesa e mitigação contra essas ameaças.
* Utilizar Python e suas bibliotecas (`cryptography`, `pynput`) para simulações práticas.

---

## 1. Simulação de Ransomware

Este script simula um ransomware que criptografa arquivos em um diretório específico e cria uma nota de resgate.

### Componentes

* `MALWARE/ransoware.py`: Script que gera uma chave, encontra arquivos no diretório `teste_files/` e os criptografa.
* `AntMalware/Descritografar.py`: Script que carrega a chave e descriptografa os arquivos no diretório `teste_files/`.
* `chave.key`: Arquivo gerado que contém a chave de criptografia.
* `LEIA ISSO.txt`: Nota de resgate gerada pelo script.

### Como Funciona

1.  **Preparação:** Crie uma pasta chamada `teste_files` e adicione alguns arquivos de teste (ex: `.txt`, `.jpg`).
2.  **Execução (Criptografia):**
    ```bash
    python MALWARE/ransoware.py
    ```
    * Isso irá gerar a `chave.key` e o `LEIA ISSO.txt`.
    * Todos os arquivos em `teste_files` serão criptografados (seu conteúdo será alterado).
3.  **Execução (Descriptografia):**
    ```bash
    python AntMalware/Descritografar.py
    ```
    * O script usará a `chave.key` para reverter o processo e restaurar os arquivos originais.

---

## 2. Simulação de Keylogger

Este script simula um keylogger que captura as teclas digitadas pelo usuário.

### Componentes

* `MALWARE/keylogger.pyw`: Uma versão que salva todas as teclas digitadas em um arquivo local chamado `log.txt`. A extensão `.pyw` (no Windows) o executa de forma oculta, sem um console.
* `MALWARE/keylogger_email.pyw`: Uma versão mais furtiva que armazena os logs em memória e os envia para um e-mail configurado periodicamente.

### Como Funciona

1.  **Keylogger Local:**
    * Para testar, pode ser mais fácil renomear para `keylogger.py` e executar no terminal.
    ```bash
    python MALWARE/keylogger.py
    ```
    * Tudo o que for digitado será salvo em `log.txt` (este script precisa ser executado em um ambiente com interface gráfica, não em um terminal remoto "headless").

2.  **Keylogger com Envio por E-mail:**
    * **Configuração:** Antes de executar, você **deve** editar o arquivo `keylogger_email.pyw` e alterar as variáveis `EMAIL_ORIGEM`, `EMAIL_DESTINO` e `SENHA_EMAIL`.
    * **IMPORTANTE (Para Gmail):** Você não pode usar sua senha normal. Você precisa gerar uma **"Senha de App"** na configuração da sua conta Google.

---

## 3. Reflexão sobre Defesa e Mitigação

A parte mais importante deste estudo é entender como nos proteger.

### Contra Ransomware

* **Backups (A Regra 3-2-1):** A defesa mais eficaz. Mantenha **3** cópias dos seus dados, em **2** mídias diferentes, com **1** cópia offline (ou "air-gapped"/imutável). Se você for atingido, pode simplesmente restaurar o backup.
* **Princípio do Menor Privilégio:** Não execute tarefas diárias com uma conta de administrador. Se o malware for executado, seu dano será limitado aos arquivos que aquele usuário pode acessar.
* **Conscientização e Treinamento:** A maioria dos ransomwares entra por e-mails de phishing. Treinar usuários a não clicar em links ou baixar anexos suspeitos é crucial.
* **Software Atualizado:** Mantenha o sistema operacional e todos os aplicativos (especialmente navegadores e antivírus) atualizados para corrigir vulnerabilidades conhecidas.

### Contra Keyloggers

* **Antivírus e Anti-Malware:** Soluções de segurança modernas (como EDR - Endpoint Detection and Response) são boas em detectar comportamentos suspeitos, como a captura de teclas ou conexões de rede não autorizadas.
* **Firewall:** Um firewall bem configurado (especialmente de saída) pode bloquear a tentativa do keylogger de enviar os dados capturados para o invasor pela internet.
* **Autenticação de Múltiplos Fatores (MFA):** A melhor defesa. Mesmo que um invasor roube sua senha com um keylogger, ele não poderá fazer login sem o segundo fator (ex: o código do seu celular).
* **Teclados Virtuais:** Para inserir senhas em locais públicos ou em máquinas suspeitas, usar o teclado virtual do sistema operacional pode impedir a captura por keyloggers baseados em hardware ou API.

## Tecnologias Utilizadas

* Python 3
* cryptography: Para a simulação de ransomware (criptografia simétrica Fernet).
* pynput: Para a captura de eventos do teclado.
* smtplib / email.mime: Para o envio de e-mails.