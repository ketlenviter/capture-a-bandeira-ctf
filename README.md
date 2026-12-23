# 🚩 Capture a Bandeira (CTF)

## 📌 Objetivo

Neste laboratório, investiguei o impacto de uma vulnerabilidade em um serviço FTP, tendo como objetivo localizar e realizar a leitura de um arquivo chamado `flag.txt` em um ambiente virtual controlado.

## 🛠️ Ambiente e ferramentas

- VirtualBox
- Kali Linux
- Metasploitable 2
- Nmap
- Metasploit Framework

## 🔍 Desenvolvimento

### 1. Identificação do serviço

A análise do relatório do Nmap permitiu identificar os serviços disponíveis na máquina virtual e suas respectivas versões.

![Varredura de rede](imagens/02-varredura.png)

### 2. Verificação da bandeira

Após logar no Metaspoitable, foi verificada a existência e o conteúdo do arquivo `flag.txt` para validar o resultado final.

![Arquivo alvo](imagens/03-arquivo-alvo.png)

### 3. Análise da vulnerabilidade

A pesquisa realizada permitiu localizar o exploit a ser utilizado.

![Análise da vulnerabilidade](imagens/04-procure-exploit.png)

### 4. Registro do acesso remoto

O resultado demonstrou a abertura de uma sessão remota.

![Registro da sessão](imagens/05-usando-configurando.png)

As informações de rede confirmaram que a sessão correspondia à máquina virtual.

![Confirmação do ambiente](imagens/06-acesso.png)

### 5. Localização da bandeira

A análise dos diretórios demonstrou que o arquivo `flag.txt` estava presente na pasta do usuário `msfadmin`.

![Localização da bandeira](imagens/07-procurando-flag.png)

### 6. Captura da bandeira

A leitura do arquivo apresentou a mesma mensagem verificada anteriormente no terminal local, confirmando o cumprimento do objetivo.

![Bandeira capturada](imagens/08-capturando-flag.png)

## ✅ Resultado e conclusão

O desafio foi concluído com sucesso, demonstrando como uma vulnerabilidade em um serviço de rede pode comprometer a confidencialidade das informações.

A atividade contribuiu para o desenvolvimento dos meus conhecimentos em redes, Linux e segurança da informação, reforçando a importância da atualização de serviços, do controle de acesso e do monitoramento de sistemas.

---

> ⚠️ Projeto desenvolvido exclusivamente para fins educacionais, em ambiente virtual controlado.
