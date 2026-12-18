Desafio Medusa — Força Bruta em FTP, DVWA e SMB
Projeto prático utilizando Kali Linux e a ferramenta Medusa, em conjunto com ambientes vulneráveis (Metasploitable 2 e DVWA), para simular cenários de ataque de força bruta e exercitar medidas de prevenção.
Ambiente
Duas VMs no VirtualBox: Kali Linux (atacante) e Metasploitable 2 (alvo), em rede host-only (isolada, sem acesso à internet).
IP do Metasploitable: 192.168.56.102
1. Força bruta em FTP
A primeira sessão foi abrir o Metasploitable e, a partir da linha abaixo, rodada dentro de seu terminal, conseguir o seu número de IP:
bash
>> ifconfig

Esse IP pode ser testado do seguinte modo:
bash
>> nmap -p 21 -sV <IP\\\_METASPLOITABLE>

A partir disto, já no Kali Linux, foi rodado o comando a fim de usar uma lista de usuários e senhas que serão utilizados para realizar a invasão por força bruta no Metasploitable:
bash
>> medusa -h <IP\\\_METASPLOITABLE> -U usuarios.txt -P senhas.txt -M ftp -t 4 -f

O programa testará usuário e senha, um a um, até encontrar aquela que corresponde à credencial válida do Metasploitable.
Primeiro testou-se uma wordlist pequena e customizada por ser mais rápida; em seguida, para validar robustez, testou-se contra o rockyou.txt, uma wordlist pública maior:
bash
>> medusa -h <IP\\\_METASPLOITABLE> -u msfadmin -P /usr/share/wordlists/rockyou.txt -M ftp -t 4 -f

Resultado: Credencial encontrada
Mitigação (FTP)
Desabilitar login anônimo
Usar autenticação forte (senhas complexas, sem padrões óbvios)
Limitar tentativas de login (fail2ban ou equivalente)
Preferir protocolos seguros (SFTP/FTPS) em vez de FTP puro
2. Automação de tentativas em formulário web (DVWA)
O primeiro passo é a criação das wordlists:
cash
>> echo -e "user\\\\nmsfadmin\\\\nadmin\\\\nroot" > users.txt
>> echo -e "123456\\\\npassword\\\\nqwerty\\\\nmsfadmin" > pass.txt

Em seguida, usamos o código abaixo para automatizar tentativas de login no formulário web do DVWA, testando todas as combinações possíveis de usuário e senha das duas wordlists, reportando cada credencial válida encontrada ao longo do processo:
bash
>> medusa -h 192.168.56.102 -U users.txt -P pass.txt -M web-form \\\\
  -m PAGE:'/dvwa/login.php' \\\\
  -m FORM:'username=^USER^\\\&password=^PASS^\\\&Login=Login' \\\\
  -m 'FAIL=Login failed' -t 6
```

|Parte|Função|
|-|-|
|`-h 192.168.56.102`|Define o alvo — o IP onde o DVWA está rodando|
|`-U users.txt`|Lista de nomes de usuário a testar (ex: user, msfadmin, admin, root)|
|`-P pass.txt`|Lista de senhas a testar (ex: 123456, password, qwerty)|
|`-M web-form`|Diz ao Medusa para usar o módulo de formulário web, que sabe enviar requisições POST como um navegador faria|
|`-m PAGE:'/dvwa/login.php'`|Informa qual página contém o formulário de login a atacar|
|`-m FORM:'username=^USER^\\\&password=^PASS^\\\&Login=Login'`|Informa como o formulário é estruturado — os nomes dos campos (username, password) e onde entram as tentativas (^USER^ e ^PASS^ são substituídos a cada tentativa)|
|`-m 'FAIL=Login failed'`|Diz ao Medusa como reconhecer uma tentativa errada — se a resposta da página contiver o texto "Login failed", ele entende que a senha estava errada e segue para a próxima|
|`-t 6`|Roda 6 tentativas simultâneas contra o mesmo host, acelerando o ataque|

\*\*Resultado\*\*: Credencial encontrada

### Mitigação (Formulário web)

\* CAPTCHA após algumas tentativas
\* Limite de tentativas por IP
\* Bloqueio temporário de conta após falhas consecutivas
\* Autenticação multifator (MFA)

## 3\\. Password spraying em SMB (com enumeração de usuários)

Após a tentativa de força bruta no formulário web, o foco foi direcionado para o serviço SMB da máquina, iniciando pela fase de enumeração com o enum4linux, a fim de levantar usuários e configurações antes de um ataque mais direcionado.

O comando abaixo serve para enumerar informações do serviço SMB/Samba no alvo — levanta usuários, grupos, compartilhamentos e política de senha da máquina:

bash
>> enum4linux -a 192.168.56.102 | tee enum4\\\_output.txt


Novamente a criação de wordlists, mas agora com vários usuários e poucas senhas:

bash
>> echo -e "user\\\\nmsfadmin\\\\nservice" > smb\\\_users.txt
>> echo -e "password\\\\n123456\\\\nWelcome123\\\\nmsfadmin" > senhas\\\_spray.txt


Por fim, o ataque de spray:

bash
>> medusa -h 192.168.56.102 -U smb\\\_users.txt -P senhas\\\_spray.txt -M smbnt -t 2 -T 50


|Parte|Função|
|-|-|
|`-M smbnt`|Módulo do Medusa para autenticação SMB/NTLM (protocolo de login do Windows/Samba)|
|`-U smb\\\_users.txt`|A lista de usuários enumerada|
|`-P senhas\\\_spray.txt`|As poucas senhas fracas a testar|
|`-t 2`|Tentativas simultâneas por host|
|`-T 50`|Hosts testados em paralelo (relevante se o alvo fosse uma faixa de rede, não só um IP)|

O Medusa testa cada senha da lista contra cada usuário da lista, mas a lógica pretendida do spraying — diferente de como o Medusa necessariamente executa por padrão — é testar a senha 1 contra todos os usuários, depois a senha 2 contra todos, e assim por diante. Isso evita bloqueio de conta por excesso de tentativas erradas no mesmo usuário, e é o que diferencia essa técnica da força bruta clássica: poucas senhas contra muitos usuários, em vez de muitas senhas contra um usuário só.

\*\*Resultado\*\*: Credencial encontrad

### Mitigação (SMB)

\* Política de lockout de conta
\* Desabilitar SMBv1
\* Monitorar logs de autenticação (tentativas de vários usuários em curto intervalo)
\* Segmentação de rede, limitando exposição do serviço SMB

