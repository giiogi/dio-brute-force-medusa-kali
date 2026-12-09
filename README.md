# Simulação de Ataque de Força Bruta com Medusa e Kali Linux

> **Aviso Ético:** este projeto foi feito exclusivamente para fins educacionais em um laboratório local e isolado.

## 🎯 Objetivo do Projeto

Desenvolvido durante o **Bootcamp Santander Cibersegurança (DIO)**, este projeto documenta a execução de testes de força bruta em um ambiente de laboratório isolado. O objetivo principal é demonstrar na prática como a falta de políticas robustas de autenticação permite que invasores descubram credenciais válidas de forma automatizada, reforçando a importância de controles defensivos para proteger sistemas e redes.

## 🔍 Cenários e Serviços Avaliados

Utilizando o **Kali Linux** e a ferramenta **Medusa**, explorei falhas de autenticação em três serviços essenciais:

1. **FTP:** Teste de força bruta direto no protocolo de transferência de arquivos, explorando a ausência de bloqueio por tentativas falhas.
2. **Aplicação Web (DVWA):** Ataque automatizado via formulário HTTP (-M http), simulando a invasão de painéis de login web sem mecanismos de limitação de requisições.
3. **SMB:** Enumeração e tentativa de quebra de senhas em compartilhamentos de rede, demonstrando o impacto de credenciais fracas em ambientes corporativos.

---

## 🖥️ Ambiente de Laboratório
- **Hypervisor:** VirtualBox (rede isolada `Host-only` / `HostNetwork`)
- **Máquina Atacante:** Kali Linux (`192.168.56.2`)
- **Máquina Alvo:** Metasploitable 2 (`192.168.56.3`)
- 
### 📡 Conectividade e Varredura Inicial

Antes de iniciar os testes de força bruta, realizei a etapa de reconhecimento para validar a comunicação com a máquina alvo e mapear a superfície de ataque:

1. **Identificação de IP e Conectividade (`ping`):
   ** Após obter o endereço IP do alvo na rede isolada do laboratório (via `ip a` na máquina vítima) utilizei o comando `ping -c 4 192.168.56.3` a partir do Kali Linux para confirmar que os pacotes ICMP estavam chegando e que havia estabilidade na comunicação entre os hosts.
   
2. **Mapeamento de Portas e Serviços (`nmap`):
   ** Com a conectividade validada, executei uma varredura com o **Nmap** (`nmap -sV 192.168.56.`) para identificar quais portas estavam abertas e enumerar as versões dos serviços ativos. Essa etapa foi essencial para confirmar a disponibilidade dos alvos do laboratório: **FTP** (porta 21), **HTTP/Web** (porta 80) e **SMB** (portas 139/445).


```bash
ping -c 3 192.168.56.3
nmap -sV 21,22,80,445,139 192.168.56.3

```

![IP do Metasploitable 2](images/01-ip-metasploitable.png)
![Teste de conectividade](images/02-lab-ping.png)
![Varredura de portas com Nmap](images/04-nmap-sv.png)

---

###  Criação das Wordlists (`users.txt` e `pass.txt`)

Para automatizar as tentativas de autenticação no Medusa, utilizei dois arquivos de texto simples  chamados de **wordlists**  armazenados no diretório `/wordlists`:

* **`users.txt`:** Contém uma lista de possíveis nomes de usuário (um por linha), como `admin`, `user`, `msfadmin` ou `root`, que a ferramenta testa sequencialmente contra o serviço alvo.
* **`pass.txt`:** Reúne um conjunto de senhas comuns ou previsíveis (como `123456`, `password`, `admin`, `msfadmin`) que serão combinadas com cada usuário da primeira lista.

#### Como os arquivos foram criados no Kali Linux

Organizei o ambiente de trabalho pelo terminal criando um diretório dedicado e populando os arquivos diretamente via linha de comando:

1. **Criação dos arquivos de wordlist:**
```bash
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
echo -e 'user\nmsfadmin\nadmin\nroot' > users.txt 
```
\

---

## ⚔️ Cenário 1 — Força Bruta em FTP

Com a porta **21 (FTP)** identificada como aberta na varredura inicial, executei o **Medusa** apontando para as wordlists criadas anteriormente para testar combinações automatizadas de login.

### Comando Executado

```bash
medusa -h 192.168.56.3 -U users.txt -P pass.txt -M ftp
```
Após testar as combinações, o Medusa identificou a credencial válida (msfadmin/msfadmin) ([SUCCESS]). Para comprovar o acesso real e descartar falsos-positivos, conectei-me diretamente ao alvo rodando ftp 192.168.56.3, obtendo a confirmação 230 Login successful.

![Medusa testando FTP](images/05-medusa-ftp.png)
![Login validado no FTP](images/06-ftp-login-sucesso.png)

---

## 🌐 Cenário 2 — Formulário Web (DVWA) e Falsos-Positivos

Diferente de protocolos baseados em estado como o FTP, os formulários de autenticação web exigem entender como a aplicação processa os dados enviados antes de automatizar o ataque.

### 1. Inspeção do Formulário de Login

Antes de executar o Medusa, acessei a página de login do **DVWA** (`http://192.168.56.3/dvwa/login.php`) pelo navegador e utilizei as **Ferramentas do Desenvolvedor (DevTools — `F12`)** nas abas *Inspector* e *Network* para mapear a estrutura da requisição:

* **Método de envio:** `POST`
* **Caminho do formulário (`DIR`):** `/dvwa/login.php`
* **Campos do formulário:** `username` e `password`

### 2. Execução do Medusa (`-M http`) e o Problema dos Falsos-Positivos

Com os parâmetros identificados, executei o Medusa utilizando o módulo `-M http` apontando para o diretório da aplicação:

```bash
medusa -h 192.168.56.3 -U users.txt -P pass.txt -M http -m PAGE:'/dvwa/login.php' -m FORM:'username=^USER^&password=^PASS^&Login=Login' -m 'FAIL=Login failed' -t 6
```
Por que ocorreram falsos-positivos e como o acesso foi validado: Ao executar o comando acima, o módulo -M http não reconheceu os parâmetros de controle de formulário (PAGE, FORM e FAIL) necessários para interpretar o retorno da aplicação web; como o servidor devolveu o código de status HTTP 200 OK ao carregar a tela de login em todas as requisições, o Medusa interpretou cada resposta como bem-sucedida e marcou todas as tentativas da wordlist como [SUCCESS]. Diante disso, realizei a validação manual diretamente no navegador (http://192.168.56.3/dvwa/login.php), testando as combinações da lista até confirmar que apenas admin / password concedia acesso real ao painel interno do DVWA.

![Inspeção do formulário DVWA](images/07-dvwa-inspecao.png)
![Falsos-positivos no Medusa HTTP](images/08-medusa-http-falso-positivo.png)
![Validação manual no DVWA](images/09-dvwa-login-validado.png)

---

## 🔗 Cenário 3 — Enumeração SMB, Password Spraying e `smbclient`

Com as portas **139** e **445 (SMB)** abertas no alvo (`192.168.56.3`), executei um fluxo completo combinando reconhecimento prévio, ataque automatizado de credenciais e validação dos compartilhamentos expostos na rede.

### 1. Enumeração com `enum4linux`

Antes de iniciar as tentativas de senha, utilizei o **`enum4linux`** para coletar informações expostas pelo serviço SMB sem necessidade de autenticação prévia (sessão nula):

```bash
enum4linux -a 192.168.56.3
```
Essa etapa permitiu mapear nomes de usuários válidos do sistema (como msfadmin, root, user, entre outros), grupos locais, políticas de senha e os compartilhamentos de rede disponíveis no servidor — alimentando a wordlist de usuários com alvos reais.

### 2. Ataque de Password Spraying no SMB com Medusa

De posse dos usuários enumerados, executei o Medusa utilizando o módulo smbnt para testar combinações de senhas comuns contra as contas identificadas (técnica conhecida como Password Spraying, que evita bloquear uma única conta com muitas tentativas seguidas):

``` bash
medusa -h 192.168.56.3 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```
A ferramenta confirmou como válida ([SUCCESS]) a credencial msfadmin / msfadmin.

Para comprovar o acesso real ao serviço SMB e listar os diretórios compartilhados disponíveis para o usuário comprometido, utilizei o utilitário smbclient:
```bash
smbclient -L //192.168.56.3 -U msfadmin
```
Após informar a senha msfadmin, o servidor autenticou a sessão e exibiu a tabela completa de compartilhamentos ativos na máquina alvo (como tmp, opt, print$ e IPC$), confirmando o impacto da falha de autenticação.

![Wordlists e preparação SMB](images/10-smb-wordlists.png)
![Credencial encontrada no SMB](images/11-medusa-smb-found.png)
![Acesso validado via smbclient](images/12-smbclient-acesso.png)

---

## 🛡️ Recomendações de Defesa e Mitigação

Sob uma perspectiva de **Purple Team** — unindo o conhecimento obtido na simulação ofensiva à implementação de controles defensivos —, os cenários explorados neste laboratório poderiam ser mitigados em ambientes corporativos por meio das seguintes boas práticas:

1. **Política de Senhas Fortes e Gestão de Credenciais:** Eliminar imediatamente senhas padrão (`admin`/`password`, `msfadmin`/`msfadmin`) e implementar políticas que exijam comprimento mínimo, complexidade e bloqueio contra senhas conhecidas em vazamentos, reduzindo drasticamente a eficácia de *wordlists* comuns.
2. **Autenticação Multifator (MFA):** Exigir um segundo fator de autenticação (como aplicativos autenticadores ou tokens físicos) em aplicações web, VPNs e acessos remotos. Mesmo que um atacante descubra uma senha válida via força bruta ou *password spraying*, o acesso será bloqueado sem o segundo fator.
3. **Bloqueio de Tentativas e Rate Limiting:** Configurar políticas de *Account Lockout* (bloqueio temporário após um limite de falhas consecutivas), aplicar *rate limiting* / CAPTCHA em formulários web e utilizar ferramentas como o **Fail2Ban** para banir automaticamente endereços IP que gerem múltiplas falhas de login em serviços como FTP e SMB.
4. **Redução da Superfície de Ataque e Segmentação:** Desativar protocolos legados ou inseguros que trafegam dados em texto claro (substituindo o **FTP** por **SFTP/FTPS**), restringir o acesso ao **SMB** apenas às sub-redes internas estritamente necessárias e desabilitar sessões nulas (*null sessions*) para impedir a enumeração anônima de usuários.
5. **Monitoramento Contínuo, Logs e Alertas (SIEM):** Centralizar os logs de autenticação de servidores, aplicações web e ativos de rede em uma solução de **SIEM**, criando regras de correlação para detectar e alertar a equipe de defesa (SOC) diante de picos de falhas de autenticação (`HTTP 200` repetitivos em endpoints de login, falhas de logon SMB/Windows Event ID `4625` ou múltiplas tentativas rejeitadas no FTP).
