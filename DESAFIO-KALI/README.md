Processo do FTP:
    - Acessei o Metasploitable 2 e utilizei o comando ifconfig para confirmar o endereço IP da máquina-alvo. O resultado mostrou o endereço 192.168.56.102 na interface eth0.

    - No Kali Linux, criei duas listas simples para a simulação. A
    primeira contém nomes de usuário e a segunda reúne senhas.
    Usuários testados: msfadmin, admin, root, user, test, guest e
    administrator.
    Senhas testadas: 123456, password, admin, root, msfadmin,
    12345678, qwerty, letmein, user e test.

    - Confirmei se o Kali Linux conseguia se comunicar com a máquina-alvo do ataque com:
    ping -c 3 192.168.56.102

    - Utilizei o Nmap para identificar os serviços ativos:
    nmap -sV -p21,80,139,445 192.168.56.102 -oN resultados/nmap.txt
    O resultado mostrou no meio de outros serviços, a porta 21/TCP aberta com o
    servidor vsftpd 2.3.4, confirmando a presença do FTP que seria
    utilizado.

    - Executei o Medusa utilizando as listas de usuário e senha criadas antes:
    medusa -h 192.168.56.102 -U wordlists/users.txt -P wordlists/passwords.txt -M ftp -t 4 -f -O resultados/medusa-ftp.txt

    - Pra confirmar que o resultado apresentado pela ferramenta era o correto, realizei um acesso manual ao serviço FTP com a credencial encontrada:
    ftp 192.168.56.102
    Após informar o usuário e a senha, o servidor retornou a mensagem
    "230 Login successful". Em seguida, utilizei o comando ls, que listou o
    diretório vulnerable, comprovando que o acesso foi obtido com sucesso.
