Dia 1 · Semana 1 — Hardware, software e a sua primeira desculpa morta
Semana 1 · Dia 1 de 63

Parabéns: você abriu o e-mail. Já fez mais do que a maioria, que assina curso gratuito só para sentir que fez alguma coisa e depois volta para o feed. Não estraga isso no primeiro dia, pelo amor de Deus.

Eu explico (25 min)
Eu sou o Edgar, e vou te explicar isto como eu explicaria para alguém sentado do meu lado: sem romantismo, sem frase motivacional e sem fingir que computador é magia. Computador é uma máquina burra executando instrução. Burra mesmo. Rápida, obediente e completamente incapaz de adivinhar o que você quis dizer. Guarda isso, porque metade da sua frustração futura vai nascer de você esperar inteligência de uma caixa que só faz o que mandam.

Hardware é tudo que você consegue chutar. Processador, memória, disco, tela, teclado, placa de rede. Se caiu no chão e fez barulho, é hardware. O processador, a CPU, é quem executa as instruções: somar, comparar, mover dado de um lugar para outro. Ele não “pensa”. Ele executa bilhões de operações simples por segundo e, de tão rápido, você tem a ilusão de que ele entendeu alguma coisa. Não entendeu. Nunca entendeu.

Software é a instrução. É o programa: o navegador, o editor de texto, o sistema operacional, o joguinho que você jura que só abre “rapidinho”. Software não tem peso, não dá para chutar, e é ele que manda o hardware fazer alguma coisa útil. Hardware sem software é um peso de papel caro. Software sem hardware é uma ideia bonita que não roda em lugar nenhum. Os dois só servem juntos, igual você e a disciplina que você diz que vai ter “a partir de segunda”.

Dentro do software tem camadas, e eu quero que você enxergue isso desde já. Embaixo, colado no hardware, fica o sistema operacional — amanhã eu falo dele. Em cima dele rodam os aplicativos que você usa. Quando você clica num ícone e o programa abre, uma fila inteira de software trabalhou para você não precisar saber o que é um registrador. Agradeça e siga.

Um exemplo concreto, porque conceito sem exemplo é conversa de guru. Você digita uma letra no teclado: isso é hardware gerando um sinal. O sistema operacional recebe esse sinal e entrega para o programa aberto: isso é software. O programa decide desenhar a letra na tela e manda a placa de vídeo, hardware de novo, pintar os pixels. Tudo que você faz no computador é essa dança: hardware sente e executa, software decide e coordena.

E por que eu começo por aqui, e não te jogando direto no Python? Porque eu já vi esse filme: a pessoa decora comando, não entende a máquina, e no primeiro erro trava igual cervo na frente do farol. Você vai aprender a base primeiro. Chato? Um pouco. Necessário? Absolutamente. Quem pula fundamento constrói casa em areia e depois culpa a praia.

Então fixa: hardware é o corpo, software é a ordem. A máquina não adivinha, não tem boa vontade e não está de implicância com você. Ela faz exatamente o que mandaram. Quando algo der errado — e vai dar —, a culpa quase sempre é da instrução. Ou seja: nossa. Acostuma.

Exercícios!
----------------------------------------------- Agora você faz (25 min) ----------------------------------------
Sem consultar nada, escreva com suas palavras a diferença entre hardware e software. Três linhas no máximo. Se você precisou de dez, você não entendeu, só enrolou:
    Hardware é a parte física do computador, tudo o que podemos tocar, como: o SSD, chip de memória Ram, placa de video, e teclado. Software é o conjunto de instruções, os programas, os sistemas, que dizem ao hardware o que fazer.

Liste 5 hardwares que você usa todo dia e, para cada um, um software que roda nele ou conversa com ele:

    Celular - Android (sistema operacional) e WhatsApp;
    Teclado - o driver que o sistema operacional usa pra interpretar as teclas;
    Notebook - Sistema Operacional;
    Fone Sem Fio - Software envia música via Bluetooth;
    Impressora - o driver de impressão instalado no computador.

Pegue um aplicativo que você usa e descreva, em etapas numeradas, o que é hardware e o que é software quando você abre esse aplicativo e faz uma ação simples nele:

    Aplicativo em etapas: abrir o WhatsApp e enviar uma mensagem
        1. Tu toca no ícone na tela, hardware (tela sensível ao toque) gera o sinal.
        2. O sistema operacional recebe o toque e abre o aplicativo, aplicação.
        3. Tu digita a mensagem no teclado virtual, hardware (tela) + software (teclado do sistema desenhando as letras).
        4. Ao tocar em enviar, o WhatsApp, software/aplicação, entrega a mensagem ao sistema, que manda pra placa de rede, hardware, que transmite pela internet.
        5. A resposta chega pela placa de rede, hardware, e o WhatsApp, software/aplicação, desenha o balão na tela, pintado pela placa de vídeo, hardware.

Escreva um exemplo de hardware sem software (um peso de papel caro) e um de software sem hardware. Explique em uma frase por que nenhum dos dois serve sozinho:

    Hardware sem software: um computador sem sistema operacional instalado — liga, acende luz, e não faz nada útil. É um peso de papel caro.
    Software sem hardware: o código de um programa escrito num caderno — é só ideia no papel, não executa nada porque não há máquina pra rodar as instruções.
    Por que nenhum serve sozinho: hardware é corpo sem ordem, software é ordem sem corpo; computador só existe quando a instrução encontra a máquina.

Revisão (10 min)
Nos seus 10 minutos: anote a definição de hardware e de software com as suas palavras, um exemplo de cada e a dúvida que ficou. Se não ficou dúvida nenhuma, desconfie de você mesmo.

    Hardware: parte física, executa e pode ser tocada. Ex.: HD, placa de vídeo, teclado.
    Software: instrução, decide e coordena. Ex.: sistema operacional, WhatsApp.
    Dúvida que ficou: firmware é hardware ou software?


---------------------- Dia 2 -------------------------------------

Agora você faz (25 min)
Descubra qual é o sistema operacional do seu computador e do seu celular, com versão. Escreva os dois. Se você não sabe onde olhar, procura — dev se vira, lembra?
    
    Meu notebook tem dual boot, então tenho no SSD o Ubuntu 24.04 e o Windows 10; meu celular é um Motorola com Android 15.

Liste 4 coisas que o seu sistema operacional faz por você todo dia sem você perceber. Uma delas pode ser uma entrada do teclado: descreva o evento e como o SO ajuda o aplicativo a recebê-lo, sem presumir prioridade nem atendimento imediato. Nada de copiar da teoria: pensa no seu uso real.

    1. Divide o tempo do processador entre navegador, editor de código e outros programas abertos;
    2. Aloca e libera memória RAM conforme abro e fecho aplicativos;
    3. Organiza meus arquivos e pastas no SSD e controla quem pode acessá-los;
    4. Cuida da rede e dos periféricos, como Wi-Fi, mouse e teclado.

Escreva, com suas palavras, por que o navegador não é o sistema operacional. Duas frases, sem enrolar.

    O navegador é apenas um aplicativo que acessa e exibe sites, geralmente usando HTTPS.

Abra o gerenciador de tarefas (ou monitor de atividade) e anote 5 processos rodando agora que você nem sabia que existiam. Não mata nenhum, seu curioso. Só observa.

    1. Visual Studio Code
    2. Google Chrome
    3. Windows Explorer
    4. Microsoft Defender Antimalware Service
    5. Processo do tempo de Execução do Servidor do Cliente


Revisão (10 min)
Anote: o que o SO gerencia, um exemplo de cada função e o nome do SO das suas máquinas. Anota também, com suas palavras, o que acontece quando você aperta uma tecla: entrada do dispositivo, tratamento pelo sistema e entrega ao aplicativo — sem prometer atendimento imediato. E onde você confundia aplicativo com sistema operacional — todo mundo confunde, a diferença é quem admite.


Só considero feito se
Você passa se consegue explicar o que o sistema operacional faz e por que dois programas abertos ao mesmo tempo não se matam e por que uma interrupção não garante resposta na hora. Sem ler. Com suas palavras.

    O SO consegue manter dois programas abertos ao mesmo tempo pq ele trabalha como um sindico colocando ordem na casa e mantendo cada aplicação com sua quantidade de memória alocada.