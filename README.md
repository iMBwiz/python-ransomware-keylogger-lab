# Ransomware e keylogger em Python | Projeto da DIO



Neste projeto, coloquei em prática os conhecimentos adquiridos durante as aulas de Cibersegurança da DIO, utilizando Python para entender o funcionamento de dois tipos de malware: Ransomware e Keylogger.



Na primeira etapa, trabalhei com a criptografia de arquivos, desde a geração de uma chave criptográfica até a recuperação dos arquivos utilizando essa mesma chave para descriptografá-los.



Na segunda etapa, desenvolvi um Keylogger capaz de executar em segundo plano, registrando as teclas pressionadas pelo usuário e armazenando essas informações em um arquivo de texto. Posteriormente, desenvolvi uma versão que realiza o envio automático dos dados capturados para um endereço de e-mail em intervalos de 60 segundos.



Além da parte prática, também aprendi sobre os riscos desses ataques, formas de prevenção, detecção de comportamentos suspeitos e a importância da conscientização dos usuários.



Todo o projeto foi desenvolvido para fins educacionais, com o objetivo de compreender o funcionamento dessas ameaças e como se proteger delas.



## Como organizei o código

|Arquivo|O que foi praticado|
|-|-|
|`ransoware.py`|Criptografar e separar as tarefas em funções e organizar as chamadas dentro de `main()`.|
|`descriptografar.py`|Recuperar os arquivos de teste usando a chave que tinha guardado.|
|`keylogger.pyw`|Keylogger executado em segundo plano e usar `try/except` e condições pra diferenciar letras de teclas especiais.|
|`keylogger\_email.py`|Pegar o conteúdo registrado com keylogger e enviar para um email de destino em um determinado intervalo de tempo e tratamento de erros|

### Geração e leitura da chave · `ransoware.py`

```python
from cryptography.fernet import Fernet
import os

#1. Gerar uma chave de criptografia e salvar
def gerar\_chave():
    chave = Fernet.generate\_key()
    with open("chave.key", "wb") as chave\_file:
        chave\_file.write(chave)

#2. Carregar a chave salva
def carregar\_chave():
    return open("chave.key", "rb").read()
```

### Configurações da conta de teste · `keylogger\_email.py`

```python
#CONFIGURAÇÕES DE E-MAIL
EMAIL\_ORIGEM = "(e-mail de origem)"
EMAIL\_DESTINO= "(e-mail de destino)"
SENHA\_EMAIL = "(senha de app gerada pelo Google)"
```

Os dois blocos acima fazem parte dos arquivos da aula. O primeiro inclui as duas funções completas e o segundo mostra a configuração com os dados da conta ocultos. Deixei as rotinas de ransomware, captura de teclas e envio dos registros fora do código publicado.



### Como dividi as tarefas em funções



No primeiro script, usei `main()` pra reunir as chamadas das outras funções. Assim, quando tive dúvida sobre a chave, consegui olhar só a parte que cuidava dela.



|Função|O que ela fazia no teste|
|-|-|
|`gerar\_chave()`|Criava a chave e salvava em `chave.key`.|
|`carregar\_chave()`|Lia a chave salva e devolvia o conteúdo com `return`.|
|`encontrar\_arquivos(diretorio)`|Montava uma lista com os caminhos dos arquivos do teste.|
|`criptografar\_arquivo(arquivo, chave)`|Recebia um arquivo e a chave para a simulação.|
|`criar\_mensagem\_resgate()`|Criava o aviso que apareceu na pasta do projeto.|

Uma diferença pequena no código fez bastante sentido pra mim depois do teste. O `wb` abre o arquivo pra escrita em modo binário e substitui o conteúdo se o arquivo já existir. Já o `rb` abre pra leitura. Se eu chamasse `gerar\_chave()` de novo, poderia perder a chave que precisava pra recuperar os arquivos.



## O que aconteceu nos testes



### 1\. Simulação de ransomware

Comecei com dois arquivos de teste na pasta `test\_files`. Usei o Fernet, da biblioteca `cryptography`, para criptografar o conteúdo deles. Durante o teste, o programa gerou uma chave e criou o arquivo `LEIA ISSO.txt` com uma mensagem simulando um pedido de resgate.

Depois de executar o teste, fui abrir os arquivos pelo Explorador do Windows no Bloco de Notas e apareceu uma sequência de letras, números e símbolos, então a criptografia foi realizada com sucesso.



### 2\. Recuperação dos arquivos



Depois, usei a mesma chave para descriptografar os arquivos e consegui ler o conteúdo original de novo. Nesse teste eu tinha a chave em mãos. Fiquei pensando no que faria se fossem arquivos importantes e eu não tivesse essa chave. Foi a parte da aula que mais me fez entender a importância de ter um backup separado e testar se consigo restaurá-lo.



### 3\. Registro das teclas



Um keylogger é um programa que registra as teclas que a pessoa pressiona. Nessa parte da aula, usei a biblioteca `pynput` e fiz o teste com o programa rodando em segundo plano.

Digitei alguns textos em um documento e depois no navegador. Quando abri o `log.txt`, o que eu tinha digitado nos dois lugares aparecia em sequência. Até as vezes que apertei Esc ficaram marcadas como `\[ESC]` conforme a regra que coloquei na linha código.



#### O que mudou de uma tecla pra outra



No código da aula, a função `on\_press` tinha um `try` e um `except AttributeError`. Eu conseguia representar letras e números pelo atributo `char`. Já uma tecla como Esc não tinha esse atributo. Por isso havia uma parte separada pra tratar as teclas especiais.



|Tecla|No arquivo `log.txt`|No e-mail|
|-|-|-|
|Espaço|Espaço em branco|Espaço em branco|
|Enter|Quebra de linha|Quebra de linha|
|Backspace|Espaço em branco|Marca `\[<]`|
|Esc|Marca `\[ESC]`|Sem registro|

### 4\. O que chegou por e-mail



Na última aula, o teste foi configurado para enviar os registros a cada 60 segundos. Usei a mesma conta de teste do Gmail para enviar e receber a mensagem. Também conheci o SMTP, que é um protocolo usado para enviar e-mails.

Um detalhe que me chamou a atenção foi o Backspace. No texto que eu estava escrevendo, a letra sumia quando eu apagava. Já no e-mail, a letra continuava lá e aparecia uma marca indicando que eu tinha apertado a tecla de apagar. Ou seja, dava pra ver até parte do que eu tinha corrigido antes de terminar de escrever.

No arquivo `keylogger\_email.py`, usei duas funções principais. A `on\_press` lidava com as teclas e a `enviar\_email` cuidava da mensagem. Dentro dela, usei `MIMEText` pra montar o texto e `try/except` pra mostrar no terminal se acontecesse algum erro. Conferi o resultado abrindo a mensagem que chegou na caixa de entrada.

Por privacidade, deixei de fora do repositório os registros de digitação, as senhas e a chave usada no teste.



## O que aprendi sobre prevenção



Uma coisa que ficou clara pra mim é que o antivírus sozinho não resolve tudo. Cada cuidado ajuda em uma parte diferente do problema.

* **Antivírus e monitoramento de comportamento.** Além de analisar arquivos, algumas ferramentas observam o que os programas fazem. No exemplo da aula, valeria investigar por que um programa em segundo plano está registrando teclas e enviando mensagens regularmente.
* **Firewall.** Antes eu pensava mais no que entra na rede. Com o teste do e-mail, entendi por que também é importante controlar o que sai. Dependendo das regras, o firewall pode bloquear uma conexão SMTP não autorizada.
* **Engenharia social.** Um e-mail que pede urgência pode levar alguém a abrir um anexo sem conferir a origem. Se eu receber uma cobrança inesperada em PDF, por exemplo, posso confirmar com a empresa por outro canal antes de abrir.
* **Ambiente de testes.** Para analisar um arquivo suspeito ou um código desconhecido, o cuidado começa antes de abrir. O ideal é usar uma máquina virtual ou sandbox isolada, sem acesso à rede da empresa e sem pastas pessoais compartilhadas.

