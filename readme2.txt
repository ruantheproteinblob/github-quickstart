. Preparação do ambiente
O primeiro passo consiste na criação de um ambiente controlado para a realização dos experimentos. Para isso, será criada uma pasta principal chamada malware, que armazenará todos os arquivos utilizados durante a atividade. Dentro dela, será criada uma subpasta chamada textos, contendo arquivos fictícios que representarão informações armazenadas em um computador.

Serão criados dois arquivos de texto: senhas.txt, contendo senhas fictícias enumeradas, e dados_confidenciais.txt, contendo informações pessoais inventadas. Esses arquivos servirão como exemplos para compreender como um ransomware pode afetar documentos armazenados em um sistema.

A estrutura do ambiente ficará organizada da seguinte maneira:
malware/
│
├── textos/
│   ├── senhas.txt
│   └── dados_confidenciais.txt
│
└── ransomware.py


No arquivo senhas.txt, serão inseridos os seguintes dados:
Senha 1: 12345
Senha 2: abc123
Senha 3: senha123
Senha 4: teste2026


No arquivo dados_confidenciais.txt, serão inseridas informações fictícias:
Nome: João da Silva
CPF: 000.000.000-00
Banco: Banco fictício
Conta: 123456


É importante utilizar exclusivamente informações fictícias, evitando a exposição de dados pessoais ou senhas verdadeiras.
2. Importação das bibliotecas
O desenvolvimento do programa começa com a importação das bibliotecas necessárias para seu funcionamento. Nesse caso, será utilizada a biblioteca cryptography, especificamente o módulo Fernet, responsável por realizar operações de criptografia e descriptografia. Também será utilizada a biblioteca os, que permite interagir com o sistema operacional, percorrer diretórios e manipular caminhos de arquivos.

Código:
from cryptography.fernet import Fernetimport os


A biblioteca Fernet utiliza criptografia simétrica, ou seja, a mesma chave criptográfica é utilizada tanto para criptografar quanto para descriptografar os dados. Já a biblioteca os oferece ferramentas para trabalhar com arquivos e diretórios.
3. Geração da chave de criptografia
A próxima etapa consiste na geração de uma chave criptográfica. Para isso, é utilizada a função Fernet.generate_key(), responsável por produzir uma chave aleatória que poderá ser utilizada nas operações de criptografia.

A chave é armazenada em um arquivo chamado chave.key. Para gravá-la, utiliza-se a função open(), com o modo wb, que indica escrita em formato binário. O comando write() realiza a gravação da chave no arquivo.

Código ilustrativo:
chave = Fernet.generate_key()with open("chave.key", "wb") as chave_file:    chave_file.write(chave)


Essa etapa demonstra a importância do gerenciamento de chaves na criptografia. Sem a chave correspondente, a recuperação dos dados criptografados pode se tornar inviável.
4. Carregamento da chave
Depois da geração, é necessário compreender como recuperar uma chave armazenada. Para isso, o Python utiliza a função open() em conjunto com o método read(), que permite acessar o conteúdo de um arquivo.

O modo rb indica que o arquivo será aberto para leitura em formato binário.

Código:
with open("chave.key", "rb") as chave_file:    chave = chave_file.read()


O conteúdo recuperado é armazenado na variável chave, podendo ser utilizado posteriormente em operações criptográficas.
5. Funcionamento da criptografia de arquivos
Essa é uma das etapas centrais do estudo, pois apresenta o mecanismo utilizado por um ransomware para tornar arquivos inacessíveis ao usuário.

Inicialmente, o programa abre um arquivo em modo binário de leitura, utilizando open() com o parâmetro rb. Em seguida, o método read() permite acessar seu conteúdo, armazenando os dados em uma variável.

O objeto Fernet utiliza a chave criptográfica para realizar a transformação dos dados. O resultado é uma sequência de bytes diferente daquela presente no arquivo original.

Exemplo conceitual de criptografia de dados em memória:
f = Fernet(chave)dados = b"Informacoes ficticias para teste"dados_criptografados = f.encrypt(dados)print(dados_criptografados)


Nesse exemplo, os dados são criptografados apenas em memória e apresentados no terminal. Isso permite observar a transformação sem modificar os arquivos originais.
6. Identificação de arquivos e diretórios
Outra característica importante dos ransomwares é a capacidade de localizar arquivos armazenados em diferentes diretórios do sistema.

No Python, a biblioteca os oferece a função os.walk(), que permite percorrer uma pasta e seus respectivos subdiretórios. Essa função retorna informações sobre o diretório atual, suas subpastas e os arquivos encontrados.

O método os.path.join() permite combinar o caminho de um diretório com o nome de um arquivo, formando seu endereço completo.

Exemplo de identificação de arquivos:
import osdiretorio = "malware/textos"for raiz, pastas, arquivos in os.walk(diretorio):    for nome in arquivos:        caminho = os.path.join(raiz, nome)        print(caminho)


Esse exemplo percorre exclusivamente o diretório de testes e apresenta no terminal os caminhos dos arquivos encontrados. Dessa maneira, é possível compreender como programas automatizados identificam documentos armazenados em uma estrutura de pastas.
7. Criação de uma mensagem de resgate
Uma característica comum dos ransomwares é a criação de um arquivo contendo uma mensagem destinada à vítima. Essa mensagem geralmente informa que os arquivos foram comprometidos e apresenta exigências para sua recuperação.

No projeto educacional, essa etapa será representada pela criação de um arquivo de texto informativo, sem exigências financeiras.

Código:
with open("LEIA_ISTO.txt", "w") as arquivo:    arquivo.write("SIMULACAO EDUCACIONAL DE RANSOMWARE\n")    arquivo.write("Este ambiente foi criado para fins de estudo.\n")    arquivo.write("Nenhum arquivo original foi modificado.\n")


O parâmetro w indica que o arquivo será aberto para escrita. Caso ele ainda não exista, será criado automaticamente. O método write() permite inserir as mensagens desejadas.
8. Função principal do programa
Em Python, é comum utilizar uma função chamada main() para organizar a execução de um programa. Ela permite reunir diferentes etapas em um único ponto de entrada, facilitando a organização e a compreensão do código.

No projeto, essa função pode ser utilizada para organizar a geração da chave, a leitura dos arquivos de teste, a demonstração da criptografia em memória e a criação da mensagem informativa.

A estrutura básica de uma função principal é:
def main():    print("Iniciando simulacao educacional de ransomware")    print("Ambiente de testes preparado")    print("Simulacao concluida")if __name__ == "__main__":    main()


A condição if __name__ == "__main__": verifica se o arquivo está sendo executado diretamente. Caso esteja, a função main() será chamada.




---------------------------------------------------------------------

1. Importação das bibliotecas
Código:
from cryptography.fernet import Fernetimport os


São importadas duas bibliotecas utilizadas no programa.

A biblioteca cryptography.fernet disponibiliza o mecanismo Fernet, responsável pelas operações de criptografia e descriptografia. A biblioteca os permite interagir com o sistema operacional, especialmente na localização e manipulação de arquivos e diretórios.

É importante observar que o nome correto da classe é Fernet, com a letra inicial maiúscula.
2. Carregamento da chave
Código:
def carregar_chave():    return open("chave.key", "rb").read()


Essa função é responsável por recuperar a chave criptográfica armazenada anteriormente no arquivo chave.key.

O comando open() abre o arquivo, enquanto o parâmetro rb indica que ele será aberto para leitura em formato binário (read binary).

O método read() realiza a leitura do conteúdo do arquivo, e o comando return devolve o resultado para o restante do programa.

Essa etapa é fundamental porque a descriptografia depende da utilização da mesma chave empregada na criptografia original.
3. Função de descriptografia
Código original corrigido conceitualmente:
def descriptografar_arquivo(arquivo, chave):    f = Fernet(chave)


A função descriptografar_arquivo() recebe dois parâmetros: arquivo, que representa o documento a ser recuperado, e chave, que contém a chave criptográfica.

O comando Fernet(chave) cria um objeto responsável pela operação criptográfica.

No processo de descriptografia, esse objeto utiliza a chave recebida para interpretar os dados anteriormente criptografados.

O método correspondente na biblioteca é decrypt(), e não descrypt().

Em uma demonstração segura, podemos observar essa operação utilizando dados armazenados apenas em memória:
dados = b"Informacoes ficticias"dados_criptografados = f.encrypt(dados)dados_recuperados = f.decrypt(dados_criptografados)print(dados_recuperados)


O resultado será o conteúdo original, demonstrando que a chave correta permite recuperar os dados.
4. Identificação dos arquivos
Código original:
def encontrar_arquivos(diretorio):    lista = []    for raiz, _, arquivos in os.walk(diretorio):        for nome in arquivos:            caminho = os.path.join(raiz, nome)            lista.append(caminho)    return lista


Essa função utiliza a biblioteca os para percorrer um diretório e identificar os arquivos existentes.

A variável lista começa vazia e recebe os caminhos dos arquivos encontrados durante a execução.

O comando os.walk() percorre o diretório informado e seus subdiretórios. Ele retorna três informações: a pasta atual, suas subpastas e os arquivos existentes.

O comando os.path.join() combina o caminho do diretório com o nome do arquivo, formando seu endereço completo.

Por fim, lista.append() adiciona o caminho encontrado à lista, enquanto return lista devolve todos os resultados.

Esse mecanismo demonstra como programas podem identificar arquivos armazenados em uma estrutura de diretórios.
5. Função principal (main)
Código original:
def main():    chave = carregar_chave()    arquivos = encontrar_arquivos("test_files")    for arquivo in arquivos:        print("Arquivo identificado:", arquivo)    print("Arquivos identificados para restauracao")


A função main() organiza as principais etapas do programa.

Primeiramente, chama carregar_chave() para recuperar a chave criptográfica. Em seguida, utiliza encontrar_arquivos() para identificar os documentos existentes no diretório indicado.

O comando for percorre os elementos da lista, permitindo trabalhar individualmente com cada caminho encontrado.

Nesse exemplo educacional, os arquivos são apenas identificados e apresentados no terminal, sem modificações em seus conteúdos.
6. Execução do programa
Código:
if __name__ == "__main__":    main()


Essa condição verifica se o arquivo Python está sendo executado diretamente.

A variável especial __name__ recebe o valor "__main__" quando o script é executado como programa principal.

Quando essa condição é verdadeira, a função main() é chamada, iniciando a execução organizada do código.
-----------------------------------------------------

1. Preparação do ambiente
A primeira etapa consiste na criação de uma nova pasta chamada keylogger, que será utilizada para armazenar os arquivos do projeto. Essa pasta deverá ser aberta no Visual Studio Code (VS Code), ambiente de desenvolvimento utilizado para escrever e executar o código Python.

Após criar a pasta, será necessário instalar a biblioteca pynput, responsável por disponibilizar ferramentas para interação com dispositivos de entrada, como teclado e mouse.

O comando utilizado no terminal é:
pip install pynput


A biblioteca pynput permite trabalhar com eventos de teclado, identificando ações como pressionar e soltar teclas. Ela é utilizada em diferentes aplicações, inclusive ferramentas de acessibilidade e automação.
2. Criação e execução do arquivo Python
Dentro da pasta do projeto, será criado um arquivo chamado keylogger.py. Esse arquivo armazenará o código desenvolvido durante a atividade.

Para executar o programa pelo terminal do VS Code, utiliza-se o comando:
python .\keylogger.py


Esse comando solicita ao interpretador Python que execute o arquivo indicado. Caso não existam erros de sintaxe ou problemas com as bibliotecas, o programa será iniciado.
3. Alteração da extensão do arquivo
Uma das etapas apresentadas na aula consiste em alterar a extensão do arquivo de .py para .pyw.

No Windows, essa alteração pode ser realizada pelo comando:
ren .\keylogger.py .\keylogger.pyw


A extensão .pyw permite executar scripts Python sem abrir a janela do terminal associada ao programa, diferentemente do comportamento habitual dos arquivos .py.

Posteriormente, o arquivo pode ser iniciado com:
python .\keylogger.pyw


Nesse caso, nada aparecerá no terminal, pois o formato .pyw foi desenvolvido justamente para executar aplicações Python sem a janela de console.

É importante destacar que a ausência de uma janela não significa que o programa não esteja sendo executado. Essa característica também pode ser utilizada indevidamente para esconder atividades maliciosas, por isso deve ser compreendida no contexto da segurança da informação.
4. Importação da biblioteca
O código apresentado começa com:
from pynput import keyboard


Essa linha importa o módulo keyboard da biblioteca pynput.

Ele disponibiliza ferramentas para trabalhar com eventos relacionados ao teclado, permitindo identificar diferentes tipos de teclas e interações.

É importante corrigir um erro presente no código original: o nome correto da biblioteca é pynput, e não pyinput.
5. Definição das teclas ignoradas
O código apresenta uma estrutura chamada IGNORAR, que utiliza um conjunto (set) para armazenar teclas que não devem ser consideradas no registro de eventos.

Entre os exemplos apresentados estão Shift, Ctrl, Alt, Caps Lock e teclas do sistema.

Esse trecho demonstra a utilização de conjuntos em Python, uma estrutura de dados que permite armazenar elementos sem repetições.

Também permite compreender que nem todas as teclas são representadas da mesma maneira: algumas possuem caracteres associados, enquanto outras são identificadas como teclas especiais.

Não vou implementar a captura contínua da digitação real nem o armazenamento de tudo o que outra pessoa digita, mas podemos estudar a identificação desses eventos por meio de exemplos simulados.
6. Função de tratamento de eventos
No código original, a função on_press(key) é responsável por receber um evento sempre que uma tecla é pressionada.

Em Python, uma função é definida utilizando a palavra-chave def. Nesse caso, ela recebe o parâmetro key, que representa a tecla associada ao evento.

A biblioteca pynput utiliza funções de callback, ou seja, funções que são chamadas automaticamente quando determinado evento acontece.

O conceito pode ser demonstrado sem capturar a digitação real:
def on_press_simulado(key):    print("Evento de teclado recebido:", key)on_press_simulado("A")on_press_simulado("ENTER")on_press_simulado("SPACE")


Nesse exemplo, os eventos são fornecidos manualmente pelo próprio programa. Assim, é possível compreender como funções recebem informações e processam diferentes tipos de entrada.
7. Tratamento de exceções
O código original também utiliza try e except.

Essas estruturas são responsáveis pelo tratamento de exceções, permitindo que o programa lide com situações inesperadas sem necessariamente interromper toda a execução.

O exemplo conceitual abaixo demonstra seu funcionamento:
try:    numero = int("abc")except ValueError:    print("O valor informado não pode ser convertido em inteiro.")


Nesse caso, o Python tenta converter o texto em número inteiro. Como a conversão não é possível, ocorre uma exceção do tipo ValueError, que é tratada pelo bloco except.

No projeto original, o tratamento de exceções aparece porque teclas comuns e teclas especiais possuem representações diferentes.
8. Diferença entre teclas comuns e especiais
Uma característica importante do código é a distinção entre teclas que representam caracteres e teclas que possuem funções específicas.

As teclas comuns, como letras e números, podem ser representadas por caracteres. Já teclas como Enter, Shift, Ctrl e Backspace são identificadas por referências específicas da biblioteca.

Essa distinção é importante para compreender o funcionamento dos eventos de teclado e a maneira como bibliotecas de automação representam diferentes entradas.
9. Listener e monitoramento de eventos
No código original, aparece a seguinte estrutura:
with keyboard.Listener(on_press=on_press) as listener:    listener.join()


O Listener é um recurso da biblioteca pynput responsável por acompanhar eventos do teclado.

O parâmetro on_press indica qual função será chamada quando uma tecla for pressionada.

Já o método join() mantém o processo aguardando a execução do listener, evitando que o programa termine imediatamente.

Esse mecanismo é conhecido como escuta de eventos (event listening), sendo utilizado em diferentes aplicações de automação e interação com dispositivos.

----------------------------------------

1. Preparação da conta de e-mail
A última etapa apresentada na aula aborda o envio de informações por e-mail utilizando Python. No contexto do projeto, essa etapa demonstra como programas podem utilizar serviços de e-mail para transmitir informações pela internet.

Para compreender o funcionamento desse mecanismo, a aula apresenta a criação de uma conta de e-mail de testes, que será utilizada para estudar o protocolo SMTP (Simple Mail Transfer Protocol).

O SMTP é um protocolo de comunicação utilizado para o envio de mensagens eletrônicas entre servidores de e-mail.

A atividade também apresenta a autenticação em duas etapas e as chamadas senhas de aplicativo do Google. Essas senhas são códigos específicos que permitem autenticar determinados programas em serviços de e-mail, sem utilizar diretamente a senha principal da conta.
2. Verificação em duas etapas e senha de aplicativo
A verificação em duas etapas adiciona uma camada extra de segurança à conta Google. Além da senha convencional, o usuário precisa confirmar sua identidade por outro método de autenticação.

Após ativar esse recurso, determinadas contas podem disponibilizar a criação de senhas de aplicativo.

Essas senhas são utilizadas para autenticar programas compatíveis com determinados serviços, como aplicações que realizam conexões SMTP.

É importante destacar que uma senha de aplicativo deve ser tratada como uma credencial sensível. Ela não deve ser compartilhada, publicada no GitHub ou inserida diretamente em códigos que serão disponibilizados publicamente.
3. Instalação das bibliotecas
O código apresentado utiliza bibliotecas responsáveis pela comunicação com o servidor de e-mail, manipulação de mensagens e execução de tarefas em intervalos de tempo.

As bibliotecas são:
- smtplib: biblioteca nativa do Python utilizada para estabelecer conexões SMTP.
- email.mime.text: permite construir mensagens de e-mail em formato textual.
- threading: disponibiliza recursos para execução de tarefas em paralelo.
- pynput: biblioteca utilizada na etapa anterior para interação com eventos do teclado.
No material da aula aparece o seguinte comando:
pip install secure-smtplib


Entretanto, é importante saber que smtplib já faz parte da biblioteca padrão do Python. Portanto, não é necessário instalar secure-smtplib para utilizar o módulo smtplib.
4. Importação das bibliotecas
O código apresenta a seguinte estrutura de importação:
import smtplibfrom email.mime.text import MIMETextfrom threading import Timer


A primeira linha importa a biblioteca responsável pela comunicação SMTP.

A segunda importa MIMEText, utilizado para criar mensagens de e-mail contendo texto.

A terceira importa Timer, recurso que permite programar a execução de determinada função após um intervalo de tempo.

Essas ferramentas demonstram como Python pode integrar diferentes funcionalidades em uma aplicação.
5. Configuração dos dados do e-mail
O código original apresenta três variáveis:
EMAIL_ORIGEM = "conta_teste@gmail.com"EMAIL_DESTINO = "destinatario_teste@gmail.com"SENHA_EMAIL = "SENHA_DE_APLICATIVO"


A variável EMAIL_ORIGEM representa o endereço utilizado para enviar a mensagem.

A variável EMAIL_DESTINO representa o endereço que receberia a mensagem.

Já SENHA_EMAIL representa a credencial utilizada para autenticação no serviço de e-mail.

Em aplicações legítimas, essas informações devem ser armazenadas em variáveis de ambiente ou em um sistema seguro de gerenciamento de credenciais, evitando sua exposição no código-fonte.
6. Funcionamento do protocolo SMTP
O trecho original utiliza o seguinte servidor:
smtplib.SMTP("smtp.gmail.com", 587)


O endereço smtp.gmail.com identifica o servidor SMTP do Gmail.

A porta 587 é tradicionalmente utilizada para conexões SMTP com STARTTLS.

O comando starttls() inicia a proteção da comunicação por meio de criptografia TLS, enquanto login() realiza a autenticação do usuário.

Esses mecanismos são importantes para proteger as credenciais e o conteúdo transmitido durante a comunicação.

Não vou montar a integração que envia automaticamente os registros de um keylogger para um destinatário, pois isso transformaria a captura de teclas em um mecanismo de coleta e exfiltração de informações. Podemos, entretanto, estudar o envio de mensagens de teste sem utilizar dados capturados.
7. Compreendendo a estrutura de envio de mensagens
O objeto MIMEText é utilizado para representar o conteúdo textual de um e-mail.

Exemplo de criação de uma mensagem fictícia:
from email.mime.text import MIMETextmsg = MIMEText("Esta é uma mensagem de teste educacional.")msg["Subject"] = "Teste de comunicacao SMTP"msg["From"] = "remetente@exemplo.com"msg["To"] = "destinatario@exemplo.com"


Nesse exemplo, o conteúdo da mensagem é definido e seus principais campos são preenchidos.

O campo Subject representa o assunto, enquanto From e To identificam o remetente e o destinatário.
8. Envio periódico de informações e utilização do Timer
O código original utiliza a biblioteca threading para programar o envio periódico de mensagens.

O recurso Timer permite executar uma função após determinado intervalo de tempo.

Sua estrutura conceitual pode ser observada no exemplo:
from threading import Timerdef tarefa():    print("Tarefa executada.")Timer(60, tarefa).start()


Nesse caso, a função tarefa() será executada após 60 segundos.

O método start() inicia a contagem do intervalo programado.

Esse mecanismo pode ser utilizado em aplicações legítimas para executar verificações periódicas, atualizar informações ou realizar tarefas automatizadas.
9. Tratamento de exceções
O código original também apresenta a estrutura try e except, utilizada para tratar erros durante a comunicação com o servidor.

No Python, essa estrutura permite que o programa lide com situações inesperadas, como falhas de conexão, problemas de autenticação ou indisponibilidade do servidor.

Exemplo:
try:    numero = int("texto")except ValueError as e:    print("Erro identificado:", e)


Nesse exemplo, o programa tenta converter um texto em número inteiro. Como a operação não é possível, ocorre uma exceção, que é capturada pelo bloco except.

-------------------------

A prevenção contra malwares, como ransomwares e keyloggers, depende da adoção de medidas de segurança que protejam tanto os sistemas quanto as informações dos usuários. O uso de antivírus atualizado auxilia na identificação e remoção de programas maliciosos, enquanto o firewall controla as conexões de rede, dificultando comunicações não autorizadas. Outra medida importante é o sandboxing, que permite executar programas suspeitos em ambientes isolados, reduzindo os riscos de danos ao sistema principal. Além disso, a conscientização dos usuários é fundamental para evitar ameaças, especialmente por meio do reconhecimento de e-mails suspeitos, links maliciosos e downloads de fontes desconhecidas. Por fim, a realização de backups periódicos e a atualização dos sistemas complementam essas estratégias, contribuindo para a proteção e recuperação dos dados diante de possíveis ataques.

