# Comunicações Digitais (CDIG) — Relatório Laboratorial: Week 6

**Tema:** Enquadramento (*Framing*), Estrutura de Tramas IEEE 802.11a e Descodificação do Campo `SIGNAL` (`WiFi Frame Equalizer`)

**Turma/Grupo:** T1/G5 | **Ano Letivo:** 2026/2027

> **Nota de continuidade:** Conforme documentado na **Week 5**, na *branch* `maint-3.10` do módulo `gr-ieee802-11` os blocos originais `OFDM Equalize Symbols` (Secções 2.5–2.6) e `OFDM Decode Signal` (Secção 2.7) de Bloessl et al. (2013) foram fundidos no bloco unificado **`WiFi Frame Equalizer`**. Por esse motivo, a primeira parte do guião da Week 6 (Secção 2.6 — funcionamento do equalizador, limitação BPSK/QPSK do artigo original e redução de $64 \to 48$ subportadoras) já foi detalhada na Secção 3 do relatório da **Week 5**. Este relatório foca integralmente a **Secção 2.7**: estrutura das tramas física (PLCP) e MAC IEEE 802.11a, mecanismos de *framing*, codificação e descodificação do campo `SIGNAL` em `lib/frame_equalizer_impl.cc` e validação experimental *over-the-air* com o ADALM-PLUTO no Canal 52 ($5{,}26\text{ GHz}$).

## 1. Bancada Experimental e Configuração de Diagnóstico no GRC

Mantendo a configuração otimizada na Week 5 no Canal 52 ($f_c = 5{,}26\text{ GHz}$, $f_s = 20\text{ Msps}$, ganho manual RX1 de $45\text{ dB}$ e algoritmo `Equalizer.LMS`), alterou-se o final do fluxograma no GNU Radio Companion v3.10 para observar a descodificação do campo `SIGNAL` em tempo real antes de integrar os blocos MAC (Tabela 1).

| Bloco / Etapa | Parâmetro | Valor Configurado | Finalidade Experimental | 
| ----- | ----- | ----- | ----- | 
| `PlutoSDR Source` | Canal / $f_c$ / $f_s$ / Ganho RX1 | Canal 52 / $5{,}26\text{ GHz}$ / $20\text{ Msps}$ / $45\text{ dB}$ | Operação na região linear do recetor (Week 5) | 
| `WiFi Frame Equalizer` | `Algorithm` / `Frequency` / `Bandwidth` | `Equalizer.LMS` / $5{,}26\text{ GHz}$ / $20\text{ MHz}$ | Estimação adaptativa e descodificação do `SIGNAL` | 
| `WiFi Frame Equalizer` | `Debug` | `Enable` (Ensaio 1) $\to$ `Disable` (Ensaio 2) | Registo de `parse_signal()` vs. captura fluida de constelações | 
| `Tag Debug` (porta `out`) | `Input Type` / `Vector Length` / `Name` | `Byte` / $48$ / `SIGNAL_TAGS` | Substitui o `Null Sink` para inspecionar as *stream tags* | 
| `Tag Debug` (porta `out`) | `Key Filter` | `""` (Ensaio 1) $\to$ `"encoding"` (Ensaio 2) | Metadados completos vs. listagem rápida de esquemas MCS | 
| `QT GUI Constellation Sink` | `Number of Points` (porta `symbols`) | $256$ (reduzido de $1024$) | Evitar que tramas curtas fiquem diluídas entre *Beacons* | 

*Tabela 1: Parametrização da bancada experimental e alterações efetuadas no GRC para a Week 6.*

A Figura 1 mostra o fluxograma atualizado no GRC, com o bloco **`Tag Debug`** (`Vector Length: 48`, tipo `Byte`) ligado à saída `out` do `WiFi Frame Equalizer` e o `QT GUI Constellation Sink` configurado para $256$ pontos na porta `symbols`.

<img width="1616" height="875" alt="Captura de ecr� 2026-11-27 160005" src="https://github.com/user-attachments/assets/40652bbe-25bb-47b7-881e-6caecdb392c1" />


*Figura 1: Fluxograma do recetor IEEE 802.11a no GNU Radio Companion v3.10 com o bloco `Tag Debug` (`Name: SIGNAL_TAGS`, `Vector Length: 48`) ligado à saída `out` do `WiFi Frame Equalizer` e o `QT GUI Constellation Sink` ajustado para* $256$ *pontos.*

## 2. Estrutura de Tramas, *Framing* e Campo `SIGNAL` (Secção 2.7)

### 2.1 Formato da Trama Física (PPDU) e da Trama MAC (MPDU) no IEEE 802.11a

Ao ler o campo `SIGNAL`, o recetor faz a ponte entre a camada física (**PLCP** — *Physical Layer Convergence Procedure*) e a camada de ligação (**MAC**). A trama transmitida pelo ar (**PPDU**) é composta por três partes sequenciais:

```
|<-------- Preâmbulo PLCP (16 us) -------->|<--- Cabeçalho PLCP (4 us) --->|<------------- DATA (N_SYM x 4 us) ------------->|
+--------------------+---------------------+-------------------------------+---------+--------------------------+------+-----+
|   STS (10 x 16)    |  LTS (32 + 2 x 64)  |  SIGNAL (1 símbolo OFDM)      | SERVICE |     PSDU (Trama MAC)     | TAIL | PAD |
|       8 us         |        8 us         |  24 bits -> BPSK 1/2 (48 bit) | 16 bits |   LENGTH bytes (1..4095) | 6 b  | var |
+--------------------+---------------------+-------------------------------+---------+--------------------------+------+-----+
  Sem codificação       Sem codificação      Codificado BPSK 1/2,            Codificado com o MCS indicado em RATE,
  nem scrambling        nem scrambling       sem scrambling                  com scrambling e interleaving

```

* **Como são transmitidos os campos iniciais:** Os primeiros $20\ \mu\text{s}$ de qualquer pacote IEEE 802.11a (Preâmbulo + `SIGNAL`) utilizam sempre parâmetros fixos e conhecidos *a priori*: o preâmbulo não tem codificação nem *scrambling*, e o campo `SIGNAL` é sempre enviado em **BPSK** $1/2$ ($6\text{ Mbit/s}$ a $20\text{ MHz}$), também **sem *scrambling***. Assim, qualquer recetor consegue descodificar o cabeçalho físico mesmo quando os dados utilizam modulações mais exigentes (até 64-QAM $3/4$). Os campos numéricos são enviados com o bit menos significativo primeiro (**LSB-first**).

* **Trama MAC encapsulada (MPDU na PSDU):** No campo `DATA`, após os $16$ bits de `SERVICE` (cujos primeiros $7$ bits são zeros para recuperar o estado do *scrambler* na Week 7), segue-se a **PSDU**, que corresponde diretamente à **trama MAC IEEE 802.11 (MPDU)**, terminando com $6$ bits `TAIL` (zeros para fechar a descodificação convolucional) e bits de `PAD` de preenchimento. A Tabela 2 resume os campos principais da trama MAC, que explicam os comprimentos típicos observados no laboratório.

| Campo MAC (MPDU) | Tamanho (Bytes) | Função Principal | 
| ----- | ----- | ----- | 
| `Frame Control` | $2$ | Tipo e subtipo da trama (Gestão, Controlo ou Dados) e *flags* de controlo | 
| `Duration / ID` | $2$ | Tempo de reserva do meio sem fios ou identificador de associação | 
| `Address 1` (`RA`) | $6$ | Endereço MAC do recetor imediato | 
| `Address 2` (`TA`) | $6$ | Endereço MAC do transmissor (ausente em tramas curtas como `ACK` e `CTS`) | 
| `Address 3` | $6$ | Endereço adicional / BSSID (presente em tramas de Gestão e Dados) | 
| `Sequence Control` | $2$ | Número de sequência e fragmentação (presente em Gestão e Dados) | 
| `Frame Body` | $0$ a $2312$ | Dados da camada superior ou informações de rede (ex.: SSID em *Beacons*) | 
| `FCS` (CRC-32) | $4$ | Código de verificação de erros (*Frame Check Sequence*) para validar a trama | 

*Tabela 2: Campos principais da trama MAC IEEE 802.11 (um 4.º campo de endereço de* $6\text{ B}$ *é opcional em cenários específicos). Em tramas de controlo reduzidas, um `ACK`/`CTS` tem exatamente* $2 + 2 + 6 + 4 = 14\text{ bytes}$ *e um `RTS` tem* $2 + 2 + 6 + 6 + 4 = 20\text{ bytes}$*.*

### 2.2 Enquadramento (*Framing*): Redes de Computadores vs. IEEE 802.11a

Em **Redes de Computadores**, delimitar uma trama (*framing*) consiste em marcar o seu início e o seu fim num fluxo contínuo de dados. Os quatro métodos clássicos são: (1) contagem de *bytes* (*byte count*); (2) *flags* de *bytes* com *byte stuffing*; (3) *flags* de bits com *bit stuffing*; e (4) violações de codificação na camada física.

O IEEE 802.11a combina dois destes princípios numa **abordagem híbrida** adaptada ao canal rádio (Tabela 3):

* **Início da trama (assinatura na camada física):** Detetado pelo **Preâmbulo PLCP** (STS no `WiFi Sync Short` e LTS no `WiFi Sync Long`), sinalizado no GNU Radio pela *tag* `wifi_start`.

* **Fim da trama (contagem explícita via `LENGTH`):** Indicado pelo campo `LENGTH` ($12$ bits, de $1$ a $4095$ *bytes*) presente no `SIGNAL`. Com este valor e com o débito indicado em `RATE`, o recetor calcula o número exato de símbolos OFDM de dados ($N_{\text{SYM}}$) que deve ler antes de terminar a trama:

$$
N_{\text{SYM}} = \left\lceil \frac{16 + 8 \cdot \text{LENGTH} + 6}{N_{\text{DBPS}}} \right\rceil
$$

onde $16$ são os bits de `SERVICE`, $8 \cdot \text{LENGTH}$ os bits da trama MAC, $6$ os bits `TAIL` e $N_{\text{DBPS}}$ o número de bits úteis por símbolo OFDM para a modulação/codificação escolhida.

| Mecanismo de *Framing* | Exemplo Típico | Vantagem Principal | Limitação no Canal Rádio (IEEE 802.11a) | 
| ----- | ----- | ----- | ----- | 
| *Flags* + *byte/bit stuffing* | PPP / HDLC | Ressincronização simples em ligações cabladas | Um erro de bit no ar pode destruir a *flag* final ou criar falsas *flags*; o *stuffing* altera de forma imprevisível o tamanho em símbolos OFDM | 
| Preâmbulo físico + **Contagem (`LENGTH`)** | **IEEE 802.11a/g/p** | Delimitação exata em número inteiro de símbolos OFDM, sem *stuffing* | Exige forte proteção do cabeçalho (`BPSK 1/2`, *interleaving* e paridade) para evitar erros no tamanho | 

*Tabela 3: Comparação entre mecanismos clássicos de framing e a solução adotada no IEEE 802.11a.*

### 2.3 O Campo `SIGNAL`: Conteúdo, Necessidade e Codificação

O campo **`SIGNAL`** ocupa exatamente $24$ **bits úteis** (Tabela 4) e é sempre transmitido no primeiro símbolo OFDM imediatamente após a LTS (`d_current_symbol == 2`).

| Posição (Bits) | Campo | Comprimento | Descrição | 
| ----- | ----- | ----- | ----- | 
| `0 – 3` | `RATE` ($R_1$ a $R_4$) | $4\text{ bits}$ | Indica a modulação (BPSK, QPSK, 16-QAM ou 64-QAM) e a taxa de código do *payload* | 
| `4` | `R` (*Reserved*) | $1\text{ bit}$ | Reservado para uso futuro (sempre `0`) | 
| `5 – 16` | `LENGTH` | $12\text{ bits}$ | Tamanho da trama MAC (PSDU) em *bytes* ($1$ a $4095$), enviado LSB-first | 
| `17` | `P` (*Parity*) | $1\text{ bit}$ | Bit de **paridade par** (*XOR* dos bits `0` a `16`) para deteção rápida de erros | 
| `18 – 23` | `TAIL` | $6\text{ bits}$ | Seis zeros (`000000`) que terminam o código convolucional no fim do símbolo | 

*Tabela 4: Estrutura dos* $24$ *bits do campo `SIGNAL` na norma IEEE 802.11a.*

#### Porque é esta informação necessária?

1. **Escolher a desmodulação do *payload* (`RATE`):** O recetor precisa de saber antes do símbolo seguinte (`d_current_symbol == 3`) qual a constelação (`BPSK`, `QPSK`, `16-QAM` ou `64-QAM`) e qual a taxa de descodificação a aplicar aos dados.

2. **Saber onde termina a trama (`LENGTH`):** Sem conhecer o número de *bytes* (e logo $N_{\text{SYM}}$), o recetor não saberia quando parar de ler símbolos e continuaria a processar ruído após o fim do pacote.

3. **Descartar falsos disparos cedo:** Se o bit de paridade `P` falhar ou se `RATE` contiver um código inválido, o recetor aborta imediatamente o pacote sem sobrecarregar o bloco `WiFi Decode MAC`.

#### Como é codificado o campo `SIGNAL`?

Para garantir robustez máxima mesmo em condições de baixa SNR, os $24$ bits passam por três etapas fixas:

1. **Codificação convolucional (taxa** $1/2$**):** Duplica os $24$ bits úteis para $48$ **bits codificados**, sem *puncturing*. Os $6$ zeros de `TAIL` permitem ao descodificador de Viterbi terminar a descodificação logo no final deste símbolo, sem esperar pelos símbolos de dados.

2. ***Interleaving*** **(**$48$ **bits):** Permuta a ordem dos $48$ bits codificados antes de os distribuir pelas $48$ subportadoras de dados. Assim, bits consecutivos ficam separados em frequência, evitando que um desvanecimento localizado numa sub-banda (*deep fade*) destrua vários bits seguidos e impeça a correção pelo código convolucional.

3. **Modulação BPSK (**$1\text{ bit/subportadora}$**):** Mapeia os $48$ bits entrelaçados nas $48$ subportadoras de dados de **um único símbolo OFDM** ($4\ \mu\text{s}$), sem *scrambling*.

## 3. Análise do Código C++ (`lib/frame_equalizer_impl.cc`)

Enquanto o artigo de Bloessl et al. (2013) separava esta etapa no bloco `OFDM Decode Signal` (usando a biblioteca `IT++`), na versão atual `maint-3.10` toda a descodificação do campo `SIGNAL` foi integrada em **`lib/frame_equalizer_impl.cc`**, com um descodificador de Viterbi interno (`d_decoder`).

### 3.1 Descodificação e *De-interleaving* (`decode_signal_field` e `deinterleave`)

No símbolo `d_current_symbol == 2` (desmodulado em BPSK), `general_work()` chama `decode_signal_field()`:

```
// lib/frame_equalizer_impl.cc
bool frame_equalizer_impl::decode_signal_field(uint8_t* rx_bits)
{
    static ofdm_param ofdm(BPSK_1_2);
    static frame_param frame(ofdm, 0);

    deinterleave(rx_bits);
    uint8_t* decoded_bits = d_decoder.decode(&ofdm, &frame, d_deinterleaved);

    return parse_signal(decoded_bits);
}

void frame_equalizer_impl::deinterleave(uint8_t* rx_bits)
{
    for (int i = 0; i < 48; i++) {
        d_deinterleaved[i] = rx_bits[interleaver_pattern[i]];
    }
}

const int frame_equalizer_impl::interleaver_pattern[48] = {
    0, 3, 6, 9,  12, 15, 18, 21, 24, 27, 30, 33, 36, 39, 42, 45,
    1, 4, 7, 10, 13, 16, 19, 22, 25, 28, 31, 34, 37, 40, 43, 46,
    2, 5, 8, 11, 14, 17, 20, 23, 26, 29, 32, 35, 38, 41, 44, 47
};

```

* **`interleaver_pattern[48]`:** Guarda o mapeamento direto do entrelaçador para $48$ bits ($3(k \bmod 16) + \lfloor k / 16 \rfloor$). Ao fazer a leitura indireta `d_deinterleaved[i] = rx_bits[interleaver_pattern[i]]` (percorrendo o vetor recebido de $3$ em $3$ posições), o código desfaz o entrelaçamento (*de-interleaving*) e devolve os $48$ bits na ordem original para o descodificador de Viterbi (`d_decoder.decode`), configurado para `BPSK_1_2` ($48 \to 24$ bits).

### 3.2 Extração de Campos, Paridade e Mapeamento MCS (`parse_signal`)

De seguida, `parse_signal()` extrai os campos, testa a paridade e configura a modulação e o número de símbolos da trama:

```
// lib/frame_equalizer_impl.cc
bool frame_equalizer_impl::parse_signal(uint8_t* decoded_bits)
{
    int r = 0;
    d_frame_bytes = 0;
    bool parity = false;
    for (int i = 0; i < 17; i++) {
        parity ^= decoded_bits[i];

        if ((i < 4) && decoded_bits[i]) {
            r = r | (1 << i);
        }

        if (decoded_bits[i] && (i > 4) && (i < 17)) {
            d_frame_bytes = d_frame_bytes | (1 << (i - 5));
        }
    }

    if (parity != decoded_bits[17]) {
        dout << "SIGNAL: wrong parity" << std::endl;
        return false;
    }

    switch (r) {
    case 11:
        d_frame_encoding = 0;
        d_frame_symbols = (int)ceil((16 + 8 * d_frame_bytes + 6) / (double)24);
        d_frame_mod = d_bpsk;
        dout << "Encoding: 3 Mbit/s   ";
        break;
    // ... restantes 7 casos (15, 10, 14, 9, 13, 8, 12) ...
    default:
        dout << "unknown encoding" << std::endl;
        return false;
    }

    mylog("encoding: {} - length: {} - symbols: {}",
          d_frame_encoding, d_frame_bytes, d_frame_symbols);
    return true;
}

```

* **Leitura LSB-first e validação:** O ciclo percorre os bits `0..16`, calcula a paridade par (`parity`), monta o código `r` (bits `0..3`) e reconstrói `d_frame_bytes` (bits `5..16`). Se `parity != decoded_bits[17]` ou se `r` não constar do `switch`, imprime o erro correspondente e devolve `false`.

* **Taxas impressas (802.11p vs. 802.11a):** Os textos no `switch` mostram taxas entre `3` e `27 Mbit/s`, pois o código foi escrito com a legenda do **IEEE 802.11p** ($10\text{ MHz}$). Como no **IEEE 802.11a** a largura de banda é o dobro ($20\text{ MHz}$, metade da duração por símbolo), os códigos `r` e `encoding` são exatamente os mesmos, mas os débitos reais são o **dobro** ($6$ a $54\text{ Mbit/s}$, Tabela 5).

| Código `r` | Bits `RATE` ($R_1$ a $R_4$) | Tag `encoding` | Modulação / FEC | $N_{\text{DBPS}}$ | Texto no log (802.11p, $10\text{ MHz}$) | Taxa real 802.11a ($20\text{ MHz}$) | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| `11` | `1101` | `0` | BPSK $1/2$ (`d_bpsk`) | $24$ | `3 Mbit/s` | $6\text{ Mbit/s}$ | 
| `15` | `1111` | `1` | BPSK $3/4$ (`d_bpsk`) | $36$ | `4.5 Mbit/s` | $9\text{ Mbit/s}$ | 
| `10` | `0101` | `2` | QPSK $1/2$ (`d_qpsk`) | $48$ | `6 Mbit/s` | $12\text{ Mbit/s}$ | 
| `14` | `0111` | `3` | QPSK $3/4$ (`d_qpsk`) | $72$ | `9 Mbit/s` | $18\text{ Mbit/s}$ | 
| `9` | `1001` | `4` | 16-QAM $1/2$ (`d_16qam`) | $96$ | `12 Mbit/s` | $24\text{ Mbit/s}$ | 
| `13` | `1011` | `5` | 16-QAM $3/4$ (`d_16qam`) | $144$ | `18 Mbit/s` | $36\text{ Mbit/s}$ | 
| `8` | `0001` | `6` | 64-QAM $2/3$ (`d_64qam`) | $192$ | `24 Mbit/s` | $48\text{ Mbit/s}$ | 
| `12` | `0011` | `7` | 64-QAM $3/4$ (`d_64qam`) | $216$ | `27 Mbit/s` | $54\text{ Mbit/s}$ | 

*Tabela 5: Correspondência entre os códigos `RATE` de `parse_signal()` e os débitos em 802.11p (*$10\text{ MHz}$*) e 802.11a (*$20\text{ MHz}$*). Os bits `RATE` (*$R_1$ *a* $R_4$*) são lidos em ordem LSB-first (*$R_1 = 2^0, \dots, R_4 = 2^3$*), pelo que `1101` corresponde a* $1 + 2 + 0 + 8 = 11$*.*

### 3.3 Emissão das *Stream Tags* e Controlo de Fim de Trama (`general_work`)

Quando `decode_signal_field()` devolve `true`, `general_work()` anexa $7$ *stream tags* ao primeiro vetor de dados da trama (`frame bytes`, `encoding`, `snr`, `nominal frequency`, `frequency offset`, `beta` e `csi`) para que o bloco seguinte (`WiFi Decode MAC`) saiba como descodificar o pacote:

```
// lib/frame_equalizer_impl.cc
if (d_current_symbol == 2) {
    if (decode_signal_field(out + o * 48)) {
        pmt::pmt_t dict = pmt::make_dict();
        dict = pmt::dict_add(dict, pmt::mp("frame bytes"), pmt::from_uint64(d_frame_bytes));
        dict = pmt::dict_add(dict, pmt::mp("encoding"), pmt::from_uint64(d_frame_encoding));
        dict = pmt::dict_add(dict, pmt::mp("snr"), pmt::from_double(d_equalizer->get_snr()));
        dict = pmt::dict_add(dict, pmt::mp("nominal frequency"), pmt::from_double(d_freq));
        dict = pmt::dict_add(dict, pmt::mp("frequency offset"),
                             pmt::from_double(d_freq_offset_from_synclong));
        dict = pmt::dict_add(dict, pmt::mp("beta"), pmt::from_double(beta));
        // ... adição do vetor csi e chamada a add_item_tag(...) para cada par ...
    }
}

```

A delimitação física é controlada pela condição `if (d_current_symbol > (d_frame_symbols + 2))`: se o `SIGNAL` falhar, `d_frame_symbols` mantém-se a `0` e os símbolos seguintes são descartados até à próxima *tag* `wifi_start`; se for válido, o bloco debita exatamente `d_frame_symbols` vetores de dados (símbolos `3` a `d_frame_symbols + 2`), já desmodulados com a constelação `d_frame_mod` atualizada.

## 4. Resultados Experimentais e Análise Crítica

Os ensaios decorreram *over-the-air* no **Canal 52 (**$5{,}26\text{ GHz}$**,** $f_s = 20\text{ Msps}$**, ganho RX1 de** $45\text{ dB}$**, algoritmo `LMS`)**.

### 4.1 Ensaio 1: Inspeção das *Stream Tags* e Validação do `SIGNAL` (`Debug: Enable`)

Com `Debug: Enable` no `WiFi Frame Equalizer` e `Key Filter: ""` no `Tag Debug`, registaram-se no terminal tanto tramas válidas como rejeições de cabeçalho (excerto condensado de vários instantes do registo; por legibilidade, omitiram-se eventos intermédios assinalados por `[...]` e o vetor `csi` de $52$ complexos foi truncado no primeiro bloco e omitido nos restantes):

```
LMS
FRAME EQUALIZER: input 48  output 48
epsilon: -4.3844e-05
SIGNAL: wrong parity
epsilon: 6.52417e-06
Encoding: 3 Mbit/s   FRAME EQUALIZER: input 22  output 12

----------------------------------------------------------------------
Tag Debug: SIGNAL_TAGS
Input Stream: 00
  Offset: 0  Source: frame_equalizer0     Key: csi   Value: #[(2.08606,1.79293) (2.12407,1.91453) ... (-0.447476,-0.681533)]
  Offset: 0  Source: frame_equalizer0     Key: beta   Value: -3.09997
  Offset: 0  Source: frame_equalizer0     Key: frequency offset   Value: 34317.1
  Offset: 0  Source: frame_equalizer0     Key: nominal frequency   Value: 5.26e+09
  Offset: 0  Source: frame_equalizer0     Key: snr   Value: 34.2599
  Offset: 0  Source: frame_equalizer0     Key: encoding   Value: 0
  Offset: 0  Source: frame_equalizer0     Key: frame bytes   Value: 405
----------------------------------------------------------------------
[...]
epsilon: 6.16701e-05
unknown encoding
epsilon: -3.42234e-05
Encoding: 18 Mbit/s   
----------------------------------------------------------------------
Tag Debug: SIGNAL_TAGS
Input Stream: 00
  Offset: 242  Source: frame_equalizer0     Key: beta   Value: 0.0323124
  Offset: 242  Source: frame_equalizer0     Key: frequency offset   Value: -180015
  Offset: 242  Source: frame_equalizer0     Key: nominal frequency   Value: 5.26e+09
  Offset: 242  Source: frame_equalizer0     Key: snr   Value: -2.32573
  Offset: 242  Source: frame_equalizer0     Key: encoding   Value: 5
  Offset: 242  Source: frame_equalizer0     Key: frame bytes   Value: 1428
----------------------------------------------------------------------
[...]
Encoding: 12 Mbit/s   
----------------------------------------------------------------------
Tag Debug: SIGNAL_TAGS
Input Stream: 00
  Offset: 902  Source: frame_equalizer0     Key: beta   Value: -1.91619
  Offset: 902  Source: frame_equalizer0     Key: frequency offset   Value: -15.6366
  Offset: 902  Source: frame_equalizer0     Key: nominal frequency   Value: 5.26e+09
  Offset: 902  Source: frame_equalizer0     Key: snr   Value: 14.5225
  Offset: 902  Source: frame_equalizer0     Key: encoding   Value: 4
  Offset: 902  Source: frame_equalizer0     Key: frame bytes   Value: 20
----------------------------------------------------------------------
[...]
Encoding: 6 Mbit/s   
----------------------------------------------------------------------
Tag Debug: SIGNAL_TAGS
Input Stream: 00
  Offset: 953  Source: frame_equalizer0     Key: beta   Value: 0.146413
  Offset: 953  Source: frame_equalizer0     Key: frequency offset   Value: 34146.9
  Offset: 953  Source: frame_equalizer0     Key: nominal frequency   Value: 5.26e+09
  Offset: 953  Source: frame_equalizer0     Key: snr   Value: 25.1128
  Offset: 953  Source: frame_equalizer0     Key: encoding   Value: 2
  Offset: 953  Source: frame_equalizer0     Key: frame bytes   Value: 14
----------------------------------------------------------------------

```

A Tabela 6 resume a interpretação física de cada caso observado e o respetivo número de símbolos $N_{\text{SYM}}$ (a identificação definitiva do tipo de trama MAC será confirmada na Week 7 com `WiFi Decode MAC` e `WiFi Parse MAC`).

| Evento / `Offset` | `encoding` / Taxa (802.11a) | `frame bytes` | $N_{\text{SYM}}$ | `snr` ($\text{dB}$) | `frequency offset` | Interpretação Física e Protocolar | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| `SIGNAL: wrong parity` | Rejeitada | — | $0$ | — | — | **1.ª barreira:** falha no bit de paridade par (`decoded_bits[17]`) | 
| `unknown encoding` | Rejeitada | — | $0$ | — | — | **2.ª barreira:** paridade correta, mas `RATE` fora dos $8$ MCS válidos | 
| `Offset: 0` | `0` — BPSK $1/2$ ($6\text{ Mbit/s}$) | $405$ | $136$ | $+34{,}26$ | $+34{,}32\text{ kHz}$ | **Trama real (compatível com trama de gestão / *Beacon*):** SNR elevada | 
| `Offset: 953` | `2` — QPSK $1/2$ ($12\text{ Mbit/s}$) | $14$ | $3$ | $+25{,}11$ | $+34{,}15\text{ kHz}$ | **Trama real (compatível com `ACK`/`CTS` de** $14\text{ B}$**):** mesmo emissor que `Offset: 0` | 
| `Offset: 902` | `4` — 16-QAM $1/2$ ($24\text{ Mbit/s}$) | $20$ | $2$ | $+14{,}52$ | $-15{,}6\text{ Hz}$ | **Trama real (compatível com controlo de** $20\text{ B}$**, ex.: `RTS`):** segundo emissor | 
| `Offset: 242` | `5` — 16-QAM $3/4$ ($36\text{ Mbit/s}$) | $1428$ | $80$ | $-2{,}33$ | $-180{,}0\text{ kHz}$ | **Falso positivo de ruído:** SNR negativa e CFO anómalo; passou a paridade por acaso | 

*Tabela 6: Análise dos eventos de descodificação do campo `SIGNAL` capturados no Canal 52 (*$5{,}26\text{ GHz}$*).*

#### Observações Principais do Ensaio 1

* **Taxas básicas e distinção de emissores:** As três tramas claramente válidas ocorreram a $6$**,** $12$ **e** $24\text{ Mbit/s}$, exatamente as taxas básicas obrigatórias do IEEE 802.11a. Além disso, o `frequency offset` permite distinguir osciladores diferentes no ar: os pacotes em `Offset: 0` ($+34{,}32\text{ kHz}$) e `Offset: 953` ($+34{,}15\text{ kHz}$) provêm do mesmo transmissor, enquanto `Offset: 902` ($-15{,}6\text{ Hz}$) provém de outra estação.

* **Limitação do bit único de paridade (`Offset: 242`):** Como existem $8$ códigos `RATE` válidos em $16$ possíveis e apenas $1$ bit de paridade, um falso disparo de ruído tem uma probabilidade teórica de $\frac{1}{2} \times \frac{8}{16} = 25\%$ de passar ambas as barreiras. Isto explica o registo espúrio com `snr = -2,33 dB` e `frequency offset = -180 kHz`, demonstrando porque é indispensável o **FCS (CRC-32)** na camada MAC (Week 7) para rejeitar falsos positivos residuais.

### 4.2 Ensaio 2: Monitorização de `encoding` e Validação Visual de Constelações (BPSK vs. 16-QAM)

Desativando `Debug` no `WiFi Frame Equalizer`, filtrando o `Tag Debug` por `Key Filter: "encoding"` e reduzindo o `QT GUI Constellation Sink` para $256$ **pontos**, observou-se o fluxo de etiquetas `encoding` emitidas pelo equalizador (excerto condensado de vários instantes do registo):

```
----------------------------------------------------------------------
Tag Debug: SIGNAL_TAGS
Input Stream: 00
  Offset: 69726  Source: frame_equalizer0     Key: encoding   Value: 5
  Offset: 69729  Source: frame_equalizer0     Key: encoding   Value: 0
----------------------------------------------------------------------
[...]
  Offset: 70004  Source: frame_equalizer0     Key: encoding   Value: 1
----------------------------------------------------------------------
[...]
  Offset: 70758  Source: frame_equalizer0     Key: encoding   Value: 4
----------------------------------------------------------------------
[...]
  Offset: 70917  Source: frame_equalizer0     Key: encoding   Value: 7
----------------------------------------------------------------------
[...]
  Offset: 70921  Source: frame_equalizer0     Key: encoding   Value: 2
----------------------------------------------------------------------
  Offset: 70922  Source: frame_equalizer0     Key: encoding   Value: 3
----------------------------------------------------------------------

```

Tal como demonstrado no Ensaio 1, sem o valor de `snr` visível neste modo filtrado não é possível garantir que todas as etiquetas impressas correspondam a tramas reais — entradas muito próximas em *offset* (ex.: `70921` para `70922`, separadas por apenas $1$ símbolo) ou taxas raras podem corresponder a falsos disparos de ruído que passaram a paridade por acaso. A confirmação inequívoca de receção real de modulações superiores obtém-se cruzando o Ensaio 1 com as constelações congeladas no `QT GUI Constellation Sink` (Figuras 2 e 3):

<img width="2471" height="1330" alt="vlcsnap-2026-12-06-17h15m14s339" src="https://github.com/user-attachments/assets/9fcfe28e-0f4a-4b93-a744-68750fe0a455" />

*Figura 2: Constelação de uma trama **BPSK** (`encoding: 0` ou `1`,* $6$ *ou* $9\text{ Mbit/s}$*) captada com* $256$ *pontos no Canal 52 (*$45\text{ dB}$*, `LMS`), com aglomerados compactos em* $(-1, 0)$ *e* $(+1, 0)$*.*

<img width="2046" height="662" alt="Captura de ecr� 2026-11-27 155229" src="https://github.com/user-attachments/assets/6fc7d622-309e-4e9d-9ba0-2e22e54de11a" />

*Figura 3: Constelação de uma trama **16-QAM** (`encoding: 4` ou `5`,* $24$ *ou* $36\text{ Mbit/s}$*) captada *over-the-air* no Canal 52 (*$45\text{ dB}$*, `LMS`), exibindo a grelha* $4 \times 4$ *normalizada da norma IEEE 802.11a.*

* **Validação experimental da constelação 16-QAM (Figura 3):** A grelha $4 \times 4$ alinhada nos eixos *In-phase* e *Quadrature* comprova dois factos em simultâneo:

  1. **Equalização em amplitude e fase:** A estimação de canal por subportadora a partir da LTS na versão `maint-3.10` corrige fielmente a **magnitude** $\vert{}H[i]\vert{}$ (além da fase), superando a limitação a BPSK e QPSK do protótipo original de 2013.

  2. **Comutação correta de `d_frame_mod` em `parse_signal()`:** Como o ensaio utilizou o algoritmo adaptativo **`LMS`** (`lib/equalizer/lms.cc`), o equalizador usa `d_frame_mod` em cada símbolo para decidir o ponto mais próximo da constelação e atualizar `d_H[i]`. Se `parse_signal()` não tivesse comutado `d_frame_mod` de `d_bpsk` para `d_16qam` após ler o `SIGNAL`, a atualização adaptativa teria distorcido a estimação do canal e destruído a grelha $4 \times 4$.

## Referências

1. B. Bloessl, M. Segata, C. Sommer, and F. Dressler, "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio," in *Proceedings of the Second ACM SIGCOMM Workshop on Software Radio Implementation Forum (SRIF '13)*, pp. 9–16, Aug. 2013.

2. IEEE Computer Society, *IEEE Std 802.11-2012: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications*, IEEE, 2012.

3. B. Bloessl, `gr-ieee802-11` (*branch* `maint-3.10`, ficheiros `lib/frame_equalizer_impl.cc` e `lib/equalizer/lms.cc`), Repositório GitHub. Disponível em: https://github.com/bastibl/gr-ieee802-11

## Declaração de Uso de Ferramentas de Inteligência Artificial

Em conformidade com as normas da UC de Comunicações Digitais (FEUP):

* **Ferramenta Utilizada:** Google Gemini.

* **Finalidade:** Apoio na configuração dos ensaios de diagnóstico no GNU Radio Companion (`Tag Debug` e visualização de constelações), revisão crítica da análise do código `lib/frame_equalizer_impl.cc` e dos registos experimentais, bem como simplificação e revisão da redação do relatório em Markdown.