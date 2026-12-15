# Laboratório de Brute Force com Medusa

## 1. Objetivo

Este projeto tem como objetivo demonstrar, em um ambiente controlado, como funciona a auditoria de autenticação utilizando a ferramenta Medusa.

Os experimentos fazem parte dos estudos de introdução à cibersegurança e abordam reconhecimento de serviços, autenticação FTP, enumeração SMB, Password Spraying e automação de tentativas de autenticação em aplicações web.

## 2. Ambiente utilizado

- **Sistema operacional:** Kali Linux
- **Máquina de laboratório:** Metasploitable 2
- **Virtualização:** Oracle VirtualBox
- **Ferramenta de reconhecimento:** Nmap
- **Ferramenta de auditoria:** Medusa
- **Ferramentas de enumeração:** Enum4linux e smbclient
- **Automação web:** Python 3 e Requests
- **Rede:** Host-only, isolada da rede externa

### Endereçamento

Os testes foram realizados utilizando endereços privados da rede virtual Host-only.

## 3. Reconhecimento do ambiente com Nmap

Foi realizada uma varredura utilizando o Nmap para identificar portas abertas e serviços disponíveis na máquina Metasploitable 2.

**Comando utilizado:**

```bash
nmap -sV IP_DO_METASPLOITABLE
```

**Principais serviços identificados:**

- FTP: porta 21, vsftpd 2.3.4
- HTTP: porta 80, Apache 2.2.8
- SMB: portas 139 e 445, Samba
- FTP alternativo: porta 2121, ProFTPD 1.3.1

**Evidência:**

`images/02-reconhecimento-nmap.png`

## 4. Identificação dos serviços FTP

Foi realizada uma verificação específica das portas FTP para identificar os serviços e suas respectivas versões.

**Comando utilizado:**

```bash
nmap -p 21,2121 -sV IP_DO_METASPLOITABLE
```

**Resultado:**

Foram identificados dois serviços FTP:

- Porta 21: vsftpd 2.3.4
- Porta 2121: ProFTPD 1.3.1

Essa etapa permitiu identificar os serviços disponíveis antes dos testes de autenticação.

**Evidência:**

`images/03-identificacao-servicos-ftp.png`

## 5. Verificação de acesso anônimo FTP

Foi realizado um teste de conexão ao serviço FTP utilizando o usuário `anonymous`.

O servidor aceitou a autenticação anônima, retornando a mensagem `230 Login successful`.

Entretanto, a listagem do diretório raiz não apresentou arquivos ou pastas visíveis.

**Evidência:**

`images/04-acesso-anonimo-ftp.png`

## 6. Verificação dos módulos do Medusa

Antes de realizar os testes de autenticação, foram verificadas as funcionalidades disponíveis na instalação do Medusa.

Foram identificados os módulos FTP e SMBNT, utilizados nas etapas seguintes.

**Comandos utilizados:**

```bash
medusa -M ftp -q
medusa -M smbnt -q
```

**Evidência:**

`images/06-medusa-modulos.png`

## 7. Auditoria de autenticação FTP com Medusa

Foi realizado um teste controlado utilizando pequenas listas de usuários e senhas criadas especificamente para o laboratório.

**Comando utilizado:**

```bash
medusa -h IP_DO_METASPLOITABLE -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 1 -f
```

**Parâmetros utilizados:**

- `-h`: endereço IP do alvo.
- `-U`: arquivo contendo os usuários.
- `-P`: arquivo contendo as senhas.
- `-M ftp`: módulo de autenticação FTP.
- `-t 1`: uma tarefa simultânea.
- `-f`: interrompe a auditoria após encontrar uma credencial válida no host.

**Resultado:**

O Medusa identificou uma combinação válida de credenciais padrão da máquina de laboratório.

O experimento demonstrou o risco associado ao uso de senhas fracas ou padrões.

**Evidência:**

`images/07-medusa-ftp.png`

## 8. Wordlists utilizadas

Foram criadas listas pequenas e específicas para os testes:

- `wordlists/usuarios.txt`
- `wordlists/senhas.txt`
- `wordlists/usuarios-smb.txt`
- `wordlists/senhas-smb.txt`

As listas foram utilizadas exclusivamente no ambiente virtual isolado.

Os arquivos contendo senhas foram mantidos fora da versão pública do repositório, evitando a exposição desnecessária de credenciais de teste.

## 9. Enumeração de usuários SMB

Foi utilizada a ferramenta Enum4linux para verificar as informações disponibilizadas pelo serviço SMB sem autenticação.

**Comando utilizado:**

```bash
enum4linux -U IP_DO_METASPLOITABLE
```

**Resultado:**

O servidor permitiu uma sessão anônima e disponibilizou informações sobre as contas existentes no sistema.

Foram identificadas contas que puderam ser consideradas candidatas para os testes controlados de autenticação posteriores.

A enumeração demonstra como configurações permissivas podem expor informações sobre usuários do sistema.

**Evidências:**

- `images/08a-smb-sessao-anonima.png`
- `images/08b-smb-usuarios.png`

## 10. Enumeração de compartilhamentos SMB

Foi utilizada a ferramenta smbclient para identificar os compartilhamentos disponibilizados pelo servidor sem autenticação.

**Comando utilizado:**

```bash
smbclient -L //IP_DO_METASPLOITABLE -N
```

**Resultado:**

O servidor permitiu login anônimo e apresentou os seguintes compartilhamentos:

- print$
- tmp
- opt
- IPC$
- ADMIN$

A listagem demonstra exposição de informações sobre os recursos compartilhados do servidor.

A visualização dos compartilhamentos não significa necessariamente que todos permitem leitura ou escrita.

**Evidência:**

`images/09-smb-compartilhamentos.png`

## 11. Análise de acesso anônimo ao compartilhamento SMB

Foi realizado um teste para verificar se o compartilhamento `tmp` permitia acesso anônimo.

**Comando utilizado:**

```bash
smbclient //IP_DO_METASPLOITABLE/tmp -N -c 'ls'
```

**Resultado:**

O servidor permitiu autenticação anônima e disponibilizou a listagem do conteúdo do compartilhamento `tmp`.

Foram identificados diretórios e arquivos relacionados a componentes do sistema e sessões de usuários.

O resultado demonstra exposição de informações por meio de permissões de acesso anônimo no SMB.

Não foram realizadas alterações, exclusões ou transferências de arquivos.

**Evidência:**

`images/10-smb-listagem-tmp.png`

## 12. Password Spraying no SMB

Nesta etapa, foi realizado um teste controlado de Password Spraying utilizando o Medusa e o módulo `smbnt`.

O objetivo foi testar uma única senha contra duas contas identificadas anteriormente durante a enumeração SMB.

**Arquivos utilizados:**

- `wordlists/usuarios-smb.txt`
- `wordlists/senhas-smb.txt`

**Quantidade de contas:** 2

**Quantidade de senhas:** 1

**Comando utilizado:**

```bash
medusa -h IP_DO_METASPLOITABLE -U wordlists/usuarios-smb.txt -P wordlists/senhas-smb.txt -M smbnt -t 1
```

**Resultado:**

- A conta `user` não foi autenticada.
- A conta `msfadmin` foi autenticada com sucesso.
- O serviço SMB informou acesso permitido ao compartilhamento `ADMIN$`.

O teste demonstrou como uma senha compartilhada ou previsível pode comprometer contas quando não existem controles adequados de autenticação.

**Medidas de mitigação:**

- Utilizar senhas fortes e exclusivas.
- Evitar senhas padrão.
- Implementar políticas de bloqueio ou limitação de tentativas.
- Monitorar falhas e sucessos de autenticação.
- Restringir o acesso a compartilhamentos administrativos.
- Aplicar o princípio do menor privilégio.

**Evidência:**

`images/11-medusa-password-spraying-smb.png`

## 13. Automação de tentativas no DVWA com Python

Nesta etapa, foi realizada uma simulação controlada de tentativas de autenticação no módulo Brute Force do DVWA, utilizando Python e a biblioteca Requests.

**Ambiente:** DVWA hospedado no Metasploitable 2.

**Nível de segurança:** Low.

**Ferramenta:** Python 3 + Requests.

O script realizou três tentativas utilizando uma lista reduzida de senhas de teste.

**Resultado:**

- Duas tentativas não foram autenticadas.
- Uma tentativa foi bem-sucedida.
- O script interrompeu a execução após identificar a credencial válida.

**Conceitos praticados:**

- Requisições HTTP GET e POST.
- Gerenciamento de sessões e cookies.
- Envio de dados em formulários.
- Laços de repetição e condicionais em Python.

**Conclusão:**

O experimento demonstrou como a ausência de controles adequados de autenticação pode permitir tentativas automatizadas de descoberta de senhas.

**Medidas de mitigação:**

- Limitar a frequência de tentativas de autenticação.
- Implementar mecanismos de bloqueio temporário.
- Utilizar autenticação multifator.
- Monitorar tentativas suspeitas.
- Evitar senhas padrão ou previsíveis.

**Evidência:**

`images/12-dvwa-automacao-python.png`

## 14. Considerações finais

Os experimentos demonstram a importância de utilizar senhas fortes, substituir credenciais padrão, restringir acessos desnecessários e monitorar tentativas repetidas de autenticação.

Também foi possível praticar o reconhecimento de serviços, a enumeração de usuários e compartilhamentos, o uso de ferramentas de auditoria e a automação de requisições HTTP com Python.

Todos os testes foram realizados em máquinas virtuais próprias, dentro de um ambiente controlado, com finalidade exclusivamente educacional.
