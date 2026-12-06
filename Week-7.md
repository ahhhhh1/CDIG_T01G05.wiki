# Comunicações Digitais (CDIG) — Relatório Laboratorial: Week 7

**Tema:** Descodificação do *Payload*, Validação FCS (CRC-32) e Camada MAC (`WiFi Decode MAC`, `WiFi Parse MAC` e Captura em Tempo Real no Wireshark)

**Turma/Grupo:** T1/G5 | **Ano Letivo:** 2026/2027

> **Nota de continuidade:** Na **Week 6** concluiu-se o estudo e a validação experimental do campo `SIGNAL` no bloco `WiFi Frame Equalizer`, inspecionando as *stream tags* na porta `out` através do bloco `Tag Debug` (`Vector Length: 48`, tipo `Byte`). Nesse ensaio ficou em aberto uma limitação fundamental da camada física: como o cabeçalho `SIGNAL` dispõe apenas de $1$ bit de paridade e $8$ códigos `RATE` válidos em $16$ possíveis, falsos disparos de ruído passam ambas as barreiras com probabilidade teórica de $25\%$ — fenómeno demonstrado pelo registo espúrio `Offset: 242` (`snr = -2,33 dB`, `frequency offset = -180,0 kHz`, `encoding: 5`). Este relatório fecha integralmente a **Week 7** do guião da UC (Secção 2.8 de Bloessl et al., 2013): substitui-se o `Tag Debug` na porta `out` do equalizador pela cadeia completa da camada MAC (`WiFi Decode MAC`, `WiFi Parse MAC`, `Wireshark Connector` e `File Sink`), demonstra-se a eliminação definitiva dos falsos positivos pela verificação **FCS (CRC-32)** e valida-se a receção *over-the-air* de ponta a ponta até à dissecação de tramas reais no Wireshark.

---

## 1. Bancada Experimental e Alterações no GRC

Mantendo a bancada otimizada nas Weeks 5 e 6 com o SDR **ADALM-PLUTO** no GNU Radio Companion v3.10 (`gr-ieee802-11`, *branch* `maint-3.10`) sobre o Canal 52 ($f_c = 5{,}26\text{ GHz}$, $f_s = 20\text{ Msps}$, ganho manual RX1 de $45\text{ dB}$ e algoritmo `Equalizer.LMS`), completou-se o ramo final do recetor substituindo o diagnóstico em *stream* (`Tag Debug`, agora desativado) pela cadeia de descodificação e análise MAC. A Tabela 1 detalha a parametrização da bancada e dos blocos integrados na Week 7.

| Bloco / Etapa | Parâmetro | Valor Configurado | Finalidade Experimental |
| :--- | :--- | :--- | :--- |
| `PlutoSDR Source` | Canal / $f_c$ / $f_s$ / Ganho RX1 | Canal 52 / $5{,}26\text{ GHz}$ / $20\text{ Msps}$ / $45\text{ dB}$ | Operação linear no *front-end* RF (mantida da Week 5/6) |
| `WiFi Frame Equalizer` | `Algorithm` / `Frequency` / `Bandwidth` | `Equalizer.LMS` / $5{,}26\text{ GHz}$ / $20\text{ MHz}$ | Equalização, desmodulação (*hard-decision*) e *stream tags* |
| `WiFi Decode MAC` | `Log` / `Debug` | `Disable` / `Enable` (Ensaio 1) $\to$ `Disable` (Ensaios 2–3) | *De-interleaving*, Viterbi, *de-scrambling* e verificação CRC-32 |
| `WiFi Parse MAC` | `Log` / `Debug` | `Disable` / `Enable` (Ensaios 2A–2B) $\to$ `Disable` (Ensaio 3) | Extração de campos MAC (tipo, subtipo, endereços, `seq nr`, FER) |
| `Message Debug` | `Print PDU contents` / `Log level` | `On` / `Info (default)` (porta `print_pdu`, ativo no Ensaio 2B) | Inspeção do dicionário de metadados PMT e *hex dump* da PDU |
| `Wireshark Connector` | `Technology` / `Debug` | `WiFi` / `Disable` | Encapsulamento da PDU com cabeçalho *Radiotap* ($17\text{ B}$) e *framing* PCAP |
| `File Sink` | `File` / `Unbuffered` / `Append file` | `/tmp/wifi.pcap` / `On` / `Overwrite` | Escrita sem *buffering* para *named pipe* (FIFO) lido pelo Wireshark |
| `QT GUI Constellation Sink` | `Number of Points` (via `PDU to Tagged Stream`) | $256$ / `Length tag name: packet_len` | Monitorização paralela das constelações equalizadas |

*Tabela 1: Parametrização da bancada experimental e dos novos blocos MAC e de captura integrados no GRC para a Week 7.*

### Alterações Arquiteturais no Fluxograma do GRC

A transição da camada física para a camada MAC introduz uma mudança estrutural relevante no modelo de dados do GNU Radio (conforme antecipado na Secção 2.1 de Bloessl et al., 2013):

* **De *stream* síncrono para mensagens assíncronas (PDU):** A saída `out` do `WiFi Frame Equalizer` (vetores síncronos de $48$ *bytes*, anotados com as *stream tags* `frame bytes`, `encoding`, `snr`, etc.) liga agora diretamente à entrada `in` do **`WiFi Decode MAC`** (desativando-se o `Tag Debug` da Week 6). Assim que uma trama completa passa a verificação FCS, o `WiFi Decode MAC` abandona o paradigma de *stream* contínuo e publica uma **mensagem assíncrona (PDU)** na porta `out`, formada pelo par `(metadados, blob)`.
* **Cadeia MAC e ramos de observação:** A saída `out` do `WiFi Decode MAC` alimenta o **`WiFi Parse MAC`** e, opcionalmente (Ensaio 2B), a porta `print_pdu` do **`Message Debug`** para inspecionar os metadados (`dlt`, `frame bytes`, `encoding`, `snr`, `frequency offset`, `beta`) e os *bytes* em hexadecimal.
* **Exportação em tempo real para Wireshark:** A saída `out` do `WiFi Parse MAC` (mantendo o `Socket PDU` TCP na porta `52001` desativado como alternativa de rede) liga ao **`Wireshark Connector`** (`Technology: WiFi`), que converte cada mensagem PDU num fluxo de *bytes* em formato PCAP (com cabeçalho *Radiotap*) e o entrega ao **`File Sink`** apontado para o *named pipe* `/tmp/wifi.pcap` com `Unbuffered: On`, permitindo dissecação imediata no Wireshark sem aguardar pelo encerramento do ficheiro.

<img width="1412" height="900" alt="flowgraph7" src="https://github.com/user-attachments/assets/33bab82c-ee4d-4db7-b036-0b98b8e2f5db" />

*Figura 1: Fluxograma completo do recetor IEEE 802.11a no GNU Radio Companion v3.10 para a Week 7, destacando a ligação da porta `out` do `WiFi Frame Equalizer` à cadeia `WiFi Decode MAC`* $\to$ *`WiFi Parse MAC`* $\to$ *`Wireshark Connector`* $\to$ *`File Sink` (`/tmp/wifi.pcap`, `Unbuffered: On`), bem como os ramos auxiliares desativados (`Tag Debug`, `Message Debug` e `Socket PDU`) e o monitor de constelação na porta `symbols`.*

---

## 2. Descodificação do *Payload* (Secção 2.8 de Bloessl et al.)

Esta secção responde sistematicamente a todas as questões teóricas e arquiteturais do guião da Week 7 (`80211aRxGuide.pdf`), confrontando a descrição original da Secção 2.8 de Bloessl et al. (2013) com a implementação efetiva da *branch* `maint-3.10`.

### 2.1 Blocos Abstratos Internos do `OFDM Decode MAC` e Adaptação na `maint-3.10`

Na descrição original da Secção 2.8 de Bloessl et al. (2013), o módulo **`OFDM Decode MAC`** encapsula uma sequência de cinco sub-etapas abstratas de receção digital para transformar os símbolos equalizados numa PDU MAC validada:

1. **Desmodulação digital (*Demodulation*):** Mapeia os $48$ pontos complexos de constelação por símbolo OFDM em valores de decisão (no artigo original, *soft-bits* em vírgula flutuante) consoante o MCS indicado na *stream tag*.
2. ***De-interleaving*:** Desfaz a permutação de bits dentro de cada símbolo OFDM em função do esquema de modulação e codificação ($N_{\text{CBPS}}$ e $N_{\text{BPSC}}$).
3. ***Depuncturing* e Descodificação Convolucional (*Viterbi*):** Reinsere posições neutras nas posições suprimidas pelas taxas $2/3$ e $3/4$ (*depuncturing*) e executa o algoritmo de Viterbi ($K = 7$, polinómios $133_8$ e $171_8$) para recuperar o fluxo de bits úteis (usando a biblioteca `IT++` no artigo de 2013).
4. ***De-scrambling*:** Recupera o estado inicial de $7$ bits do LFSR a partir dos primeiros $7$ zeros do campo `SERVICE` e aplica o gerador pseudoaleatório para restaurar os *bytes* originais da trama (via tabela de *lookup* no artigo de 2013).
5. **Verificação FCS (CRC-32) e Empacotamento em Mensagem (*Output*):** Valida a integridade da PSDU através do *Frame Check Sequence* de $4\text{ bytes}$ e, sendo válida, encapsula o *payload* numa mensagem assíncrona (PDU) enviada para os blocos seguintes.

**Nota de adaptação na *branch* `maint-3.10`:** Na versão atualmente instalada do `gr-ieee802-11`, a fronteira entre blocos foi refatorizada para otimizar o desempenho em tempo real e suportar equalização adaptativa (*decision-directed*, como o `LMS`). Assim, a **desmodulação digital (*hard-decision*) deixou de residir no `WiFi Decode MAC` e passou a ocorrer no interior do `WiFi Frame Equalizer`** (via `d_equalizer->equalize(...)`), que já precisava de decidir cada símbolo para atualizar $\hat{H}[i]$ no algoritmo `LMS`. O `WiFi Decode MAC` recebe diretamente vetores de $48$ *bytes* já decididos, desempacota os $N_{\text{BPSC}}$ bits úteis de cada *byte* e executa todas as etapas seguintes com um descodificador de Viterbi próprio e *de-scrambling* algorítmico (sem dependência da biblioteca externa `IT++`). A Tabela 2 sintetiza esta evolução.

| Sub-etapa (Secção 2.8) | Artigo de 2013 (`OFDM Decode MAC`) | Implementação Real (`maint-3.10`) |
| :--- | :--- | :--- |
| **Desmodulação digital** | Dentro do `OFDM Decode MAC` ($48$ complexos $\to$ *soft-bits* `float`) | Deslocada para o `WiFi Frame Equalizer` ($48$ complexos $\to$ $48$ `uint8_t`, *hard-decision*) |
| **Desempacotamento + *De-interleaving*** | Sobre *soft-bits* no `OFDM Decode MAC` | Extração de $N_{\text{BPSC}}$ bits por `uint8_t` + duas permutações inversas em `decode_mac.cc` |
| ***Depuncturing* + Viterbi** | Biblioteca externa `IT++` | Descodificador de Viterbi nativo interno (`d_decoder.decode(...)`) |
| ***De-scrambling*** | Dedução do estado via tabela de *lookup* | Reconstrução direta de `state` ($7$ bits) e ciclo LFSR $x^7 + x^4 + 1$ em `descramble()` |
| **Validação e Saída PDU** | Validação FCS + mensagem PDU | `boost::crc_32_type` (resíduo `0x2144DF1C`), remoção dos $4\text{ B}$ de FCS e `dlt = 105` |

*Tabela 2: Comparação entre a arquitetura da Secção 2.8 de Bloessl et al. (2013) e a implementação atual na branch `maint-3.10`.*

### 2.2 Granularidade de Desmodulação ($48$ Símbolos) e Impacto de Alterações

* **Quantos símbolos de constelação são desmodulados de uma vez e porquê?**
  São desmodulados exatamente **$48$ símbolos de constelação** em bloco, correspondentes às $48$ subportadoras de dados úteis de **um símbolo OFDM** da norma IEEE 802.11a (das $64$ saídas da `FFT`, removem-se $11$ subportadoras de guarda, $1$ subportadora DC nula e $4$ pilotos, restando $48$ subportadoras de dados). Esta granularidade decorre diretamente da estrutura física da norma: o *interleaving* opera estritamente à escala de um símbolo OFDM ($N_{\text{CBPS}} = 48 \cdot N_{\text{BPSC}}$ bits codificados), pelo que o símbolo OFDM de $48$ subportadoras constitui a unidade indivisível mínima entre a equalização no domínio da frequência e o *de-interleaving*.
* **É possível alterar este valor? Qual o impacto?**
  Ao nível da **norma física IEEE 802.11a**, não é possível alterar o número de subportadoras de dados ($48$) sem quebrar a interoperabilidade: qualquer alteração modificaria a largura de banda ocupada, o número de bits codificados por símbolo ($N_{\text{CBPS}}$), a matriz de permutação do *interleaver* e os débitos binários normativos, impossibilitando a receção de pontos de acesso reais.
  Ao nível da **implementação de *software* no GNU Radio** (tamanho do vetor processado por chamada), alterar a granularidade de $48$ teria impactos claros de desempenho e arquitetura:
  * **Reduzir (ex.: processar $1$ símbolo de constelação de cada vez em modo escalar):** Aumentaria drasticamente o *overhead* de escalonamento e gestão de *stream tags* do GNU Radio, perderia a eficiência de acesso sequencial à memória / vetorização e obrigaria, ainda assim, o bloco seguinte a re-acumular $48$ símbolos antes de poder executar o *de-interleaving*.
  * **Aumentar (ex.: agrupar múltiplos símbolos OFDM, $M \times 48$, ou a trama inteira):** Aumentaria a latência de ponta a ponta e os requisitos de *buffering*, além de exigir gestão especial de *padding* e alinhamento de *tags* sempre que o número total de símbolos da trama ($N_{\text{SYM}}$) não fosse múltiplo de $M$ (por exemplo, tramas `RTS` de $2$ símbolos ou `VHT NDP Announcement` de $3$ símbolos observadas no Ensaio 1).

### 2.3 Processo de Desmodulação Digital

A desmodulação digital converte amostras complexas no plano $I/Q$ em representações binárias dos bits transmitidos:

* **Entrada:** Um vetor de $48$ símbolos complexos equalizados $X_c = I_c + jQ_c$ (`gr_complex`, $c = 0, \dots, 47$), já compensados em fase e amplitude pelo equalizador.
* **Conversão:** De acordo com o esquema de modulação indicado no campo `SIGNAL` (`d_bpsk`, `d_qpsk`, `d_16qam` ou `d_64qam`), cada símbolo complexo é comparado com os pontos de referência da constelação normalizada da norma IEEE 802.11a (com mapeamento de Gray, onde pontos vizinhos diferem apenas em $1$ bit).
  * No protótipo original (Bloessl et al., 2013), a desmodulação produzia ***soft-bits*** em vírgula flutuante (proporcionais à confiança/distância de cada bit face às fronteiras de decisão), permitindo descodificação de Viterbi *soft-decision* (maior ganho de codificação, cerca de $2\text{ dB}$ face a *hard-decision*).
  * Na *branch* `maint-3.10`, por simplicidade e velocidade de execução em tempo real a $20\text{ Msps}$, a conversão é feita por **decisão rígida (*hard-decision*)** através de `mod->decision_maker(&symbols[c])`, que determina o ponto de constelação mais próximo segundo a distância euclidiana mínima e devolve o respetivo índice inteiro de $N_{\text{BPSC}} \in \{1, 2, 4, 6\}$ bits.
* **Saída:** Um vetor de $48$ *bytes* (`uint8_t`, um *byte* por subportadora contendo o símbolo decidido nos seus $N_{\text{BPSC}}$ bits menos significativos) enviado pela porta `out` do `WiFi Frame Equalizer` para o `WiFi Decode MAC`, onde cada *byte* é posteriormente desempacotado nos seus $N_{\text{BPSC}}$ bits individuais ($0$ ou $1$), gerando $N_{\text{CBPS}} = 48 \cdot N_{\text{BPSC}}$ bits por símbolo OFDM.

### 2.4 *De-interleaving*

Num canal rádio sem fios com propagação multipercurso, a resposta em frequência $H(f)$ apresenta desvanecimentos seletivos (*deep fades*) que podem atenuar severamente várias subportadoras adjacentes em simultâneo (como se verificou nos espetros da Week 5). Como o descodificador convolucional de Viterbi ($K = 7$) é muito eficaz a corrigir erros isolados, mas falha perante **rajadas longas de erros consecutivos**, a norma IEEE 802.11a aplica um entrelaçamento (*interleaving*) em bloco no emissor sobre os $N_{\text{CBPS}}$ bits de cada símbolo OFDM.

O ***de-interleaving*** no recetor executa exatamente as **duas permutações inversas** em cada símbolo OFDM antes do descodificador de Viterbi, garantindo que erros em rajada gerados por subportadoras adjacentes afetadas por um *deep fade* sejam espalhados pelo fluxo temporal de bits (passando a erros isolados corrigíveis pelo Viterbi). Definindo o parâmetro $s = \max(N_{\text{BPSC}} / 2, 1)$ (que vale $1$ para BPSK/QPSK, $2$ para 16-QAM e $3$ para 64-QAM), o índice recebido $j \in \{0, \dots, N_{\text{CBPS}} - 1\}$ é mapeado na posição original $k$ através de duas etapas:

1. **Primeira permutação inversa** (desfaz a alternância entre bits mais e menos significativos da constelação em QAM):

$$
i = s \left\lfloor \frac{j}{s} \right\rfloor + \left( j + \left\lfloor \frac{16j}{N_{\text{CBPS}}} \right\rfloor \right) \bmod s
$$

2. **Segunda permutação inversa** (reagrupa bits que tinham sido afastados por subportadoras não adjacentes):

$$
k = 16i - (N_{\text{CBPS}} - 1) \left\lfloor \frac{16i}{N_{\text{CBPS}}} \right\rfloor
$$

Como a permutação depende apenas de $N_{\text{CBPS}}$ e $N_{\text{BPSC}}$ (isto é, do MCS escolhido), a tabela de mapeamento é idêntica para todos os $N_{\text{SYM}}$ símbolos OFDM da mesma trama.

### 2.5 *De-scrambling* e Recuperação do Estado Inicial do LFSR

* **O que é *scrambling*/*de-scrambling* e porque é utilizado?**
  O *scrambling* consiste em somar módulo $2$ (operação *XOR*) o fluxo binário do *payload* a uma sequência pseudoaleatória de período $127$, gerada por um registo de deslocamento com realimentação linear (**LFSR**) de $7$ bits definido pelo polinómio gerador da norma IEEE 802.11a:

$$
S(x) = x^7 + x^4 + 1
$$

  No recetor, o *de-scrambling* aplica exatamente o mesmo gerador em sincronismo e efetua novamente *XOR* sobre os bits recebidos, recuperando os dados originais (pois $(b \oplus s) \oplus s = b$). A aleatorização do fluxo binário é essencial para eliminar sequências longas de zeros ou uns consecutivos (frequentes em cabeçalhos MAC e áreas nulas de *payload*), evitando: (i) concentrações espectrais com raias discretas indesejadas, (ii) aumento acentuado da relação potência de pico para potência média (**PAPR**) do sinal OFDM quando muitas subportadoras transportam símbolos idênticos em fase e (iii) degradação da estimação de sincronismo e desequilíbrios DC.

* **Como consegue o recetor efetuar o *de-scrambling* sem conhecer explicitamente o estado inicial? Que campos são usados e como?**
  No transmissor, o LFSR de $7$ bits é inicializado para cada trama com uma semente pseudoaleatória não nula ($127$ estados não nulos entre as $2^7 = 128$ combinações de $7$ bits). Para evitar o envio explícito dessa semente num campo separado sem *scrambling*, a norma IEEE 802.11a explora os **primeiros $7$ bits do campo `SERVICE`** ($16$ bits no início do campo `DATA`, imediatamente antes da PSDU), impondo que sejam **sempre transmitidos com o valor zero (`0000000`)**.
  Como $0 \oplus s_i = s_i$, os primeiros $7$ bits à saída do descodificador de Viterbi (`decoded_bits[0..6]`) revelam diretamente os primeiros $7$ bits da sequência gerada pelo LFSR. Como o polinómio de realimentação é linear e conhecido, esses $7$ bits correspondem exatamente ao estado interno do registo no instante em que termina a sincronização do *scrambler* (bit `7`), permitindo ao recetor carregar diretamente o registo `state` de $7$ bits e gerar exatamente a mesma sequência pseudoaleatória para o restante campo `SERVICE` (bits `7..15`, também zeros que servem de confirmação implícita) e para todos os *bytes* da PSDU (trama MAC + FCS).

---

## 3. Análise do Código C++ (`maint-3.10`)

A análise do código-fonte da *branch* `maint-3.10` confirma como cada sub-etapa teórica da Secção 2 está concretizada nos ficheiros `lib/frame_equalizer_impl.cc`, `lib/decode_mac.cc` e `lib/parse_mac.cc`.

### 3.1 Desmodulação Digital no `WiFi Frame Equalizer` (`frame_equalizer_impl.cc`)

Conforme referido na Secção 2.1, o ficheiro `lib/equalizer/base.cc` define apenas as constantes normativas (`LONG[]`, `POLARITY[127]`) e o método `base::get_csi()`, enquanto a instanciação das quatro constelações (`d_bpsk`, `d_qpsk`, `d_16qam`, `d_64qam`), a comutação dinâmica de `d_frame_mod` após a leitura do campo `SIGNAL` e a invocação da equalização com decisão rígida ocorrem em `lib/frame_equalizer_impl.cc`:

```cpp
// Assinatura de I/O: entrada 64 complexos (FFT), saída 48 bytes (símbolos desmodulados)
frame_equalizer_impl::frame_equalizer_impl(...)
    : gr::block("frame_equalizer",
                gr::io_signature::make(1, 1, 64 * sizeof(gr_complex)),
                gr::io_signature::make(1, 1, 48)), ...
{
    d_bpsk = constellation_bpsk::make();
    d_qpsk = constellation_qpsk::make();
    d_16qam = constellation_16qam::make();
    d_64qam = constellation_64qam::make();
    d_frame_mod = d_bpsk;
}

// Em general_work(): equalização + decisão de constelação (48 complexos -> 48 uint8_t)
d_equalizer->equalize(
    current_symbol, d_current_symbol, symbols, out + o * 48, d_frame_mod);
```

A assinatura de saída `gr::io_signature::make(1, 1, 48)` comprova que cada item emitido na porta `out` é um vetor de $48$ *bytes* (`out + o * 48`), preenchido pelo método `d_equalizer->equalize(...)` através de `mod->decision_maker(&symbols[c])` (ex.: em `lib/equalizer/lms.cc`).

### 3.2 Desempacotamento de Bits e *De-interleaving* (`decode_mac.cc`)

Quando o `WiFi Decode MAC` acumula todos os `d_frame.n_sym` símbolos OFDM da trama em `d_rx_symbols`, a função `decode()` desempacota os $N_{\text{BPSC}}$ (`d_ofdm.n_bpsc`) bits úteis de cada *byte* recebido para o vetor binário `d_rx_bits`, chamando de seguida `deinterleave()`:

```cpp
// Extração dos N_BPSC bits por subportadora em decode()
for (int i = 0; i < d_frame.n_sym * 48; i++) {
    for (int k = 0; k < d_ofdm.n_bpsc; k++) {
        d_rx_bits[i * d_ofdm.n_bpsc + k] = !!(d_rx_symbols[i] & (1 << k));
    }
}

void deinterleave()
{
    int n_cbps = d_ofdm.n_cbps;
    int first[MAX_BITS_PER_SYM];
    int second[MAX_BITS_PER_SYM];
    int s = std::max(d_ofdm.n_bpsc / 2, 1);

    for (int j = 0; j < n_cbps; j++) {
        first[j] = s * (j / s) + ((j + int(floor(16.0 * j / n_cbps))) % s);
    }

    for (int i = 0; i < n_cbps; i++) {
        second[i] = 16 * i - (n_cbps - 1) * int(floor(16.0 * i / n_cbps));
    }

    for (int i = 0; i < d_frame.n_sym; i++) {
        for (int k = 0; k < n_cbps; k++) {
            d_deinterleaved_bits[i * n_cbps + second[first[k]]] =
                d_rx_bits[i * n_cbps + k];
        }
    }
}
```

Os vetores `first[j]` e `second[i]` implementam literalmente as duas expressões da Secção 2.4, e a composição `second[first[k]]` escreve cada bit recebido diretamente na sua posição desentrelaçada ao longo de todos os `d_frame.n_sym` símbolos da trama.

### 3.3 Leitura de *Stream Tags*, *Depuncturing* e Viterbi (`decode_mac.cc`)

Em `general_work()`, o bloco lê as *stream tags* `frame bytes` e `encoding` produzidas pelo `WiFi Frame Equalizer`, construindo os descritores `ofdm_param` e `frame_param` que definem a modulação, o padrão de *puncturing*, $N_{\text{CBPS}}$, $N_{\text{DBPS}}$ e o número de símbolos $N_{\text{SYM}}$. Depois do *de-interleaving*, a chamada a `d_decoder.decode(...)` executa o *depuncturing* (para taxas $2/3$ e $3/4$) e a descodificação convolucional de Viterbi ($K = 7$, polinómios $133_8, 171_8$):

```cpp
// Leitura das stream tags em general_work()
int len_data = pmt::to_uint64(pmt::dict_ref(
    d_meta, pmt::mp("frame bytes"), pmt::from_uint64(MAX_PSDU_SIZE + 1)));
int encoding = pmt::to_uint64(
    pmt::dict_ref(d_meta, pmt::mp("encoding"), pmt::from_uint64(0)));

ofdm_param ofdm = ofdm_param((Encoding)encoding);
frame_param frame = frame_param(ofdm, len_data);

// Chamada ao descodificador de Viterbi em decode()
deinterleave();
uint8_t* decoded = d_decoder.decode(&d_ofdm, &d_frame, d_deinterleaved_bits);
```

### 3.4 *De-scrambling* por LFSR de $7$ Bits (`decode_mac.cc`)

A função `descramble()` reconstrói o estado inicial `state` diretamente a partir dos primeiros $7$ bits descodificados do campo `SERVICE` (`i = 0..6`), colocando-os no registo do bit mais significativo (`1 << 6`) para o menos significativo (`1 << 0`), e inicia o ciclo do LFSR a partir de `i = 7` até ao final da PSDU (`d_frame.psdu_size * 8 + 16`):

```cpp
void descramble(uint8_t* decoded_bits)
{
    int state = 0;
    std::memset(out_bytes, 0, d_frame.psdu_size + 2);

    for (int i = 0; i < 7; i++) {
        if (decoded_bits[i]) {
            state |= 1 << (6 - i);
        }
    }
    out_bytes[0] = state;

    int feedback;
    int bit;

    for (int i = 7; i < d_frame.psdu_size * 8 + 16; i++) {
        feedback = ((!!(state & 64))) ^ (!!(state & 8));
        bit = feedback ^ (decoded_bits[i] & 0x1);
        out_bytes[i / 8] |= bit << (i % 8);
        state = ((state << 1) & 0x7e) | feedback;
    }
}
```

A expressão `((!!(state & 64))) ^ (!!(state & 8))` efetua o *XOR* entre os bits nas posições $6$ ($2^6 = 64$, atraso $x^7$) e $3$ ($2^3 = 8$, atraso $x^4$), materializando o polinómio $S(x) = x^7 + x^4 + 1$. Cada bit recuperado (`bit`) é empacotado *LSB-first* no respetivo *byte* (`out_bytes[i / 8] |= bit << (i % 8)`) e o registo desloca-se uma posição para a esquerda mantendo a máscara de $7$ bits (`& 0x7e`) com a nova realimentação no LSB.

### 3.5 Verificação FCS (CRC-32) e Emissão da PDU (`decode_mac.cc`)

Concluído o *de-scrambling*, `decode()` salta os $2\text{ bytes}$ do campo `SERVICE` (`out_bytes + 2`) e calcula o CRC-32 (`boost::crc_32_type`) sobre toda a PSDU (incluindo os $4\text{ bytes}$ finais de FCS):

```cpp
// skip service field
boost::crc_32_type result;
result.process_bytes(out_bytes + 2, d_frame.psdu_size);
if (result.checksum() != 558161692) {
    dout << "checksum wrong -- dropping" << std::endl;
    return;
}

// create PDU (remove os 4 bytes de FCS)
pmt::pmt_t blob = pmt::make_blob(out_bytes + 2, d_frame.psdu_size - 4);
d_meta = pmt::dict_add(d_meta, pmt::mp("dlt"), pmt::from_long(LINKTYPE_IEEE802_11));

message_port_pub(pmt::mp("out"), pmt::cons(d_meta, blob));
```

Uma propriedade clássica do CRC-32 IEEE 802.3/802.11 é que, ao processar a trama juntamente com o seu próprio FCS sem erros, o resultado converge sempre para o resíduo constante **`558161692` (`0x2144DF1C`)**. Qualquer erro de bit (mesmo um único bit corrompido ou um falso positivo que tenha escapado à paridade do `SIGNAL`) altera esse resíduo e dispara o descarte imediato (`checksum wrong -- dropping`). Para tramas válidas, o bloco **remove os $4\text{ bytes}$ finais de FCS** (`d_frame.psdu_size - 4`), adiciona o tipo de camada de ligação PCAP `dlt = 105` (`LINKTYPE_IEEE802_11`) aos metadados `d_meta` e publica a PDU na porta de mensagens `out`.

### 3.6 *Parsing* MAC e Limite Mínimo de Tamanho (`parse_mac.cc`)

O bloco `WiFi Parse MAC` recebe a PDU já validada e sem FCS. Antes de inspecionar o cabeçalho MAC, impõe um limite mínimo de $20\text{ bytes}$ (`if (frame_len < 20)`) e, para tramas com comprimento suficiente, lê os bits `2` e `3` do campo `frame_control` (`(h->frame_control >> 2) & 3`) para encaminhar o *parsing* segundo o tipo de trama IEEE 802.11 (`0` = *Management*, `1` = *Control*, `2` = *Data*):

```cpp
int frame_len = pmt::blob_length(d_msg);
mac_header* h = (mac_header*)pmt::blob_data(d_msg);

dout << std::endl << "new mac frame  (length " << frame_len << ")" << std::endl;
dout << "=========================================" << std::endl;
if (frame_len < 20) {
    dout << "frame too short to parse (<20)" << std::endl;
    return;
}

switch ((h->frame_control >> 2) & 3) {
case 0:
    d_meta = pmt::dict_add(d_meta, pmt::mp("type"), pmt::mp("management"));
    dout << " (MANAGEMENT)" << std::endl;
    parse_management((char*)h, frame_len);
    break;
case 1:
    d_meta = pmt::dict_add(d_meta, pmt::mp("type"), pmt::mp("Control"));
    dout << " (CONTROL)" << std::endl;
    parse_control((char*)h, frame_len);
    break;
case 2:
    d_meta = pmt::dict_add(d_meta, pmt::mp("type"), pmt::mp("Data"));
    dout << " (DATA)" << std::endl;
    parse_data((char*)h, frame_len);
    break;
default:
    d_meta = pmt::dict_add(d_meta, pmt::mp("type"), pmt::mp("Unknown"));
    dout << " (unknown)" << std::endl;
    break;
}
```

Esta condição `frame_len < 20` explica um comportamento importante observado nos ensaios: tramas de controlo curtas como `CTS`/`ACK` ($14\text{ B}$ originais $\to 10\text{ B}$ sem FCS) e `RTS` ($20\text{ B}$ originais $\to 16\text{ B}$ sem FCS), embora válidas e aceites pelo CRC-32 no `WiFi Decode MAC`, não são dissecadas pelo `WiFi Parse MAC`, gerando a mensagem `frame too short to parse (<20)`.

---

## 4. Resultados Experimentais e Análise Crítica

Todos os ensaios foram realizados *over-the-air* no **Canal 52 ($5{,}26\text{ GHz}$, $f_s = 20\text{ Msps}$, ganho manual RX1 $= 45\text{ dB}$, `Equalizer.LMS`)** sobre tráfego real de pontos de acesso e clientes Wi-Fi próximos.

### 4.1 Ensaio 1 — Estatísticas do `WiFi Decode MAC`, Sensibilidade do CRC-32 e Corte a $N - 2$ Símbolos

Ativando `Debug: Enable` no `WiFi Decode MAC` (ficheiro de registo `ensaio1_limpo.txt`), contabilizaram-se rigorosamente todas as tramas iniciadas, interrompidas, completas, aceites e rejeitadas pelo CRC-32. A Tabela 3 resume as estatísticas globais e a distribuição das tramas válidas por esquema MCS.

| Categoria / Métrica (Ensaio 1 — `WiFi Decode MAC`) | Contagem | Percentagem / Detalhe |
| :--- | :---: | :--- |
| **Total de tramas iniciadas (`frame start`)** | **$352$** | $100{,}0\%$ das tentativas de receção |
| Tramas interrompidas antes do fim | $253$ | $71{,}9\%$ das iniciadas (corte dominante a $N - 2$ em *Beacons*) |
| **Tramas completas submetidas ao CRC-32** | **$99$** | $28{,}1\%$ das iniciadas (`received complete frame - decoding`) |
| $\hookrightarrow$ Rejeitadas pelo CRC-32 (`checksum wrong -- dropping`) | $74$ | $74{,}7\%$ das completas |
| $\hookrightarrow$ **Aceites com FCS/CRC-32 válido** | **$25$** | **$25{,}3\%$ das completas** |
| $\quad$ • `encoding 0` — BPSK $1/2$ ($6\text{ Mbit/s}$) | $3$ | $1\times$ `CTS` ($14\text{ B}$, $6$ símb.), $2\times$ `RTS` ($20\text{ B}$, $8$ símb.) |
| $\quad$ • `encoding 2` — QPSK $1/2$ ($12\text{ Mbit/s}$) | $2$ | $2\times$ `RTS` ($20\text{ B}$, $4$ símb.) |
| $\quad$ • `encoding 4` — 16-QAM $1/2$ ($24\text{ Mbit/s}$) | $20$ | $17\times$ `RTS` ($20\text{ B}$, $2$ símb.), $2\times$ `VHT NDP Ann.` ($25\text{ B}$, $3$ símb.), $1\times$ `Block ACK` ($32\text{ B}$, $3$ símb.) |

*Tabela 3: Estatísticas globais do Ensaio 1 (`WiFi Decode MAC` com `Debug: Enable`) no Canal 52 (*$5{,}26\text{ GHz}$*).*

Os excertos limpos abaixo ilustram os quatro fenómenos-chave observados neste ensaio: (A) receção válida em BPSK $1/2$ e 16-QAM $1/2$; (B) comparação direta de uma trama `RTS` aceite versus rejeitada por um erro mínimo; (C) rejeição de um falso positivo de ruído em 64-QAM $3/4$; e (D) o padrão de corte nos últimos dois símbolos de um *Beacon* real.

```text
=== (A) Tramas aceites (FCS válido, sem mensagem de descarte) ===
Decode MAC: frame start -- len 14  symbols 6  encoding 0
[... copied 0..5 out of 6 ...]
received complete frame - decoding
psdu size14
c4 00 00 00 e0 3e 44 10 4a 01 cb 20 4a ef

Decode MAC: frame start -- len 25  symbols 3  encoding 4
[... copied 0..2 out of 3 ...]
received complete frame - decoding
psdu size25
54 00 64 00 58 02 05 b9 44 82 d8 78 7f de
4a 01 22 09 00 90 38 18 23 e5 d9

Decode MAC: frame start -- len 32  symbols 3  encoding 4
[... copied 0..2 out of 3 ...]
received complete frame - decoding
psdu size32
94 00 00 00 e2 6d c4 4a 75 b2 d8 78 7f de
4a 01 04 00 10 a5 01 00 00 00 00 00 00 00 46 e4
b1 9f

=== (B) Comparação direta — Mesmo RTS (len 20, encoding 4) aceite vs. rejeitado ===
ACEITE    : b4 00 a4 00 d8 78 7f de 4a 01 e2 6d c4 4a 75 b2 4e f1 03 d0
REJEITADO : b4 00 a4 00 d8 78 7f de 4a 01 e2 6d c4 4a 75 32 4d f1 03 d0
                                                        ^^ ^^  (checksum wrong -- dropping)

=== (C) Falso positivo de ruído em MCS alto (encoding 7, 64-QAM 3/4) ===
Decode MAC: frame start -- len 19  symbols 1  encoding 7
received complete frame - decoding
psdu size19
dc ee ac 9c 30 0b 9d 94 4d 2e a9 6a 81 13
74 5f e9 97 c1
checksum wrong -- dropping

=== (D) Beacon real (MEO-DE4A00) rejeitado por perda/corrupção dos últimos 2 símbolos ===
Decode MAC: frame start -- len 406  symbols 137  encoding 0
[... copied 0..134 out of 137 ...]
Warning: starting to receive new frame before old frame was complete
Already copied 135 out of 137 symbols of last frame
Dropping frame which is too large (symbols or bits)
copy one symbol, copied 135 out of 137
copy one symbol, copied 136 out of 137
received complete frame - decoding
psdu size406
80 00 00 00 ff ff ff ff ff ff d8 78 7f de
4a 01 d8 78 7f de 4a 01 c0 79 49 b0 39 e6 0b 06
00 00 64 00 11 11 00 0a 4d 45 4f 2d 44 45 34 41
30 30 ... [ASCII visível: MEO-DE4A00] ... 50 6f 9a 16 01 34 bc 2d 1b b7 7b
checksum wrong -- dropping
```

#### Análise Crítica do Ensaio 1

* **Fecho da questão da Week 6 (eliminação de falsos positivos):** Tal como previsto na Week 6 (caso `Offset: 242` com `snr = -2,33 dB`), o bit único de paridade do campo `SIGNAL` deixa passar disparos espúrios de ruído — no Ensaio 1 exemplificados pelo registo `(C)` em `encoding 7` (64-QAM $3/4$, `len 19`, $1$ símbolo) com conteúdo aleatório. A verificação **CRC-32** no `WiFi Decode MAC` elimina com eficácia virtualmente absoluta ($1 - 2^{-32}$) estes falsos positivos, garantindo que nenhuma trama espúria atinja a camada MAC.
* **Sensibilidade extrema do CRC-32 (`b2 4e` vs. `32 4d`):** Na comparação direta `(B)` entre duas ocorrências idênticas de uma trama `RTS` ($20\text{ B}$, `encoding 4`), a trama rejeitada difere da aceite em apenas **dois *bytes* adjacentes** (`b2 4e` $\to$ `32 4d`, correspondendo a apenas **$3$ bits trocados**: `0xb2 = 10110010` vs. `0x32 = 00110010` e `0x4e = 01001110` vs. `0x4d = 01001101`), sendo imediatamente detetada e descartada com `checksum wrong -- dropping`.
* **Padrão sistemático de corte a $N - 2$ símbolos nos *Beacons*:** Das $253$ tramas interrompidas ($71{,}9\%$), verificou-se um padrão altamente reprodutível nas tramas longas de gestão (*Beacons* em BPSK $1/2$): *Beacons* de $405\text{ B}$ ($136$ símbolos) cortam em $134/136$; de $406\text{ B}$ ($137$ símbolos, `MEO-DE4A00`) em $135/137$; de $327\text{ B}$ ($110$ símbolos, `MEO-WiFi`) em $108/110$; e de $345\text{ B}$ ($116$ símbolos) em $114/116$. Este fenómeno resulta da conjugação de **dois fatores**:
  1. **Causa estrutural do valor exato ($N - 2$):** O ponto de acesso emite múltiplos *Beacons* em rajada (correspondentes aos vários BSSIDs sequenciais de `405/406 B`, `327 B` e `345 B`). Aliado ao *buffering* da cadeia (`Delay: 240` amostras / `WiFi Sync Long`), a deteção de uma trama seguinte interrompe a anterior (`Warning: starting to receive new frame before old frame was complete`) exatamente antes de os últimos $2$ símbolos — onde reside o FCS — serem esvaziados da *pipeline*, um comportamento diretamente ligado às limitações de deteção de tramas próximas já discutidas na Secção 2.2 de Bloessl et al. (2013).
  2. **Sobrecarga de I/O do `Debug: Enable`:** A impressão síncrona massiva na consola a cada símbolo copiado a $20\text{ Msps}$ agrava as perdas e *overruns* de *buffer*, impedindo que os *Beacons* longos completem o esvaziamento com o FCS intacto. A validação desta hipótese será confirmada no Ensaio 3 ao desativar o *debug*.

---

### 4.2 Ensaios 2A e 2B — `WiFi Parse MAC` e `Message Debug`

Desativando `Debug` no `WiFi Decode MAC` e ativando `Debug: Enable` no `WiFi Parse MAC` (Ensaio 2A, `Prova3A.txt`) bem como o bloco `Message Debug` na saída do `WiFi Decode MAC` (Ensaio 2B, `Prova3B.txt` e `ensaio2B_limpo.txt`), captaram-se com sucesso **as três classes de tramas IEEE 802.11** (`DATA`, `CONTROL` e `MANAGEMENT`) e validou-se a receção integral em **BPSK $1/2$, QPSK $1/2$ e 16-QAM $1/2$**.

#### Ensaio 2A — Excertos do `WiFi Parse MAC` (3 Classes MAC)

```text
=== Classe DATA (QoS Null, len 26 B, seq nr 1166 / 1169 / 1173) ===
new mac frame  (length 26)
duration: 00 3c | frame control: 11 c8 (DATA) | Subtype: QoS Null
seq nr: 1166 | address 1: d8:78:7f:de:4a:01 | address 2: 46:4a:82:99:01:5e | address 3: d8:78:7f:de:4a:01
instantaneous fer: 0.999143

new mac frame  (length 26)
duration: 00 3c | frame control: 01 c8 (DATA) | Subtype: QoS Null
seq nr: 1169 | address 1: d8:78:7f:de:4a:01 | address 2: 46:4a:82:99:01:5e | address 3: d8:78:7f:de:4a:01
instantaneous fer: 0.666667

new mac frame  (length 26)
duration: 00 3c | frame control: 01 c8 (DATA) | Subtype: QoS Null
seq nr: 1173 | address 1: d8:78:7f:de:4a:01 | address 2: 46:4a:82:99:01:5e | address 3: d8:78:7f:de:4a:01
instantaneous fer: 0.75

=== Classe CONTROL (Block ACK len 28 B e trama curta <20 B) ===
new mac frame  (length 28)
duration: 00 00 | frame control: 00 94 (CONTROL) | Subtype: Block ACK
RA: 46:4a:82:99:01:5e | TA: d8:78:7f:de:4a:01

new mac frame  (length 16)
frame too short to parse (<20)

=== Classe MANAGEMENT (Probe Request consecutivos, seq nr 3382–3386, len 135 / 145 B) ===
new mac frame  (length 135 / 145)
duration: 00 3c | frame control: 00 40 (MANAGEMENT) | Subtype: Probe Request
seq nr: 3382 (len 135), 3383 (len 145), 3384 (len 145), 3385 (len 135), 3386 (len 145)
address 1: ff:ff:ff:ff:ff:ff | address 2: 5c:fb:3a:cc:96:53 | address 3: ff:ff:ff:ff:ff:ff
```

#### Ensaio 2B — Excertos do `Message Debug` (Remoção do FCS, SSID e Modulações Superiores)

```text
=== Probe Request dirigido ao SSID MEO-DE4A00 (BPSK 1/2, encoding 0, seq nr 1348) ===
Metadados: (dlt . 105) (frame bytes . 149) (encoding . 0) (snr . 15.8392)
           (nominal frequency . 5.26e+09) (frequency offset . 39315.6) (beta . 2.19639)
PDU: pdu length = 145 bytes (149 - 4 B FCS)
Hex: 40 00 3c 00 ff ff ff ff ff ff 5c fb 3a cc 96 53 ff ff ff ff ff ff 40 54
     00 0a 4d 45 4f 2d 44 45 34 41 30 30 ...
     ^^^^^ ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
     Tag=00 Len=10   ASCII = "MEO-DE4A00"

=== Par RTS / CTS em QPSK 1/2 (encoding 2, 12 Mbit/s) ===
RTS: (frame bytes . 20) -> pdu length = 16 B | snr = 9.84456 dB | freq offset = 24752.6 Hz
     Hex: b4 00 b4 00 d8 78 7f de 4a 01 58 02 05 b9 44 82
CTS: (frame bytes . 14) -> pdu length = 10 B | snr = 27.0211 dB | freq offset = 51351.8 Hz
     Hex: c4 00 8c 00 58 02 05 b9 44 82

=== Par RTS / CTS e VHT NDP Announcement em 16-QAM 1/2 (encoding 4, 24 Mbit/s) ===
RTS: (frame bytes . 20) -> pdu length = 16 B | snr = 13.0573 dB | freq offset = 21967 Hz
     Hex: b4 00 ac 00 d8 78 7f de 4a 01 58 02 05 b9 44 82
CTS: (frame bytes . 14) -> pdu length = 10 B | snr = 24.4879 dB | freq offset = 52317 Hz
     Hex: c4 00 80 00 58 02 05 b9 44 82
VHT: (frame bytes . 25) -> pdu length = 21 B | snr = 24.6069 dB | freq offset = 52879.2 Hz
     Parse MAC: frame control: 00 54 (CONTROL), Subtype: Reserved,
                RA: 58:02:05:b9:44:82, TA: d8:78:7f:de:4a:01
     Hex: 54 00 64 00 58 02 05 b9 44 82 d8 78 7f de 4a 01 56 09 00 90 38
```

A Tabela 4 sintetiza a correspondência entre os parâmetros físicos, a remoção dos $4\text{ B}$ de FCS e os campos MAC extraídos nos Ensaios 2A e 2B.

| Trama Captada | Classe / Subtipo MAC | `encoding` (Taxa 802.11a) | `frame bytes` $\to$ `pdu length` | `snr` ($\text{dB}$) | `freq offset` | Observação Principal |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| `Probe Request` (`seq 1347`) | `MANAGEMENT` (`0x0040`) | `0` — BPSK $1/2$ ($6\text{ Mbit/s}$) | $139 \to 135\text{ B}$ | $14{,}84$ | $+43{,}11\text{ kHz}$ | Broadcast (`SSID` vazio, `00 00`); $-4\text{ B}$ FCS |
| `Probe Request` (`seq 1348`) | `MANAGEMENT` (`0x0040`) | `0` — BPSK $1/2$ ($6\text{ Mbit/s}$) | $149 \to 145\text{ B}$ | $15{,}84$ | $+39{,}32\text{ kHz}$ | Dirigido a **`MEO-DE4A00`** ($+10\text{ B}$ no SSID); $-4\text{ B}$ FCS |
| `QoS Null` (`seq 1166–1173`) | `DATA` (`0x11c8`/`0x01c8`) | — (Ensaio 2A) | $30 \to 26\text{ B}$ | — | — | Estimação de FER instantânea (`0.67`–`0.75`) via `seq nr` |
| `Block ACK` | `CONTROL` (`0x0094`) | — (Ensaio 2A) | $32 \to 28\text{ B}$ | — | — | Dissecado no `Parse MAC` ($\ge 20\text{ B}$) |
| `RTS` | `CONTROL` (`0x00b4`) | `2` — QPSK $1/2$ ($12\text{ Mbit/s}$) | $20 \to 16\text{ B}$ | $9{,}84$ | $+24{,}75\text{ kHz}$ | Válido no CRC-32; `<20 B` no `Parse MAC` |
| `CTS` | `CONTROL` (`0x00c4`) | `2` — QPSK $1/2$ ($12\text{ Mbit/s}$) | $14 \to 10\text{ B}$ | $27{,}02$ | $+51{,}35\text{ kHz}$ | Resposta do AP/parceiro em QPSK $1/2$ |
| `RTS` | `CONTROL` (`0x00b4`) | `4` — 16-QAM $1/2$ ($24\text{ Mbit/s}$) | $20 \to 16\text{ B}$ | $13{,}06$ | $+21{,}97\text{ kHz}$ | Validação ponta a ponta em 16-QAM $1/2$ |
| `CTS` | `CONTROL` (`0x00c4`) | `4` — 16-QAM $1/2$ ($24\text{ Mbit/s}$) | $14 \to 10\text{ B}$ | $24{,}49$ | $+52{,}32\text{ kHz}$ | SNR $+11{,}4\text{ dB}$ superior ao `RTS` (estação mais próxima) |
| `VHT NDP Ann.` | `CONTROL` (`0x0054`) | `4` — 16-QAM $1/2$ ($24\text{ Mbit/s}$) | $25 \to 21\text{ B}$ | $24{,}61$ | $+52{,}88\text{ kHz}$ | Dissecado (`Subtype: Reserved`, $21 \ge 20\text{ B}$) |

*Tabela 4: Síntese das tramas válidas captadas nos Ensaios 2A (`WiFi Parse MAC`) e 2B (`Message Debug`) no Canal 52.*

#### Observações Principais dos Ensaios 2A e 2B

* **Confirmação exata da remoção dos $4\text{ B}$ de FCS e descodificação do SSID:** Em todos os registos do `Message Debug`, verifica-se exatamente $\text{pdu length} = \text{frame bytes} - 4$ (`139 -> 135`, `149 -> 145`, `25 -> 21`, `20 -> 16`, `14 -> 10`), em consonância com `pmt::make_blob(out_bytes + 2, d_frame.psdu_size - 4)` em `decode_mac.cc`. Nos `Probe Request` consecutivos da estação `5c:fb:3a:cc:96:53`, a diferença de exatamente $10\text{ bytes}$ entre `135 B` e `145 B` corresponde ao elemento de informação SSID `00 0a 4d 45 4f 2d 44 45 34 41 30 30` = **`"MEO-DE4A00"`**.
* **Validação de ponta a ponta em QPSK $1/2$ e 16-QAM $1/2$:** Ao contrário do protótipo original de 2013 (restrito a BPSK/QPSK), a bancada validou com CRC-32 íntegro não só BPSK $1/2$ ($6\text{ Mbit/s}$) e QPSK $1/2$ ($12\text{ Mbit/s}$), mas também **16-QAM $1/2$ ($24\text{ Mbit/s}$)** — completando a prova iniciada pela constelação $4 \times 4$ na Week 6. Adicionalmente, os valores de `frequency offset` e `snr` nos pares `RTS`/`CTS` distinguem claramente os dois osciladores físicos envolvidos na troca: o cliente que transmite o `RTS` apresenta CFO de $\approx +22\text{ a }+25\text{ kHz}$ e SNR de $9{,}8\text{ a }13{,}1\text{ dB}$, enquanto o ponto de acesso `d8:78:7f:de:4a:01` (que responde com `CTS` e envia o `VHT NDP Announcement`) exibe CFO estável de $\approx +51{,}4\text{ a }+52{,}9\text{ kHz}$ e SNR de $24{,}5\text{ a }27{,}0\text{ dB}$.
* **Cálculo de FER instantânea:** Nas tramas `QoS Null` (`seq nr` `1166` $\to$ `1169` $\to$ `1173`), o `WiFi Parse MAC` estima a taxa de erro de trama instantânea (*Frame Error Rate*) a partir dos saltos de sequência consecutivos: de `1166` para `1169` faltaram $2$ em $3$ tramas ($\text{FER} = 2/3 \approx 0{,}6667$), e de `1169` para `1173` faltaram $3$ em $4$ tramas ($\text{FER} = 3/4 = 0{,}75$).

---

### 4.3 Ensaio 3 — Captura e Dissecação em Tempo Real no Wireshark (*Named Pipe*)

Desativando `Debug` em todos os blocos do fluxograma (`WiFi Frame Equalizer`, `WiFi Decode MAC`, `WiFi Parse MAC` e `Wireshark Connector`) e direcionando o `File Sink` (`Unbuffered: On`) para o *named pipe* `/tmp/wifi.pcap`, captou-se tráfego IEEE 802.11a em tempo real diretamente no Wireshark (Figuras 2 e 3).

<img width="2046" height="217" alt="wireshark1" src="https://github.com/user-attachments/assets/2076b902-3bac-45c9-8887-c8acded4313a" />

*Figura 2: Lista de* $9$ *tramas IEEE 802.11 válidas captadas em tempo real no Wireshark via named pipe (`/tmp/wifi.pcap`), incluindo* $1$ *trama `QoS Null` (*$43\text{ B}$*),* $7$ *tramas `802.11 Block Ack` bidirecionais (*$45\text{ B}$*) e* $1$ *trama `Beacon` completa do ponto de acesso `UbeeInteract_de:4a:01` (`SSID="MEO-DE4A00"`,* $419\text{ B}$*).*

<img width="2045" height="543" alt="wireshark2" src="https://github.com/user-attachments/assets/fb3dee38-f957-466b-acd3-59db7723187a" />

*Figura 3: Dissecação do Frame 9 no Wireshark (`419 bytes on wire`, `3352 bits`), evidenciando o cabeçalho `Radiotap Header v0, Length 17`, os campos `IEEE 802.11 Beacon frame` e `IEEE 802.11 Wireless Management`, bem como o SSID `"MEO-DE4A00"` claramente legível no hex dump (bytes `0x0037` a `0x0040`).*

#### Balanço Exato de *Bytes* ($+17\text{ B}$ *Radiotap*) e Recuperação do *Beacon* Completo

Conforme comprovado na árvore de protocolos da Figura 3 (`Radiotap Header v0, Length 17`), o bloco `Wireshark Connector` antepõe exatamente **$17\text{ bytes}$ de cabeçalho *Radiotap*** (`00 00 11 00 6e 08 00 00 00 0c b2 00 00 00 1f 00 01`) a cada PDU recebida do `WiFi Parse MAC` (que já tinha os $4\text{ bytes}$ de FCS removidos pelo `WiFi Decode MAC`). A Tabela 5 verifica a aritmética exata de todas as tramas observadas nas Figuras 2 e 3.

| Pacote(s) (Fig. 2) | Tipo de Trama IEEE 802.11 | PSDU Original (`frame bytes`) | PDU sem FCS (`-4 B`) | Cabeçalho *Radiotap* (`+17 B`) | Comprimento no Wireshark | Detalhes Dissecados |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| `No. 1` | `QoS Null function` (`DATA`) | $30\text{ B}$ | $26\text{ B}$ | $+17\text{ B}$ | **$43\text{ B}$** | `SN=1075, FN=0`, `e2:6d:c4:4a:75:b2` $\to$ `d8:78:7f:de:4a:01` |
| `No. 2 – 8` | `802.11 Block Ack` (`CONTROL`) | $32\text{ B}$ | $28\text{ B}$ | $+17\text{ B}$ | **$45\text{ B}$** | Troca bidirecional entre `e2:6d:c4:4a:75:b2` e `UbeeInteract_de:4a:01` |
| `No. 9` | `Beacon frame` (`MANAGEMENT`) | $406\text{ B}$ | $402\text{ B}$ | $+17\text{ B}$ | **$419\text{ B}$** | `SN=1570, FN=0, BI=100`, **`SSID="MEO-DE4A00"`** ($3352\text{ bits}$) |

*Tabela 5: Balanço de comprimentos das tramas captadas em tempo real no Wireshark (Ensaio 3), comprovando a relação* $\text{Length}_{\text{Wireshark}} = \text{PSDU} - 4 + 17$.

* **Recuperação integral do *Beacon* de $406\text{ B}$ ($137$ símbolos):** O resultado mais expressivo do Ensaio 3 é o **Frame 9** (`Beacon` de $406\text{ B}$ da rede `MEO-DE4A00`, `406 - 4 + 17 = 419 B`), integralmente descodificado com **CRC-32 válido** e dissecado pelo Wireshark sem qualquer erro de protocolo. Isto fecha o diagnóstico do Ensaio 1: a falha sistemática a $135/137$ símbolos nos *Beacons* não era uma incapacidade do equalizador ou do descodificador de Viterbi, mas sim a combinação do *buffering* da *pipeline* perante rajadas de *Beacons* multi-BSSID com a sobrecarga de CPU/I/O causada pela impressão síncrona de *debug* na consola a $20\text{ Msps}$. Com o *debug* desativado e a cadeia a operar em regime nominal de produção, o recetor SDR IEEE 802.11a construído em GNU Radio acompanha tramas longas de $137$ símbolos OFDM em tempo real, entregando pacotes IEEE 802.11 totalmente conformes à norma para análise em ferramentas profissionais de rede.

---

## Referências

1. B. Bloessl, M. Segata, C. Sommer, and F. Dressler, "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio," in *Proceedings of the Second ACM SIGCOMM Workshop on Software Radio Implementation Forum (SRIF '13)*, pp. 9–16, Aug. 2013.
2. IEEE Computer Society, *IEEE Std 802.11-2012: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications*, IEEE, 2012.
3. B. Bloessl, `gr-ieee802-11` (*branch* `maint-3.10`, ficheiros `lib/frame_equalizer_impl.cc`, `lib/decode_mac.cc`, `lib/parse_mac.cc` e `lib/equalizer/base.cc`), Repositório GitHub. Disponível em: https://github.com/bastibl/gr-ieee802-11

---

## Declaração de Uso de Ferramentas de Inteligência Artificial

Em conformidade com as normas da UC de Comunicações Digitais (FEUP):

* **Ferramenta Utilizada:** Google Gemini.
* **Finalidade:** Apoio na discussão conceptual dos mecanismos de desmodulação, *de-interleaving*, *de-scrambling* e validação CRC-32 no `gr-ieee802-11`, apoio na análise crítica dos registos experimentais e capturas do Wireshark obtidos com o ADALM-PLUTO, bem como revisão da estrutura e formatação do relatório em Markdown compatível com GitHub Wiki.