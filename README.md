# Entregar-Projeto
Curso Cibersecurity

Este projeto prático de cibersegurança foi desenvolvido em um ambiente particular e controlado, usando Kali Linux, Medusa, Metasploitable 2 e DVWA. A ideia inicial foi entender na prática como funcionam as tentativas automatizadas de login para encontrar falhas fracas e ver os controles de segurança.
Por registro: Todos os testes aqui foram feitos apenas em máquinas virtuais próprias e isoladas.
Sendo em vista que todas as práticas foram realizados em ambientes com minha própria autorização em meu servidor.
IP explícito: 192.168.56.101 (máquina virtual)

Objetivo
Entender na prática como funcionam ataques de força bruta e password spraying
Usar ferramenta Medusa para testar os logins em diferentes serviços
Listar compartilhamentos SMB e checar como estão as permissões
Ver o estrago das senhas fracas e repetidas podem causar.
Documentar tudo e pensar em formas de proteger esses serviços.

Ambiente do laboratório
Para montar o laboratório de testes foi feito a instalação do VirtualBox, usei uma rede interna privada conectado e após todos os download realizados foi retirado da rede para não causar danos na rede doméstica (minha casa)
Kali Linux: Máquina de ataque
Medusa: A ferramenta usada para automatizar as tentativas de login
Metasploitable 2: O servidor alvo propositalmente vulnerável (IP:192.168.56.101)
DVWA: Aplicação web vulnerável que usei para testar formulários de login

Prática
Listando o compartilhamento SMB
Primeiramente, usei o smbclient para ver o que estava compartilhado na rede do servidor alvo 
Comando: smbclient -L //192.168.56.101 -U msfadmin
Na primeira tentativa ocorreu erro de login (NT_STATUS_LOGON_FAILURE), mas logo depois consegui listar os diretórios requeridos: print$, tmp, opt, IPC$, ADMIN$ e msfadmin.
Deus para perceber claramente a diferença nas permissões enquanto algumas pastas bloqueavam o acesso, a pasta tmp estava aberto para listagem.

O que aprendi: Mapear o que está visível na rede e checar permissões ajuda a achar brechas de arquivos expostos sem necessidades.

Password spraying no SMB com Medusa
Foi criado um arquivo de texto simples com alguns nomes de usuários para teste como ( user, msfadmin, admin e root) e uma lista curta de senhas comuns de laboratório. Depois, foi rodado o módulo smbnt do Medusa controlando o número de tentativas simultâneas para não travar o serviço.

Resultado: A medusa conseguiu validar o acesso da conta msfadmin no SMB, ganhando permissão inclusive no compartilhamento administrativo.

Resumo: Senhas previsíveis entregam o acesso de bandeja ao invaso. Usar senhas fortes e únicas faz total diferença.

Testando o formulário de login (HTTP no DVWA)
O módulo HTTP do medusa apontando direto para a página de login do DVWA (/dvwa/login.php), configurando os campos do formulário e a mensagem de erro padrão para a ferramenta saber quando o login falhava.
Resultado: Nos prints, O medusa marcou algumas contas de testes como login bem-sucedido. Isso mostra como um formulário web sem proteção fica exposto a robôs.

Testando o serviço FTP
Foi rodado o módulo de FTP do Medusa contra o serviço alvo e consegui capturar uma tela mostrando um login bem-sucedido para uma conta de teste.

Resumo dos resultados adqueridos no exercício 
    • SMB (com smbclient): Consegui listar os compartilhamentos e ver quais pastas tinham permissão aberta.
SMB (com Medusa): Encontrei uma credencial válida (msfadmin) com acesso administrativo.
    • HTTP / DVWA (com Medusa): O sistema automatizado conseguiu passar pelo formulário de login com contas de teste.
    • FTP (com Medusa): Tenho o registro parcial de um acesso bem-sucedido
