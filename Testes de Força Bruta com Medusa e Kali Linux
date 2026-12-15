# Testes de Força Bruta com Medusa e Kali Linux

## 1. Introdução

Os ataques de força bruta (*Brute Force Attacks*) são técnicas utilizadas em testes de segurança da informação para avaliar a resistência de mecanismos de autenticação diante de tentativas sistemáticas de descoberta de credenciais. Esse procedimento consiste em testar combinações de nomes de usuários e senhas até identificar possíveis credenciais válidas.

Neste laboratório, foi utilizado o **Kali Linux** como sistema operacional de ataque, tendo como principal ferramenta o **Medusa**, um framework desenvolvido para realizar testes automatizados de autenticação em diferentes serviços e protocolos de rede.

Como ambiente de testes, foi utilizado o **Metasploitable2**, um sistema operacional propositalmente vulnerável, desenvolvido para fins educacionais e para a realização de exercícios práticos de segurança ofensiva (*Offensive Security*).

Foram realizados testes de autenticação em três serviços:

- **FTP (File Transfer Protocol):** avaliação da segurança do mecanismo de autenticação do serviço FTP.
- **HTTP (DVWA):** testes de autenticação na aplicação web Damn Vulnerable Web Application (DVWA).
- **SMB (Server Message Block):** avaliação do mecanismo de autenticação e identificação de usuários por meio de enumeração de informações compartilhadas.

O laboratório teve como finalidade compreender o funcionamento de ataques de força bruta, a utilização de listas de usuários e senhas (*Wordlists*), a identificação de credenciais válidas e a importância da implementação de mecanismos de proteção contra tentativas indevidas de autenticação.

## 2. Objetivos

### 2.1. Objetivo Geral

Realizar testes controlados de força bruta utilizando a ferramenta Medusa no Kali Linux, avaliando a segurança dos mecanismos de autenticação dos serviços FTP, HTTP e SMB disponibilizados pelo ambiente vulnerável Metasploitable2.

### 2.2. Objetivos Específicos

- Compreender o funcionamento de ataques de força bruta e sua aplicação em testes de segurança.
- Conhecer e utilizar a ferramenta Medusa para automatizar tentativas de autenticação.
- Criar e utilizar listas de usuários e senhas (*Wordlists*).
- Identificar possíveis credenciais válidas nos serviços FTP, HTTP e SMB.
- Utilizar a ferramenta Enum4linux para realizar a enumeração de informações relacionadas ao serviço SMB.
- Analisar os resultados obtidos durante os testes.
- Compreender a importância de políticas de senhas fortes e mecanismos de proteção contra ataques de força bruta.

## 3. Desenvolvimento

### 3.1. Preparação do Ambiente

Inicialmente, foi configurado o ambiente de laboratório com duas máquinas virtuais:

- **Máquina de ataque:** Kali Linux, responsável pela execução das ferramentas de análise e testes de autenticação.
- **Máquina-alvo:** Metasploitable2, sistema operacional propositalmente vulnerável, utilizado como ambiente de testes.

O endereço IP da máquina-alvo foi identificado como `IP`, sendo utilizado como referência nos comandos executados durante o laboratório.

Os testes foram realizados exclusivamente no ambiente virtual controlado, sem interação com sistemas de terceiros.

### 3.2. Teste de Força Bruta no Serviço FTP

O primeiro procedimento consistiu na avaliação do serviço FTP disponibilizado pelo Metasploitable2.

Inicialmente, foi realizada uma tentativa de conexão com o serviço FTP da máquina-alvo, utilizando o seguinte comando:

```bash
ftp IP
```

Em seguida, foram criadas duas listas de palavras (*Wordlists*): uma contendo possíveis nomes de usuários e outra contendo possíveis senhas.

**Criação da lista de usuários:**

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
```

**Criação da lista de senhas:**

```bash
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

Com as listas criadas, foi utilizado o Medusa para realizar os testes automatizados de autenticação no serviço FTP.

**Execução do teste:**

```bash
medusa -h IP -U users.txt -P pass.txt -M ftp -t 6
```

**Descrição dos parâmetros:**

- `-h`: especifica o endereço IP do sistema-alvo.
- `-U`: informa o arquivo contendo a lista de usuários.
- `-P`: informa o arquivo contendo a lista de senhas.
- `-M ftp`: define o módulo de autenticação FTP.
- `-t 6`: estabelece a quantidade de tarefas paralelas utilizadas pelo módulo.

A execução permitiu testar combinações de usuários e senhas previamente definidas, possibilitando verificar se o serviço FTP aceitava credenciais presentes nas listas utilizadas.

### 3.3. Teste de Força Bruta na Aplicação Web DVWA (HTTP)

Na segunda etapa, foram realizados testes no mecanismo de autenticação da aplicação web DVWA (*Damn Vulnerable Web Application*), disponibilizada pelo Metasploitable2.

O endereço utilizado para acessar a página de autenticação foi:

```text
http://IP/dvwa/login.php
```

Para realizar os testes, foi utilizado novamente o Medusa, desta vez por meio do módulo HTTP.

O comando executado foi:

```bash
medusa -h IP -U users.txt -P pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL=Login failed' -t 6
```

**Descrição dos parâmetros adicionais:**

- `-M http`: seleciona o módulo de autenticação HTTP.
- `-m PAGE`: especifica o caminho da página de autenticação.
- `-m FORM`: define os campos e parâmetros enviados pelo formulário de login.
- `^USER^`: marcador substituído pelo nome de usuário da lista.
- `^PASS^`: marcador substituído pela senha da lista.
- `FAIL`: define a mensagem utilizada para identificar uma tentativa de autenticação malsucedida.
- `-t 6`: estabelece a quantidade de tarefas paralelas.

Nesse procedimento, o Medusa realiza as tentativas de autenticação utilizando as combinações disponíveis nas Wordlists, analisando as respostas recebidas pela aplicação web.

A identificação de uma autenticação bem-sucedida depende da correta configuração dos parâmetros do formulário e do reconhecimento das respostas retornadas pela aplicação.

### 3.4. Enumeração de Usuários no Serviço SMB

Na terceira etapa, foi realizada a enumeração de informações disponibilizadas pelo serviço SMB (*Server Message Block*) da máquina-alvo.

Para essa atividade, foi utilizada a ferramenta **Enum4linux**, que permite coletar informações sobre compartilhamentos, usuários, grupos e outros dados relacionados aos serviços SMB e NetBIOS.

O comando utilizado foi:

```bash
enum4linux -a IP | tee enum4_output.txt
```

**Descrição dos parâmetros:**

- `enum4linux`: executa a ferramenta de enumeração.
- `-a`: solicita a execução de um conjunto abrangente de verificações de enumeração.
- `IP`: endereço da máquina-alvo.
- `|`: encaminha a saída do comando.
- `tee`: exibe os resultados no terminal e, simultaneamente, salva as informações em um arquivo.
- `enum4_output.txt`: arquivo utilizado para armazenar os resultados da enumeração.

Após a execução, o arquivo gerado foi consultado utilizando o comando:

```bash
less enum4_output.txt
```

A análise das informações coletadas permite identificar dados que podem auxiliar na compreensão da superfície de exposição do serviço SMB, incluindo possíveis nomes de usuários que poderão ser utilizados em avaliações posteriores.

### 3.5. Teste de Autenticação no Serviço SMB

Após a etapa de enumeração, foram criadas novas listas de usuários e senhas para a realização dos testes de autenticação no serviço SMB.

**Criação da lista de usuários:**

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
```

**Criação da lista de senhas:**

```bash
echo -e "n123456\npassword\nwelcome\nmsfadmin" > senhas_spray.txt
```

Com as listas preparadas, foi utilizado o módulo `smbnt` do Medusa para avaliar o mecanismo de autenticação SMB.

**Comando utilizado:**

```bash
medusa -h IP -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

**Descrição dos parâmetros:**

- `-h`: especifica o endereço IP da máquina-alvo.
- `-U`: indica o arquivo com os nomes de usuários.
- `-P`: indica o arquivo com as senhas utilizadas nos testes.
- `-M smbnt`: seleciona o módulo de autenticação SMB NT.
- `-t 2`: define a quantidade de tarefas paralelas por host.
- `-T 50`: define o limite de hosts processados em paralelo.

Neste laboratório, foram utilizadas três contas de usuário e quatro possibilidades de senha, totalizando **12 combinações de autenticação**.

A configuração de paralelismo foi mantida reduzida para limitar a intensidade das requisições e permitir a observação do comportamento do serviço durante os testes.

**Observação técnica:** os parâmetros `-t` e `-T` controlam tarefas e hosts em paralelo, respectivamente. Eles não configuram diretamente um intervalo de cinco segundos entre tentativas. Caso seja necessário reproduzir esse intervalo, deve-se utilizar um mecanismo de temporização compatível com a versão do Medusa e com o módulo empregado.

## 4. Considerações Finais

A realização deste laboratório permitiu compreender, na prática, o funcionamento dos ataques de força bruta e a utilização da ferramenta Medusa para avaliar mecanismos de autenticação em diferentes serviços de rede.

Os testes realizados nos serviços FTP, HTTP e SMB demonstraram como a automação de tentativas de autenticação, associada à utilização de listas de usuários e senhas, pode ser empregada para identificar possíveis fragilidades nos mecanismos de controle de acesso.

A utilização da ferramenta Enum4linux também evidenciou a importância da etapa de reconhecimento e enumeração durante um teste de segurança, uma vez que informações disponibilizadas pelos serviços de rede podem auxiliar na identificação de usuários e na avaliação da exposição de determinados recursos.

Do ponto de vista da segurança da informação, o exercício reforça a necessidade de adoção de boas práticas, como:

- Utilização de senhas fortes, complexas e exclusivas.
- Bloqueio ou limitação de tentativas consecutivas de autenticação.
- Implementação de mecanismos de proteção contra ataques automatizados.
- Monitoramento e registro de tentativas de autenticação malsucedidas.
- Restrição de acesso aos serviços de rede conforme a necessidade operacional.
- Desativação de serviços desnecessários e aplicação de atualizações de segurança.
- Utilização de autenticação multifator (MFA), sempre que disponível.

Conclui-se que a utilização de ferramentas como Medusa e Enum4linux, em ambientes controlados e autorizados, constitui uma importante prática de aprendizado em Segurança da Informação, permitindo compreender técnicas utilizadas em avaliações de segurança ofensiva e identificar medidas necessárias para fortalecer os mecanismos de autenticação e proteção de sistemas computacionais.


