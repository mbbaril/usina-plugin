# Novidades do alpha.2

[English](novidades.en.md) · [Manual](README.md)

O que entrou depois do alpha.1: um gravador de fita, seis efeitos novos no rack e três superfícies de toque
experimentais. Os nomes em maiúsculas são os que aparecem na tela.

## O GRAVADOR (aba REC)

Quatro fitas independentes e uma quinta, a MIX, que grava a soma das outras.

- **Fonte:** cada fita grava LIVE (o que sai do Usina), SYNTH (só o synth), INPUT (a entrada de áudio) ou MIX.
- **REC, PLAY, DUB:** grava, toca, ou grava por cima do que já está na fita (o FEEDBACK diz quanto do antigo fica).
- **START e END:** o trecho que toca. Com LOOP, ele se repete.
- **SPEED:** de 2x até quase parar (1/1024x), e parada total no fim do curso; **REV** toca ao contrário.
- **SLEW, MOTOR, BRAKE:** a inércia da fita. SLEW suaviza as mudanças de velocidade; MOTOR é o tempo para a fita
  pegar velocidade; BRAKE, o tempo para ela parar (até 30 s).
- **A mão na fita:** clique na fita para parar; arraste para movê-la; segure o botão e ela fica presa onde está.
- **Duração:** de 30 s a 30 min por fita. Fitas longas usam memória: cerca de 23 MB por minuto em estéreo a 48 kHz.
- **RETRO:** um gravador que está sempre escutando. GUARDAR salva os últimos minutos; MARCA anota um momento.
  Ligado por padrão só no Standalone; no plugin, ligue quando quiser.
- **Onde ficam os arquivos:** as gravações exportadas em `Documentos\Usina\Takes`; as fitas de uma sessão em
  `Documentos\Usina\Sessions`, e voltam quando o projeto é reaberto.
- **Na matriz:** START, END, SPEED, SLEW, MOTOR, BRAKE, FEEDBACK, LEVEL e PAN de cada fita são destinos de modulação.

## Efeitos novos no rack

### FREQ SHIFT
Desloca todas as frequências do som pela mesma quantidade em Hz (não em semitons). Os harmônicos deixam de ser
múltiplos uns dos outros: o som fica metálico, inarmônico. Com realimentação, as frequências sobem ou descem em espiral.

### COMB
Um filtro em pente afinado numa nota ou numa frequência: o som ganha a altura do pente. Com realimentação alta, ele
ressoa sozinho; dois pentes extras (afinados em intervalos) engrossam o acorde.

### RESONATOR
Objetos que o som faz vibrar: escolha a estrutura e o material, a afinação ou o acorde. A excitação (DRIVE, LOW CUT,
HARDNESS, TRANSIENT, HIT) diz como o som bate neles. FREEZE segura o que está soando. Bom para voz, samples e bateria.

### CIRCUITO
Uma mesa de som com as saídas ligadas de volta nas entradas: quatro laços que tocam sozinhos, sem entrada.

- **Cada laço:** GAIN (acima de 100 % ele canta; abaixo, morre), MID (a altura que ele tende a cantar), DELAY (o
  comprimento do laço) e INSERT (quanto dele passa pelos efeitos de dentro).
- **Para todos:** TOPOLOGY e CROSS (como e quanto os laços se alimentam), DRIVE e ASYM (a saturação), FOCUS e TILT (o
  filtro de cada laço), EXCITE (o som de entrada tocando os laços), SPREAD, MIX e LEVEL.
- **INSIDE 1–3:** três efeitos do rack dentro do laço. ON é o pedal de cada um; EDIT abre o painel do efeito
  ("< CIRCUITO" volta). SWITCH escolhe como o pedal corta: HARD, seco (o laço salta); BUFFER, uma rampa de 10 ms.
- **No desenho:** clique num laço para o MUTE (vermelho); Alt+clique para o SOLO (ciano).
- **As luzes:** CANTA (está soando, brilha pelo nível), QUIETO (silencioso, mas pronto para cantar), PRECISA (sem
  como cantar sozinho: suba o GAIN acima de 100 %, use o CROSS com um laço que canta, ou o EXCITE com entrada).

### CORRENTE
O som passando por um aparelho elétrico velho que está morrendo: rádio, contato oxidado, capacitores secos, válvula,
transformador, fonte, alto-falante rasgado, motor. Cada defeito tem o seu knob, na coluna do seu estágio.

- **AGE** envelhece tudo; **DECAY** faz o aparelho envelhecer enquanto toca; **SEED** escolhe qual aparelho;
  **REPAIR** é o tapa na caixa (segure).
- **No desenho:** clique num estágio para o MUTE daquele defeito.

### BANCO
Filtros passa-banda em paralelo, em três modos:

- **FIXED:** doze bandas de 63 Hz a 10 kHz, cada uma com o seu nível (um banco de filtros fixo).
- **FREE:** seis passa-bandas com FREQ e nível próprios.
- **VOWEL:** cinco formantes que o VOWEL leva por A, E, I, O, U: o som fala.

SHIFT move todas as bandas juntas (em VOWEL, o tamanho da boca); Q vai de largo a cantante; SPREAD abre as bandas no
estéreo. As bandas, as frequências, o VOWEL e o SHIFT estão na matriz.

### Onde cada efeito fica
Um efeito existe em um lugar só: escolhê-lo num slot (ou dentro do CIRCUITO) o tira de onde estava.

## Superfícies experimentais (aba PLAY)

Outras formas de tocar além do teclado. São **experimentais**: o comportamento pode mudar.

- **FITAS:** duas fitas de toque. Deslize para mudar a nota; o ÍMÃ puxa para as notas da escala. A segunda pode ser
  NOTES (outra voz) ou INDEX (o timbre da primeira).
- **PLACA:** uma chapa de material. Atravessando, a nota; do centro (escuro) à borda (brilhante), o timbre. Bater é um
  golpe (a força é a velocidade com que o ponteiro chega); arrastar segurando é um arco; segurar parado e tremer é sopro.
- **THEREMIN:** pela câmera. A mão direita dá a altura, a esquerda o volume; a abertura da mão muda o timbre. Ao
  ligar, saia do quadro por um segundo para ele aprender o fundo. A detecção depende da luz e do fundo: calibre no
  lugar (RECALIBRATE).
  - **A câmera só liga quando você pede.** A imagem não é gravada nem enviada: só os números das mãos existem. Uma luz
    vermelha, "CÂMERA LIGADA", aparece no rodapé em qualquer aba enquanto ela estiver aberta. Fechar o editor fecha a
    câmera. (No Linux, por enquanto, não há câmera.)
