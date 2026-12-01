# Laboratorio Kali Linux e Metasploitable 2

**Objetivo**

Documentar um laboratorio controlado para identificar servicos expostos e estudar, com listas pequenas de teste, tentativas de autenticacao e medidas de mitigacao. Todos os testes ficam restritos as maquinas virtuais deste laboratorio.

**Escopo e autorizacao**

* Origem: Kali Linux (`192.168.56.101/24`).
* Alvo autorizado: Metasploitable 2 (`192.168.56.102/24`).
* Rede VirtualBox: Host-only.
* Nenhum teste deve ser direcionado a sistemas fora deste laboratorio.
* Os resultados registrados neste documento vieram de testes realizados exclusivamente contra as VMs do laboratorio.

**Ambiente**

| Maquina | Funcao | Endereco IPv4 |
| --- | --- | --- |
| Kali Linux | Maquina de auditoria | `192.168.56.101/24` |
| Metasploitable 2 | Alvo vulneravel de laboratorio | `192.168.56.102/24` |

As duas maquinas virtuais estao configuradas em uma rede Host-only no VirtualBox. Essa configuracao permite a comunicacao entre o host e as VMs sem expor o alvo diretamente a rede local fisica.

**Conectividade**

Do Kali Linux, foi executado:

```bash
ping 192.168.56.102
```

Resultado observado: resposta recebida do alvo (`64 bytes from 192.168.56.102`, latencia de `0.614 ms` na resposta exibida). A conectividade entre as VMs foi confirmada.

**Reconhecimento de servicos**

Comando executado no Kali Linux:

```bash
nmap -sV -p 10-800 192.168.56.102
```

O alvo estava ativo. O Nmap identificou as seguintes portas TCP abertas no intervalo consultado:

| Porta | Servico | Versao identificada |
| --- | --- | --- |
| 21/tcp | FTP | vsftpd 2.3.4 |
| 22/tcp | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 23/tcp | Telnet | Linux telnetd |
| 25/tcp | SMTP | Postfix smtpd |
| 53/tcp | DNS | ISC BIND 9.4.2 |
| 80/tcp | HTTP | Apache httpd 2.2.8 (Ubuntu) DAV/2 |
| 111/tcp | rpcbind | versao 2 |
| 139/tcp | NetBIOS/SMB | Samba smbd 3.X - 4.X; grupo WORKGROUP |
| 445/tcp | SMB | Samba smbd 3.X - 4.X; grupo WORKGROUP |
| 512/tcp | exec | netkit-rsh rexecd |
| 513/tcp | login | rlogind |
| 514/tcp | shell | Netkit rshd |

O scan cobriu somente as portas TCP de 10 a 800, conforme o comando utilizado. O resultado identifica servicos e versoes anunciadas; por si so, nao comprova que uma autenticacao ou exploracao seja possivel.

**Teste FTP com Medusa**

O servico FTP foi identificado na porta 21. Em 2026-12-01, foi executado um teste com tres nomes de usuario e quatro senhas, apenas contra o alvo autorizado. Na execucao original, `users.txt` continha esses tres nomes; a lista foi preservada como `ftp-users.txt` para reproduzir esse resultado. A atualizacao posterior de `users.txt` nao altera o log historico:

```bash
medusa -h 192.168.56.102 -U ~/wordlists/ftp-users.txt -P ~/wordlists/passwords.txt -M ftp -t 1 > medusa-ftp.log 2>&1
grep 'ACCOUNT FOUND' medusa-ftp.log
```

O redirecionamento salva a saida completa em `medusa-ftp.log`. O `grep` mostra somente a linha de sucesso, reduzindo o ruido no terminal. O arquivo de log completo esta incluido neste repositorio.

Resultado filtrado:

```text
2026-12-01 14:13:04 ACCOUNT FOUND: [ftp] Host: 192.168.56.102 User: msfadmin Password: msfadmin [SUCCESS]
```

O Medusa testou as quatro senhas para cada um dos tres usuarios (12 combinacoes). Encontrou uma credencial valida para `msfadmin`; as tentativas com `test` e `usuario_teste` nao mostraram sucesso. O comando nao usou `-f`, entao continuou as tentativas depois de encontrar a primeira combinacao valida. A saida completa foi resumida aqui para destacar o resultado, sem repetir cada linha `ACCOUNT CHECK`.

Essa e uma credencial padrao conhecida da VM intencionalmente vulneravel Metasploitable 2 e serve somente para este laboratorio.

O login foi validado manualmente com o cliente FTP. O servidor respondeu `230 Login successful`; `pwd` confirmou o diretorio remoto `/home/msfadmin` e `ls -a` listou seu conteudo. Isso confirma acesso ao servico FTP, nao a um shell do sistema. `whoami` e um comando de shell, nao um comando aceito pelo prompt FTP; por isso, a tentativa digitada como `hoami` retornou `Invalid command`. A sessao FTP pode ser encerrada com `quit`.

**SMB e enumeracao de usuarios**

As portas 139 e 445 estao abertas. Em 2026-12-01, foi executada a enumeracao:

```bash
enum4linux -U 192.168.56.102
```

O servidor aceitou uma sessao sem usuario e senha (`username '', password ''`) e informou o grupo `WORKGROUP`. A ferramenta listou 35 contas, incluindo `msfadmin`, `user`, `root`, `www-data`, `mysql` e contas de servico. O trecho `Known Usernames` no inicio da saida e uma lista generica de nomes que a ferramenta conhece/testa; nao e a lista descoberta. As linhas `Account:` e `user:[...]` sao os nomes retornados pelo servidor.

Essa enumeracao confirma que os nomes existem na base de contas consultada, mas nao que todos possam autenticar por SMB. Muitos sao contas de sistema/servico e podem estar desabilitados. No campo `acb` desta saida, `0x10` aparece para `msfadmin` e `user`, enquanto `0x11` inclui a flag de conta desabilitada. Mesmo uma conta sem essa flag ainda precisa ter uma senha aceita pelo servico SMB.

O password spraying foi executado com uma unica senha contra sete nomes de usuario. No Kali, o arquivo `users.txt` usado no teste continha `msfadmin`, `test`, `usuario_teste`, `games`, `nobody`, `user` e `root`; a lista equivalente foi guardada neste repositorio como `wordlists/smb-users.txt`. A senha de teste foi `msfadmin`, registrada em `wordlists/spray.txt`.

```bash
medusa -h 192.168.56.102 -U ~/wordlists/smb-users.txt -P ~/wordlists/spray.txt -M smbnt -t 1 > ~/medusa-smb.log 2>&1
grep 'ACCOUNT FOUND' ~/medusa-smb.log
```

Resultado relevante:

```text
2026-12-01 14:40:54 ACCOUNT FOUND: [smbnt] Host: 192.168.56.102 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
```

O modulo aceitou a autenticacao SMB para `msfadmin` e reportou acesso permitido ao compartilhamento administrativo `ADMIN$`. O log completo esta em `medusa-smb.log`; as seis outras combinacoes nao produziram uma linha `ACCOUNT FOUND`.

A autenticacao e a listagem de compartilhamentos foram validadas manualmente:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

O servidor listou `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e `msfadmin`; a saida identificou Samba `3.0.20-Debian`. O cliente informou que reconectaria usando SMB1 para listar o workgroup e completou a listagem.

O compartilhamento `msfadmin` tambem foi acessado para listar seu diretorio:

```bash
smbclient //192.168.56.102/msfadmin -U msfadmin
```

No prompt SMB, `pwd` mostrou `\\192.168.56.102\msfadmin\` e `ls` listou entradas como `.mysql_history`, `.ssh`, `.rhosts` e `.bash_history`. Esses nomes indicam potencial exposicao de dados sensiveis, mas a listagem, por si so, nao comprova que o conteudo possa ser lido ou alterado. O acesso ao compartilhamento permite operacoes de arquivo autorizadas por suas permissoes; nao fornece um shell nem comprova execucao de comandos no sistema.

* Enumeracao de usuarios SMB: concluida; sessao anonima permitiu listar contas.
* Password spraying SMB: concluido com uma senha contra sete usuarios.
* Validacao com `smbclient`, listagem de compartilhamentos e listagem do diretorio `msfadmin`: concluida.

**DVWA**

O DVWA esta acessivel no Metasploitable 2 e foi configurado no nivel de seguranca `Low`. A tela de login da aplicacao foi testada manualmente com credenciais incorretas (`aaa`/`bbb`): o envio observado foi HTTP POST com os campos `username`, `password` e `Login=Login`, e a resposta foi `Login failed`.

Em seguida, na pagina **Vulnerabilities > Brute Force**, uma tentativa manual retornou `Username and/or password incorrect.`. A requisicao observada usou GET e os cookies de sessao `PHPSESSID` e `security=low`. O valor do cookie de sessao nao e registrado neste README, pois e um segredo temporario.

O formulario foi testado com Medusa usando uma lista de oito usuarios e a lista `wordlists/passwords.txt` (quatro senhas). O cookie da sessao foi passado como cabecalho localmente e omitido deste documento:

```bash
medusa -h 192.168.56.102 -U ~/wordlists/dvwa-users.txt -P ~/wordlists/passwords.txt -M web-form \
  -m FORM:"dvwa/vulnerabilities/brute/" \
  -m FORM-DATA:"GET?username=&password=&Login=Login" \
  -m DENY-SIGNAL:"Username and/or password incorrect." \
  -m CUSTOM-HEADER:"Cookie: PHPSESSID=<omitido>; security=low" -t 1 \
  > ~/medusa-dvwa.log 2>&1
```

O log `medusa-dvwa.log` registra sete usuarios com quatro tentativas cada (28 combinacoes), seguidos por `admin`, que foi o ultimo usuario da lista. Para `admin`, `senha_incorreta` falhou e `password` foi aceita; o Medusa encerrou apos 30 tentativas no total. Encontrada uma credencial para um usuario, o modulo marca esse usuario como concluido e nao testa as senhas restantes para ele. Como `admin` era o ultimo usuario, a lista terminou naturalmente, sem a opcao `-f`.

```text
2026-12-01 15:14:56 ACCOUNT FOUND: [web-form] Host: 192.168.56.102 User: admin Password: password [SUCCESS]
```

Para filtrar o log, execute o `grep` somente depois que o comando Medusa terminar:

```bash
grep 'ACCOUNT FOUND' ~/medusa-dvwa.log
```

Executar `grep` em paralelo com o redirecionamento pode fazer o arquivo ainda nao existir ou ainda nao conter a linha. A lista equivalente usada no Kali esta em `wordlists/dvwa-users.txt`. A validacao foi realizada somente contra o DVWA no Metasploitable 2, em nivel `Low`.

**Wordlists**

As listas pequenas em `wordlists/` contem dados ficticios de laboratorio. Elas nao sao abrangentes, nao devem conter credenciais pessoais e nao devem ser usadas contra sistemas externos. `users.txt` e a lista de trabalho atualizada; os arquivos `ftp-users.txt`, `smb-users.txt` e `dvwa-users.txt` preservam as listas correspondentes a cada cenario, para que cada log possa ser relacionado a sua execucao original.

Os arquivos deste repositorio ficam no sistema onde o projeto esta aberto; eles nao aparecem automaticamente dentro da VM Kali. Transfira a pasta `wordlists/` para o Kali (por uma pasta compartilhada do VirtualBox, por exemplo) ou recrie as listas diretamente nele. Se os arquivos estiverem no diretorio atual do projeto dentro do Kali, o comando FTP acima pode usar `wordlists/passwords.txt`.

Para recriar as listas diretamente no Kali:

```bash
mkdir -p wordlists
printf 'msfadmin\ntest\nusuario_teste\n' > wordlists/ftp-users.txt
printf 'senha_incorreta\npassword\n123456\nmsfadmin\n' > wordlists/passwords.txt
printf 'msfadmin\ntest\nusuario_teste\ngames\nnobody\nuser\nroot\n' > wordlists/smb-users.txt
printf 'msfadmin\n' > wordlists/spray.txt
printf 'msfadmin\ntest\nusuario_teste\ngames\nnobody\nuser\nroot\nadmin\n' > wordlists/dvwa-users.txt
```

**Mitigacoes consideradas**

* Usar senhas fortes, unicas e sem valores padrao.
* Limitar e monitorar tentativas de autenticacao, com atrasos ou bloqueio progressivo.
* Registrar e alertar sobre falhas repetidas de login.
* Desabilitar servicos desnecessarios e restringir os restantes por firewall e rede.
* Restringir compartilhamentos SMB por usuario e permissao minima; nao permitir acesso anonimo desnecessario.
* Nao armazenar senhas, chaves privadas ou outros segredos em historicos e diretorios compartilhados.
* Preferir protocolos seguros; evitar Telnet, FTP sem criptografia e servicos remotos legados.
* Manter sistemas e servicos atualizados.

**Conclusao**

A conectividade entre as VMs foi confirmada, diversos servicos legados foram identificados e os cenarios de autenticacao FTP, SMB e DVWA foram exercitados. Os resultados mostram o risco de credenciais padrao e fracas, enumeracao anonima e compartilhamentos acessiveis. As mitigacoes propostas incluem remover credenciais padrao, restringir servicos e compartilhamentos, limitar tentativas e monitorar os logs.

**Uso de IA como apoio**

Este trabalho foi realizado acompanhando as aulas da DIO, com o auxilio de uma ferramenta de inteligencia artificial como tutora complementar a professora. A IA foi usada para esclarecer conceitos, orientar a organizacao dos testes e apoiar a documentacao; a configuracao do laboratorio, a execucao dos comandos e a observacao dos resultados foram feitas pelo aluno.

**Evidencias**

Captura da validacao manual do login FTP:

![Sessao FTP validada no Metasploitable 2](invasao%20ftp.png)

O arquivo `medusa-ftp.log` contem a saida completa do teste automatizado. A captura mostra a sessao no ambiente de laboratorio; nao acesse nem copie arquivos do alvo que nao sejam necessarios para o exercicio.
