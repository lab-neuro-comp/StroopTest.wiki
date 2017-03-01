![icon](https://raw.githubusercontent.com/wiki/lab-neuro-comp/StroopTest/img/iconStroopTest.png)StroopTest

Esta aplicação propõe a apresentação de elementos em sequência com tempos de exposição e intervalos programados. De acordo com o paradigma do Stroop, o elementos apresentados carregam algum conflito semântico, como o clássico palavras de cores coloridas (amarelo). O StroopTest disponibiliza diferentes categorias de estímulos - palavra, imagem, áudio - que podem ser combinadas individualmente ou em par promovendo o efeito Stroop em diversas e  próprias versões.
#Índice


[1. Apresentação](https://github.com/lab-neuro-comp/StroopTest/wiki/Ajuda-StroopTest#1-apresenta%C3%A7%C3%A3o)

[2. Menu](https://github.com/lab-neuro-comp/StroopTest/wiki/Ajuda-StroopTest/#2-menu)

# 1. Apresentação
O StroopTest++ consiste de três procedimentos básicos:
Definição do Teste
Execução do Teste
Reprodução do resultado do teste

Estes procedimentos estão orientados na aplicação da seguinte maneira:


![procedure](https://raw.githubusercontent.com/wiki/lab-neuro-comp/StroopTest/img/procedure.png)



# 2. Menu
A aplicação está organizada com base em menus de navegação:
## Menu Arquivo 
![archive_menu](https://github.com/lab-neuro-comp/StroopTest/blob/master/StroopTest/Resources/help_images/archive_menu.png?raw=true)


Compreende as funcionalidades destinadas à criação de novas listas de elementos e de novos programas, definição dos itens para execução - programa e participante - e execução do teste;
## Menu Editar
![edit_menu](https://github.com/lab-neuro-comp/StroopTest/blob/master/StroopTest/Resources/help_images/edit_menu.png?raw=true)


Compreende as funcionalidades para modificação de listas e programas e, também,  exclusão de listas e programas que estão armazenados no computador;
## Menu Exibir
![show_menu](https://github.com/lab-neuro-comp/StroopTest/blob/master/StroopTest/Resources/help_images/show_menu.png?raw=true)


Compreende o mecanismo de apresentação dos dados gravados durante a execução: lista com a sequencia de eventos e áudio das respostas.

Além de uma barra de ferramentas com itens de rápido acesso:
Iniciar Teste, para iniciar a execução do programa definido;
Programa, para definir a teste a ser executado;
Participante, para definir o usuário do teste


## Novo/Editar Listas de Palavras e Cores
Permite criar e modificar a lista de palavras e a lista de cores para serem utilizadas na definição do programa.
Nome da Lista
Define o nome da lista que será escolhida na definição do programa. É recomendável que o  nome da lista caracterize o conjunto de elementos escolhido e a etapa que compreende, por exemplo, “Victoria1”. A ordem em que os elementos são informados será mantida na respectiva lista.
Lista de Palavras
Indica que será criada a lista de palavras. As palavras devem ser informadas uma a uma no campo abaixo.
Lista de Cores
Indica que será criada a lista de cores. As cores devem ser escolhidas uma a uma pelo botão “cores” abaixo.
Utilizar o botão “+” para incluir o elemento na lista e o “-” para retirá-lo, selecionando-o na lista.


## Novo/Editar Imagens
Permite criar e modificar a lista de imagens para ser utilizada na definição do programa.
Nome da Lista
Define o nome da lista que será escolhida na definição do programa. É recomendável que o  nome da lista caracterize o conjunto de elementos escolhido e a etapa que compreende, por exemplo, “Victoria1”. A ordem em que os elementos são informados será mantida na respectiva lista.
Imagens
Seleciona a pasta que contém as imagens a serem colocadas na lista pelo botão “Abrir”.
Apagar Item
Exclui da lista a imagem selecionada com o botão “Apagar”.
Mover Item
Reposiciona a imagem selecionada na lista com os botões “Acima” e “Abaixo”.
Na lista são apresentados o Nome do Arquivo escolhido, a Imagem e a Localização.


## Novo/Editar Lista de Áudios
Permite criar e modificar a lista de imagens para ser utilizada na definição do programa.
Nome da Lista
Define o nome da lista que será escolhida na definição do programa. É recomendável que o  nome da lista caracterize o conjunto de elementos escolhido e a etapa que compreende, por exemplo, “Victoria1”. A ordem em que os elementos são informados será mantida na respectiva lista.
Diretório
Seleciona a pasta que contém os arquivos de áudio a serem colocados na lista pelo botão “Abrir”.
Apagar Item
Exclui da lista o arquivo de áudio selecionado com o botão “Apagar”.
Mover Item
Reposiciona o arquivo de áudio selecionado na lista com os botões “Acima” e “Abaixo”.
Reproduzir Áudio
Representa o arquivo de áudio selecionado utilizando os dispositivos de som ativos do computador.
Na lista são apresentados o Nome do Arquivo escolhido e a Localização.


## Novo / Editar Programa
Permite criar e modificar um esquema de apresentação de estímulos, que mantém a sequência de elementos a ser utilizada como teste com as definições de tempo, número de tentativas, cores etc. 

Nome do Programa
Define o nome do esquema de apresentação de estímulos. O nome do programa deve caracterizar o paradigma escolhido e a etapa que compreende, por exemplo, “Victoria1”.

Exposição
Refere-se a todos os detalhes dos estímulos que serão utilizados no teste em criação/edição
	Tipo do estímulo
	Define a categoria dos estímulos definidos para o programa: Palavra, Palavra com áudio, Imagem, Imagem com Palavra, Imagem com áudio.
Palavra 
Para exposição de palavras coloridas. Exige a informação da lista de palavras e cores, construídas previamente (ver Novo/Editar Listas).
Palavra com Áudio
Para exposição de palavras coloridas com reprodução de áudio. Exige a informação da lista de palavras, lista de cores e lista de áudio, construídas previamente (ver Novo/Editar Listas).
Imagem
Para exposição de imagens. Exige a informação da lista de imagens construídas previamente (ver Novo/Editar Listas).
Par de Imagens
Para exposição de um par de imagens. Exige a informação da lista de imagens com número par de itens, construídas previamente (ver Novo/Editar Listas).
Imagem com Áudio 
Para exposição de imagens com reprodução de áudio. Exige a informação da lista de imagens e lista de áudio, construídas previamente (ver Novo/Editar Listas).
Palavra e Imagem
Para exposição de estímulos sequenciados, ou seja, uma tentativa equivale à sequência palavra-imagem. Exige a informação da lista de imagens e lista de palavras, construídas previamente (ver Novo/Editar Listas).
Imagem e Palavra
Para exposição de estímulos sequenciados, ou seja, uma tentativa equivale à sequência imagem-palavra. Exige a informação da lista de imagens e lista de palavras, construídas previamente (ver Novo/Editar Listas).
	Quando o número de itens nas listas é menor que o número de tentativas, será utilizada a quantidade de itens das listas repetindo os itens o necessário para atingir o número de tentativas. Da mesma forma, quando o número de itens nas listas é maior que o número de tentativas, será utilizada a quantidade de itens das listas correspondente ao número de tentativas. 
	Número de Tentativas
Define o número de vezes em que os estímulos serão expostos.
Ordem Aleatória
	Indica se a exposição dos estímulos será feita de forma aleatória em relação a ordem da lista. 
	Tamanho da palavra
	Indica o tamanho da fonte do texto, para exposição do tipo Palavra, Palavra com áudio, Imagem e palavra. O tamanho padrão é 160.
Cor da palavra
Indica a cor da palavra, para exposição do tipo Palavra e Imagem / Imagem e Palavra. A cor padrão é preta.
	Expandir Imagem
 	Define a expansão da imagem no limite proporcional à tela. Não pode ocorrer simultaneamente à apresentação de legenda.
Girar Imagem
	Define a rotação da imagem no ângulo e sentido indicados na lista.

Listas
Refere-se às listas de estímulos que deverão ser informadas para exposição. Devem ser previamente criadas (ver Novo/Editar Listas). 
	Palavras
	Carrega a lista de palavras que serão apresentadas para os tipos Palavra e Palavra com Áudio. A exposição não aleatória seguirá a ordem das palavras na lista.
	Cores
Carrega a lista de cores das palavras que serão apresentadas para os tipos Palavra e Palavra com Áudio. A exposição não aleatória seguirá a ordem das cores na lista.
	Imagens
	Carrega a lista de imagens que serão apresentadas para os tipos Imagem, Imagem com Áudio e Imagem e Palavra. A exposição não aleatória seguirá a ordem das imagens na lista.
Áudios
Carrega a lista de áudios que serão reproduzidos no teste para os tipos Palavra com Áudio e Imagem com Áudio. A exposição não aleatória seguirá a ordem dos áudios na lista.

Tempo
Refere-se aos tempos programados para os estímulos durante o teste.
	Exposição (ms)
	Define a duração em milissegundos da exposição do estímulo escolhido, palavra ou imagem.
	Intervalo (ms)
	Define o tempo em milissegundos entre as tentativas.
Tempo Intervalo Variável
 Indica que o intervalo terá a duração variada aleatoriamente a partir de 400ms até o tempo de intervalo informado.
Atraso
Define o tempo  em milissegundos entre os estímulos pareados para os tipos palavra e imagem / imagem e palavra. Se não informado, será usado o tempo de intervalo.
Legenda
Refere-se à colocação de uma inscrição em diferentes posições para a imagem ou palavra.
Ativar
	Indica se a exposição imagem terá legenda. Ao ativar, deve ser selecionada a lista de palavras a serem apresentadas como legenda (ver Novo/Editar Listas). 
	Posição
	Indica o local que será colocada a legenda em relação ao estímulo:←, à esquerda (imagens); ↑, acima (palavras e imagens); →, à direita (imagens); ↓, abaixo (palavras e imagens); ・, ao centro (imagens); Aleatória, variar a posição, de acordo com o tipo do estímulo.
	Cor
	Indica a cor da legenda. Será utilizada a cor preta, se não informado.

Ponto de Fixação
Refere-se ao indicador visual para atrair a atenção para o centro da tela, que será apresentado durante o intervalo.
	Tipo
	Indica a forma do ponto de fixação: + ou ・.
	Cor do Ponto
	Indica a cor do ponto de fixação.

Outros
Refere-se a detalhes adicionais não relacionados aos estímulos.
	Capturar Áudio durante Execução
	Indica que as respostas do sujeito serão gravadas automaticamente durante a execução. Será gerado um arquivo de áudio na pasta de dados. Exige o arquivo NAudio.dll esteja na mesma pasta do teste. O padrão é selecionado. 
Cor de Fundo
	Define a cor tela por trás do estímulo durante a apresentação. O padrão é tela cinza.
Instruções 
Descreve as orientações para o participante sobre a execução do teste. Cada linha informada será apresentada em uma tela durante 4000 ms.



## Definir Programa
Determinar qual o programa, entre todos os que estão gravados no dispositivo em operação, será utilizado na execução do teste. Ao escolher, será feita verificação da existência dos arquivos de lista apenas. 


## Definir Participante
Identificar o participante que irá desempenhar o teste com o programa escolhido. Os dados da execução do participante serão gravados em arquivo nomeado com o programa escolhido e a identificação do participante, caso já tenha ocorrido esta combinação os novos dados serão adicionados ao mesmo arquivo. 

## Excluir Lista
Eliminar do controle da aplicação a lista de elementos escolhida. O arquivo será movido para uma pasta de backup.

## Excluir Programa
Eliminar do controle da aplicação o programa escolhido. O arquivo será movido para uma pasta de backup.

## Excluir Dados
Eliminar do controle da aplicação os dados do participante escolhido. O arquivo será movido para uma pasta de backup.

## Iniciar Teste
A execução do teste ocorre com base no programa definido que contém a indicação das listas dos estímulos informadas na configuração.
As respostas verbais do participante podem ser gravadas em arquivos de áudio formato WAV, desde tenha sido indicado na configuração do programa (opção: Capturar Áudio durante Execução). O registro da execução do teste é armazenado em arquivo formato texto identificados pelo programa executado e nome do participante informado. Os arquivos são incrementados quando há coincidência do par programa_participante.

## Exibir Dados

Exibe os dados de execução do teste.
Arquivo de Dados
Escolha do arquivo gerado na execução do teste. Os arquivos de dados contém o nome do programa executado e o nome definido para o usuário.
Reproduzir o áudio
Opção para transmitir o áudio gravado durante a execução do teste, se o programa utilizado tinha esta opção.
Exportar como .csv
Opção para exportar os dados em arquivo formato texto delimitado em local a ser informado.

## Instruções para o teste


O participante deve ser orientado para execução de forma clara e uniforme entre os experimentares e o grupo de participantes.

Para o Stroop clássico as instruções básicas praticadas são :
“Nesta tarefa você deve falar o nome da cor em que as palavras estão pintadas.”
ou 
“Nesta tarefa você deve ler a palavra apresentada na tela.” 

Estas instruções estão no menu Ajuda e podem ser editadas no arquivo editableInstructions.txt na pasta StroopTestFiles especificamente na sua instalação.


## Informações Técnicas


Toda a configuração de programas e listas criadas são armazenadas em arquivos formato texto, que não devem ser acessados diretamente, apenas via aplicação.

Para gravação do arquivo de áudio é necessário que o arquivo de biblioteca NAudio.dll esteja na pasta da aplicação.

Esta aplicação foi desenvolvida utilizando a linguagem C# na plataforma IDE Visual Studio, compatível com sistema operacional Windows Vista ou superior.

Utilize o link https://github.com/lab-neuro-comp/StroopTest para baixar o arquivo executável, StroopTest.exe, para instalação ou atualização.

Para instalação, o arquivo executável deve ser colocado em uma pasta exclusiva para aplicação onde serão organizadas as pastas de operação após a primeira execução do teste conforme descrito a seguir:
- Stroop (pasta criada pelo usuário para uso exclusivo da aplicação)
	- StroopTestFiles (arquivos gerados pela aplicação para execução do teste)
		-lst (listas de estímulos)
		-prg (programas definidos)
	- data (dados de execução do teste e arquivos de áudio de respostas do participante)
- backup (arquivos escolhidos)

Para atualização, o novo arquivo executável deve ser colocado na mesma  pasta em que está localizada a versão corrente, substituindo o arquivo de mesmo nome.