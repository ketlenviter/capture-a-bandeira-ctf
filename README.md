# 🚩 Capture a Bandeira (CTF)

**Análise de vulnerabilidade em serviço FTP**

Em um laboratório virtual com Kali Linux e Metasploitable 2, investiguei se uma falha no serviço FTP permitia ler remotamente o arquivo `flag.txt`.

## Evidências e resultado

| Ferramenta | O que observei |
| --- | --- |
| Nmap | O servidor FTP informou a versão vsftpd 2.3.4. |
| Metasploit | A sessão remota foi aberta e o endereço IP correspondia ao da máquina do laboratório. |

**Bandeira capturada.** A mensagem lida remotamente coincidiu com a que verifiquei no terminal local do Metasploitable 2.

## Aprendizado

Aprendi a diferenciar um indício de vulnerabilidade de um impacto comprovado. A versão do serviço indicava um possível risco. A leitura remota demonstrou como a falha poderia comprometer a confidencialidade dos dados.
