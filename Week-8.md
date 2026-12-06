# Comunicações Digitais (CDIG) — Relatório Laboratorial: Week 8 (Relatório Final)

**Tema:** Descodificação Convolucional de Viterbi, *Depuncturing*, Saída em Tempo Real via `Socket PDU` e Interoperabilidade Multi-Banda ($5\text{ GHz}$ IEEE 802.11a vs. $2{,}4\text{ GHz}$ IEEE 802.11g ERP-OFDM)

**Turma/Grupo:** T1/G5 | **Ano Letivo:** 2026/2027

> **Nota de continuidade:** Na **Week 7** validou-se a cadeia da camada MAC (`WiFi Decode MAC`, `WiFi Parse MAC`, `Wireshark Connector` e `File Sink` via *named pipe* `/tmp/wifi.pcap`), comprovando a eliminação de falsos positivos através do CRC-32 (`558161692`), a remoção dos $4\text{ B}$ de FCS, o encapsulamento *Radiotap* ($+17\text{ B}$) e a recuperação integral de *Beacons* completos em regime de produção sem *debug*. Este relatório final conclui o guião da **Week 8** (`80211aRxGuide.pdf`) e o estudo do artigo de Bloessl et al. (2013): fecha-se a **Secção 2.8 (*Decoding*)** com a análise detalhada do ***depuncturing*** ($1/2$, $2/3$ e $3/4$), do **descodificador convolucional de Viterbi** ($K = 7$, aceleração SIMD/SSE2 em substituição da biblioteca externa `IT++`) e do bloco final **`Socket PDU` (*Output*)**; e valida-se experimentalmente a **Secção 3 (*Interoperability*)** com pontos de acesso reais a $20\text{ Msps}$ sem *overruns*, comparando a banda de **$5\text{ GHz}$ (IEEE 802.11a)** com a banda de **$2{,}4\text{ GHz}$ (IEEE 802.11g ERP-OFDM)**.

---

## 1. Bancada Experimental e Configuração no GRC

Mantendo o *front-end* RF **ADALM-PLUTO** já otimizado nas semanas anteriores no GNU Radio Companion v3.10 (`gr-ieee802-11`, *branch* `maint-3.10`) com ganho manual RX1 de $45\text{ dB}$, taxa de amostragem $f_s = 20\text{ Msps}$ e equalizador adaptativo `Equalizer.LMS`, o fluxograma final da Week 8 (Figura 1) integra dois mecanismos complementares de saída de tramas MAC validadas: a difusão em tempo real por *socket* UDP (`Socket PDU`) e a gravação direta em ficheiros PCAP em disco (`week8_5ghz.pcap` e `week8_24ghz.pcap`). A Tabela 1 resume os parâmetros configurados nesta fase final.

| Bloco / Etapa | Parâmetro | Valor Configurado | Finalidade Experimental |
| :--- | :--- | :--- | :--- |
| `PlutoSDR Source` | `LO Frequency` / `Sample Rate` / `Gain` | `center_freq` ($5{,}26\text{ GHz}$ ou $2{,}412\text{ GHz}$) / $20\text{ Msps}$ / $45\text{ dB}$ | Aquisição linear RF multi-banda a $20\text{ MHz}$ de largura de banda |
| `WiFi Frame Equalizer` | `Algorithm` / `Frequency` / `Bandwidth` | `Equalizer.LMS` / `center_freq` / $20\text{ MHz}$ | Sincronização de frequência com a variável `center_freq` do fluxograma |
| `WiFi Decode MAC` | `Log` / `Debug` | `Disable` / `Disable` | Descodificação em tempo real a $20\text{ Msps}$ sem sobrecarga de I/O |
| `Socket PDU` | `Type` / `Host` / `Port` / `MTU` | `UDP Server` / `127.0.0.1` / `12345` / `10k` | Envio de datagramas UDP com os *bytes* puros da camada MAC (sem FCS nem *Radiotap*) |
| `Wireshark Connector` | `Technology` / `Debug` | `WiFi` / `Disable` | Adição do cabeçalho *Radiotap* ($+17\text{ B}$) e formatação PCAP |
| `File Sink` | `File` / `Unbuffered` / `Append file` | `week8_5ghz.pcap` / `week8_24ghz.pcap` / `On` / `Overwrite` | Gravação direta e contínua em disco para análise estatística no Wireshark |

*Tabela 1: Parametrização da bancada experimental no GNU Radio Companion v3.10 para os ensaios finais da Week 8.*

### Arquitetura de Saída e Nota Metodológica Multi-Banda

* **Saída em tempo real via `Socket PDU` (`UDP Server`):** O bloco `Socket PDU` (`Type: UDP Server`, `Host: 127.0.0.1`, `Port: 12345`, `MTU: 10k`) liga diretamente à porta assíncrona `out` do `WiFi Decode MAC`. Como não passa pelo `Wireshark Connector`, cada datagrama UDP emitido transporta exclusivamente os ***bytes* puros da camada MAC** (já sem os $4\text{ B}$ de FCS removidos pelo `WiFi Decode MAC` e sem o cabeçalho *Radiotap* de $17\text{ B}$). Por operar em modo `UDP Server` (protocolo sem ligação), o bloco aguarda a receção de um primeiro datagrama de registo enviado pelo cliente (`nc -u 127.0.0.1 12345`) para memorizar o endereço IP e porta de origem do cliente de destino, iniciando então o reencaminhamento em tempo real de todas as PDUs válidas.
* **Gravação direta em disco (`File Sink`) e sincronização de frequência:** Em paralelo, a cadeia `WiFi Parse MAC` $\to$ `Wireshark Connector` $\to$ `File Sink` (`Unbuffered: On`, `Append file: Overwrite`) grava integralmente em disco os ficheiros `week8_5ghz.pcap` e `week8_24ghz.pcap`, enquanto o parâmetro `Frequency` do `WiFi Frame Equalizer` está associado à variável global `center_freq` para manter a coerência dos metadados de frequência nominal e estimação de desvio em ambas as bandas.
* **Nota metodológica ($5\text{ GHz}$ vs. $2{,}4\text{ GHz}$):** Para a realização da captura na banda de $2{,}4\text{ GHz}$ (`week8_24ghz.pcap`), **não foi necessária qualquer alteração estrutural no fluxograma da Figura 1**; alterou-se exclusivamente a variável `center_freq` para a banda de $2{,}4\text{ GHz}$ (mantendo `samp_rate = 20M` e o ganho RX1 de $45\text{ dB}$) e o caminho do ficheiro de saída no `File Sink`.

<div align="center">
  <img width="850" alt="Figura 1: Fluxograma final do recetor IEEE 802.11a/g no GNU Radio Companion para a Week 8" src="flowgraph8.png" />
</div>

*Figura 1: Fluxograma completo do recetor IEEE 802.11a/g no GNU Radio Companion v3.10 para a Week 8, evidenciando a ligação da porta `out` do `WiFi Decode MAC` ao bloco `Socket PDU` (`UDP Server`, `127.0.0.1:12345`, `MTU: 10k`), o ramo de gravação direta em disco (`Wireshark Connector` $\to$ `File Sink`, `Unbuffered: On`) e a parametrização dinâmica de `center_freq` no `PlutoSDR Source` e no `WiFi Frame Equalizer`.*

---

## 2. Descodificação Convolucional, *Depuncturing* e *Output* (Secção 2.8 + Código C++)

Para concluir a Secção 2.8 de Bloessl et al. (2013), analisaram-se os ficheiros `lib/viterbi_decoder/base.cc` e `lib/viterbi_decoder/viterbi_decoder_x86.cc` da *branch* `maint-3.10`. Enquanto o protótipo original de 2013 delegava o *depuncturing* e a descodificação convolucional na biblioteca externa `IT++`, a implementação atual substitui totalmente a `IT++` por um **descodificador de Viterbi nativo com aceleração SIMD/SSE2** (baseado no código de Phil Karn / Matt Ettus com otimização SSE2 de Bogdan Diaconescu), operando sobre decisões rígidas (*hard-decision*: bits $0$ e $1$) em registos vetoriais `__m128i` de $128\text{ bits}$ ($16\text{ bytes}$ processados em paralelo). Esta arquitetura elimina o gargalo computacional e garante descodificação em tempo real a $20\text{ Msps}$ sem *overruns*.

### 2.1 Parâmetros do Código Convolucional, *Depuncturing* e Profundidade de *Traceback*

A norma IEEE 802.11a/g utiliza um código convolucional de taxa $R = 1/2$ e comprimento de constrangimento $K = 7$, o que define uma treliça com $2^{K-1} = 64$ estados. Em `viterbi_chunks_init_sse2()`, os polinómios geradores normativos $g_0 = 133_8$ e $g_1 = 171_8$ são definidos em ordem invertida de bits como `int polys[2] = { 0x6d, 0x4f }` ($0\text{x6d} = 1101101_2$ e $0\text{x4f} = 1001111_2$), utilizando a tabela de paridade `PARTAB[256]` (em `base.cc`) para pré-calcular a tabela de métricas de ramo `d_branchtab27_sse2` na inicialização.

Para suportar as taxas de codificação $2/3$ e $3/4$, o transmissor suprime (*puncturing*) bits codificados segundo máscaras periódicas fixas. A Tabela 2 sintetiza as três taxas normativas, os respetivos padrões de *puncturing*, o parâmetro `d_k` e a profundidade de *traceback* (`d_ntraceback`) configurada em `base.cc`.

| Taxa de Código ($R$) | Esquemas MCS Aplicáveis | Padrão `PUNCTURE_*` | `d_k` | `d_ntraceback` (*bytes* / bits) | Operação em `base::depuncture()` |
| :---: | :--- | :--- | :---: | :---: | :--- |
| **$1/2$** | BPSK $1/2$, QPSK $1/2$, 16-QAM $1/2$ | `PUNCTURE_1_2 = { 1, 1 }` | $1$ | $5\text{ B}$ ($40\text{ bits}$) | Devolve `in` diretamente (custo zero) |
| **$2/3$** | 64-QAM $2/3$ | `PUNCTURE_2_3 = { 1, 1, 1, 0 }` | $2$ | $9\text{ B}$ ($72\text{ bits}$) | Insere o valor especial `2` nas posições `0` |
| **$3/4$** | BPSK $3/4$, QPSK $3/4$, 16-QAM $3/4$, 64-QAM $3/4$ | `PUNCTURE_3_4 = { 1, 1, 1, 0, 0, 1 }` | $3$ | $10\text{ B}$ ($80\text{ bits}$) | Insere o valor especial `2` nas posições `0` |

*Tabela 2: Padrões de puncturing, parâmetro `d_k` e profundidade de traceback (`d_ntraceback`) implementados em `lib/viterbi_decoder/base.cc`.*

* **Justificação do aumento de `d_ntraceback` com *puncturing*:** Como o *puncturing* remove bits de redundância do sinal transmitido, a distância livre efetiva do código diminui e os caminhos concorrentes na treliça de $64$ estados demoram mais transições a convergir num único caminho sobrevivente. Por essa razão, a janela de *traceback* aumenta de $5\text{ bytes}$ ($40\text{ bits} \approx 5{,}7K$) na taxa $1/2$ para $9\text{ bytes}$ ($72\text{ bits}$) na taxa $2/3$ e $10\text{ bytes}$ ($80\text{ bits}$) na taxa $3/4$.
* **Inserção do valor sentinela `2` (*erasure*) em `base::depuncture()`:** Conforme ilustrado no excerto de `base.cc` abaixo, na taxa $1/2$ (`d_ntraceback == 5`) a função evita qualquer cópia de memória devolvendo o ponteiro original `in`. Nas taxas $2/3$ e $3/4$, sempre que a máscara `d_depuncture_pattern[count % (2 * d_k)]` vale `0`, o recetor insere o valor sentinela **`2`** (posição neutra / *erasure*) no vetor `d_depunctured`, preservando os bits recebidos (`0` ou `1`) nas posições marcadas com `1`.

```cpp
// lib/viterbi_decoder/base.cc
const unsigned char base::PUNCTURE_1_2[2] = { 1, 1 };
const unsigned char base::PUNCTURE_2_3[4] = { 1, 1, 1, 0 };
const unsigned char base::PUNCTURE_3_4[6] = { 1, 1, 1, 0, 0, 1 };

uint8_t* base::depuncture(uint8_t* in)
{
    int n_cbps = d_ofdm->n_cbps;
    if (d_ntraceback == 5) {
        return in; // Taxa 1/2: sem depuncturing
    }
    uint8_t* depunctured = d_depunctured;
    int count = 0;
    for (int i = 0; i < d_frame->n_sym; i++) {
        for (int k = 0; k < n_cbps; k++) {
            while (d_depuncture_pattern[count % (2 * d_k)] == 0) {
                depunctured[count++] = 2; // Valor neutro (erasure)
            }
            depunctured[count++] = in[i * n_cbps + k];
            while (d_depuncture_pattern[count % (2 * d_k)] == 0) {
                depunctured[count++] = 2;
            }
        }
    }
    return depunctured;
}
```

### 2.2 Operação *Butterfly* ACS em SSE2 e Tratamento Neutro do Sentinela `2`

Em `lib/viterbi_decoder/viterbi_decoder_x86.cc`, a função `viterbi_butterfly2_sse2()` processa $4$ símbolos codificados ($2$ passos da treliça) por chamada, executando a operação *Add-Compare-Select* (ACS) sobre os $64$ estados em paralelo mediante intrínsecos SSE2 (`_mm_xor_si128`, `_mm_add_epi8`, `_mm_cmpgt_epi8`). Quando um dos símbolos de entrada corresponde ao valor sentinela(especial) `2` inserido pelo *depuncturing*, o cálculo da métrica de ramo ignora o bit apagado — computando o *XOR* apenas com o outro símbolo válido — de modo que um bit suprimido no transmissor nunca penalize nem favoreça artificialmente qualquer ramo da treliça:

```cpp
// lib/viterbi_decoder/viterbi_decoder_x86.cc (viterbi_butterfly2_sse2)
if (symbols[0] == 2) {
    metsvm = _mm_xor_si128(d_branchtab27_sse2[1].v[i], sym1v);
    metsv = _mm_sub_epi8(_mm_set1_epi8(1), metsvm);
} else if (symbols[1] == 2) {
    metsvm = _mm_xor_si128(d_branchtab27_sse2[0].v[i], sym0v);
    metsv = _mm_sub_epi8(_mm_set1_epi8(1), metsvm);
} else {
    metsvm = _mm_add_epi8(_mm_xor_si128(d_branchtab27_sse2[0].v[i], sym0v),
                          _mm_xor_si128(d_branchtab27_sse2[1].v[i], sym1v));
    metsv = _mm_sub_epi8(_mm_set1_epi8(2), metsvm);
}
```

### 2.3 *Traceback* Circular e Prevenção de *Overflow* em Tramas Longas

A cada $8$ bits de informação ($16$ símbolos codificados), `viterbi_get_output_sse2()` regista os caminhos sobreviventes num *buffer* circular de profundidade `d_ntraceback`, identifica o estado com maior métrica acumulada (`bestmetric`) entre os $64$ estados e recua `ntraceback - 1` posições no *buffer* circular para extrair o *byte* descodificado (`*outbuf`).

Como as métricas acumuladas são armazenadas em inteiros de **$8\text{ bits}$** (condição necessária para processar $16$ estados em simultâneo por registo `__m128i`), a acumulação contínua ao longo de tramas longas — como *Beacons* de $406\text{ B}$ ($3\,248\text{ bits}$) — provocaria rapidamente *overflow* dos contadores. Para impedir este problema sem perder precisão, a função subtrai a métrica mínima (`minmetric`) a todos os $64$ estados no final de cada *byte* extraído:

```cpp
// Normalização de métricas de 8 bits em viterbi_get_output_sse2()
mm0[i] = _mm_sub_epi8(mm0[i], _mm_set1_epi8(minmetric));
```

Esta normalização preserva intactas todas as diferenças relativas entre caminhos concorrentes e assegura estabilidade numérica para tramas de qualquer comprimento normativo até ao máximo IEEE 802.11.

### 2.4 *Output* — Funcionamento do Bloco `Socket PDU` (`UDP Server`)

Conforme descrito na Secção 2.8 de Bloessl et al. (2013), o bloco `Socket PDU` constitui o *endpoint* modular do recetor, convertendo cada mensagem assíncrona (PDU) produzida pelo `WiFi Decode MAC` num datagrama UDP entregue a aplicações externas (como `netcat`, *scripts* Python ou analisadores personalizados). Esta interface desacopla o processamento de sinal em tempo real no GNU Radio da análise de camadas superiores, permitindo inspecionar o fluxo de *bytes* MAC em tempo real sem interferir na *pipeline* de $20\text{ Msps}$.

---

## 3. Resultados Experimentais e Análise Crítica

### 3.1 Ensaio 1 — Saída em Tempo Real via `Socket PDU` (`nc -u 127.0.0.1 12345`)

Com o fluxograma da Figura 1 em execução no Canal 52 ($5{,}26\text{ GHz}$), estabeleceu-se a receção em tempo real dos datagramas UDP através do comando `nc -u 127.0.0.1 12345 | stdbuf -o0 xxd` (ficheiro de registo `nc u.txt`). O excerto abaixo apresenta uma amostra real do *hex dump* contínuo obtido no terminal, onde se identificam diretamente os cabeçalhos MAC sem FCS nem *Radiotap*:

```text
santi@AcerSwift:/mnt/c/Users/santi/1MEEC1/CDIG$ nc -u 127.0.0.1 12345 | stdbuf -o0 xxd

00000000: c811 3c00 d878 7fde 4a01 464a 8299 015e  ..<..x..J.FJ...^  [QoS Null, 26 B]
00000010: d878 7fde 4a01 a0c2 0600 4801 3c00 d878  .x..J.....H.<..x  [Null function, 24 B]
00000020: 7fde 4a01 5cfb 3acc 9653 d878 7fde 4a01  ..J.\.:..S.x..J.
00000030: 708b ...
00000070: ...                      30c3 0600 9400  ...^.x..J.0.....  [Block Ack, 28 B]
00000080: 0000 464a 8299 015e d878 7fde 4a01 0400  ..FJ...^.x..J...
00000090: e0d5 0300 0000 0000 0000 ...
00000130: ...                      5400 6400 ffff  p.........T.d...  [VHT NDP Ann., 25 B]
00000140: ffff ffff d878 7fde 4a01 620c 0090 3a00  .....x..J.b...:.
00000150: 0000 3a ...
```

Ao longo da captura completa via `Socket PDU`, foram recebidos e validados todos os tipos principais de tramas IEEE 802.11 em formato MAC puro (sem os $4\text{ B}$ de FCS):

* **Tramas de controlo:** `RTS` de $16\text{ B}$ (`b400...`), `CTS` de $10\text{ B}$ (`c400...`), `ACK` de $10\text{ B}$ (`d400...`), `Block Ack` de $28\text{ B}$ (`9400...`) e `VHT NDP Announcement` (`5400...`).
* **Tramas de dados/gestão:** `Null function` de $24\text{ B}$ (`4801...` / `4811...`), `QoS Null` de $26\text{ B}$ (`c811...` / `c801...`) e **`Beacon` completo com o SSID `"MEO-WiFi"`** visível em ASCII no *dump*.
* **Superação da limitação de `CTS` da Secção 3 de Bloessl et al. (2013):** No artigo original de 2013 (Secções 2.2 e 3), o bloco `OFDM Sync Short` encaminhava um número fixo de amostras para a cadeia de descodificação após cada deteção de preâmbulo, o que fazia perder quase todas as tramas `CTS` por o recetor continuar bloqueado na janela fixa do `RTS` precedente (separado apenas por um intervalo SIFS de $16\ \mu\text{s}$). No registo integral via `Socket PDU`, observou-se a receção de **pares consecutivos `RTS` (`b400`) $\to$ `CTS` (`c400`)**, comprovando que a arquitetura `maint-3.10` — ao delimitar rigorosamente cada trama pelo número exato de símbolos $N_{\text{SYM}}$ descodificado no campo `SIGNAL` e ao rearmar imediatamente a deteção — supera de forma definitiva a limitação original reportada pelos autores.

---

### 3.2 Ensaio 2 — Interoperabilidade com AP Real 802.11a em $5\text{ GHz}$ (`week8_5ghz.pcap`)

Para validar a interoperabilidade com um ponto de acesso comercial real em $5\text{ GHz}$ (Canal 52, $f_c = 5{,}26\text{ GHz}$, $f_s = 20\text{ Msps}$), gravou-se o ficheiro `week8_5ghz.pcap` diretamente em disco e procedeu-se à sua análise completa no Wireshark (Figuras 2 a 5).

<div align="center">
  <img width="850" alt="Figura 2: Lista principal de pacotes IEEE 802.11a capturados em 5 GHz no Wireshark" src="principal5GHz.png" />
</div>

*Figura 2: Lista principal de pacotes do ficheiro `week8_5ghz.pcap` (Canal 52, $5{,}26\text{ GHz}$), evidenciando a dissecação íntegra de Beacons completos (`418 B` para `MEO-DE4A00` e `340 B` para `MEO-WiFi`), tramas `Data` multicast (`115–141 B`), `802.11 Block Ack` (`45 B`), `VHT/HE/EHT/RANGING NDP Announcement` (`38 B`) e `Null function` (`41 B`).*

<div align="center">
  <img width="850" alt="Figura 3: Estatísticas WLAN Traffic da captura em 5 GHz no Wireshark" src="WLAN_traffic5GHz.png" />
</div>

*Figura 3: Janela `WLAN Traffic` de `week8_5ghz.pcap`, mostrando a deteção simultânea dos $3$ BSSIDs do router `UbeeInteract` (`MEO-DE4A00`, `MEO-WiFi` e `<Broadcast>` oculto) com $0{,}0\%$ de retransmissões (`Retry: 0`).*

<div align="center">
  <img width="850" alt="Figura 4: Capture File Properties da captura em 5 GHz no Wireshark" src="CFP5GHz.png" />
</div>

*Figura 4: Propriedades da captura (`Capture File Properties`) de `week8_5ghz.pcap`: $203$ pacotes válidos em $105{,}909\text{ s}$ (`00:01:45`), ritmo médio de $1{,}9\text{ pps}$, tamanho médio de $170\text{ B}$ e volume total de $34\,609\text{ bytes}$ ($2\,614\text{ bits/s}$).*

<div align="center">
  <img width="850" alt="Figura 5: Protocol Hierarchy Statistics da captura em 5 GHz no Wireshark" src="hierarchy5Ghz.png" />
</div>

*Figura 5: Hierarquia de protocolos (`Protocol Hierarchy`) de `week8_5ghz.pcap`, confirmando os $203$ cabeçalhos Radiotap ($3\,451\text{ B} = 203 \times 17\text{ B}$, $10{,}0\%$), $13$ tramas `Data` ($6{,}4\%$, $921\text{ B}$) e $2$ tramas `Logical-Link Control` ($1{,}0\%$, $16\text{ B}$).*

#### Análise Quantitativa e Coexistência com Wi-Fi 7 (`802.11ax`)

* **Estabilidade a $20\text{ Msps}$:** Conforme a Figura 4 (`Capture File Properties`), o recetor captou **$203$ pacotes** com CRC-32 válido durante **$105{,}909\text{ s}$** (`00:01:45`), a um ritmo médio de **`1.9 pps`**, tamanho médio de **`170 B`** e um total de **`34 609 bytes`** (`2614 bits/s`), sem quaisquer perdas ou *overruns* de *buffer* no ADALM-PLUTO.
* **Desagregação por BSSID (`WLAN Traffic`, Figura 3):** O recetor identificou simultaneamente **$3$ BSSIDs** no ponto de acesso `UbeeInteract`, todos com **`0.0%` de retransmissões (`Retry: 0`)**:
  1. `d8:78:7f:de:4a:01` — SSID **`MEO-DE4A00`** ($38{,}2\%$): $27$ *Beacons* e $7$ *Data Pkts* (rede cifrada WPA2/CCMP).
  2. `da:78:7f:de:4a:05` — SSID **`MEO-WiFi`** ($33{,}7\%$): $28$ *Beacons* e $2$ *Data Pkts* (rede aberta, coluna `Protection` vazia).
  3. `da:78:7f:de:4a:06` — SSID **`<Broadcast>` (oculto)** ($28{,}1\%$): $21$ *Beacons* e $4$ *Data Pkts* (rede cifrada).
  No total, $76$ *Beacons* $+ 13$ *Data* $= 89$ tramas associadas diretamente aos BSSIDs; as restantes $114$ tramas correspondem a tramas de controlo (`802.11 Block Ack`, `VHT/HE/EHT/RANGING NDP Announcement`) e `Null function`.
* **Consistência na Hierarquia de Protocolos (`Protocol Hierarchy`, Figura 5):** O volume de cabeçalhos *Radiotap* é exatamente $203 \times 17\text{ B} = 3\,451\text{ B}$ ($10{,}0\%$ do total). Das $13$ tramas `Data` ($6{,}4\%$, $921\text{ B}$), exatamente **$2$ tramas** ($1{,}0\%$, $16\text{ B}$) são dissecadas até à camada **`Logical-Link Control` (LLC)** — correspondendo precisamente às $2$ tramas `Data` não cifradas da rede aberta `MEO-WiFi`, enquanto as restantes $11$ ($7$ de `MEO-DE4A00` e $4$ da rede oculta) permanecem cifradas em WPA2/CCMP.
* **Coexistência com o adaptador Wi-Fi 7 (`802.11ax` a $1\,201\text{ Mbps}$):** Embora o portátil utilizado na bancada opere em modo `802.11ax` a $1\,201\text{ Mbps}$ (MAC `58:02:05:b9:44:82` / `AzureWaveTec`), o recetor SDR IEEE 802.11a legado descodifica integralmente os *Beacons* (`418 B` e `340 B`), as tramas de controlo (`Block Ack`, `NDP Announcement`) e as tramas `Data` *multicast* (`115–141 B`). Isto ocorre porque a norma IEEE 802.11 obriga todos os pontos de acesso modernos (802.11n/ac/ax/be) a transmitir tramas de gestão, controlo e *broadcast*/*multicast* no formato ***Non-HT* (IEEE 802.11a OFDM a $20\text{ MHz}$)** no canal primário para garantir retrocompatibilidade e reserva de meio, enquanto os fluxos *unicast* 802.11ax de banda larga ($80/160\text{ MHz}$) e MIMO espacial permanecem transparentes (não descodificados) para o recetor 802.11a.

---

### 3.3 Ensaio 3 — Comparação com a Banda de $2{,}4\text{ GHz}$ / IEEE 802.11g ERP-OFDM (`week8_24ghz.pcap`)

Sintonizando apenas `center_freq` para a banda de $2{,}4\text{ GHz}$ (Canal 1, $f_c = 2{,}412\text{ GHz}$, $f_s = 20\text{ Msps}$), (sem qualquer alteração estrutural no fluxograma da Figura 1), gravou-se o ficheiro `week8_24ghz.pcap` e analisaram-se os resultados no Wireshark (Figuras 6 a 8).

<div align="center">
  <img width="850" alt="Figura 6: Lista principal de pacotes capturados na banda de 2,4 GHz no Wireshark" src="principal24GHz.png" />
</div>

*Figura 6: Lista principal de pacotes de `week8_24ghz.pcap` ($2{,}4\text{ GHz}$), composta exclusivamente por tramas `802.11 Block Ack` ($45\text{ B}$) e `Null function (No data)` ($41\text{ B}$) trocadas entre clientes exclusivos de $2{,}4\text{ GHz}$ (`AltoBeam`, `ZhenShiInfor`) e pontos de acesso vizinhos (`PTInovacao`, `TpLinkTechno`).*

<div align="center">
  <img width="850" alt="Figura 7: Capture File Properties da captura em 2,4 GHz no Wireshark" src="CFP24GHz.png" />
</div>

*Figura 7: Propriedades da captura (`Capture File Properties`) de `week8_24ghz.pcap`: $130$ pacotes válidos em $71{,}577\text{ s}$ (`00:01:11`), ritmo médio de $1{,}8\text{ pps}$, tamanho médio de $45\text{ B}$ e volume total de $5\,834\text{ bytes}$ ($652\text{ bits/s}$).*

<div align="center">
  <img width="850" alt="Figura 8: Protocol Hierarchy Statistics da captura em 2,4 GHz no Wireshark" src="hierarchy24Ghz.png" />
</div>

*Figura 8: Hierarquia de protocolos (`Protocol Hierarchy`) de `week8_24ghz.pcap`, evidenciando $130$ cabeçalhos Radiotap ($2\,210\text{ B} = 130 \times 17\text{ B}$, $37{,}9\%$) e `End Packets: 130` diretamente em `IEEE 802.11 wireless LAN` ($2\,112\text{ B}$, $36{,}2\%$), com $0$ tramas `Beacon` e $0$ tramas `LLC`.*

#### Decomposição Matemática Exata e Discussão Crítica ($5\text{ GHz}$ vs. $2{,}4\text{ GHz}$)

* **Decomposição exata da captura em $2{,}4\text{ GHz}$:** Na Figura 7 contabilizam-se $130$ pacotes num total de $5\,834\text{ bytes}$. Como a captura contém exclusivamente tramas `802.11 Block Ack` de $45\text{ B}$ ($x$) e tramas `Null function (No data)` de $41\text{ B}$ ($y$), o sistema de equações lineares determina de forma exata a composição da captura:

$$
\begin{cases}
x + y = 130 \\
45x + 41y = 5\,834
\end{cases}
\implies 4x = 5\,834 - 5\,330 = 504 \implies x = 126\text{ (`Block Ack`)}, \quad y = 4\text{ (`Null function`)}
$$

  Confirmam-se assim exatamente **$126$ tramas `Block Ack`** ($126 \times 45 = 5\,670\text{ B}$) e **$4$ tramas `Null function`** ($4 \times 41 = 164\text{ B}$), resultando no tamanho médio exato de $5\,834 / 130 = 44{,}88\text{ B} \approx 45\text{ B}$ reportado na Figura 7.

* **Porque surgem $0$ *Beacons* em $2{,}4\text{ GHz}$ (Secção 3 de Bloessl et al., 2013)?** O filtro `wlan.fc.type_subtype == 0x08` e a hierarquia de protocolos (Figura 8, `End Packets: 130`, $0$ `Beacon`, $0$ `LLC`) confirmam a ausência total de *Beacons* em $2{,}4\text{ GHz}$, em contraste direto com os $76$ *Beacons* captados em $5\text{ GHz}$. Este comportamento valida integralmente a análise da **Secção 3 de Bloessl et al. (2013)**: na banda de $2{,}4\text{ GHz}$, os pontos de acesso comerciais transmitem os seus *Beacons* com preâmbulo e modulação legada **IEEE 802.11b (DSSS/CCK a $1\text{ Mbit/s}$)** para manter retrocompatibilidade com equipamentos 802.11b. Como o nosso recetor SDR implementa exclusivamente uma camada física **OFDM pura**, ignora todas as tramas DSSS/CCK e descodifica apenas as tramas transmitidas em modo **IEEE 802.11g ERP-OFDM puro** — caso das tramas `Block Ack` e `Null function` trocadas entre dispositivos exclusivos de $2{,}4\text{ GHz}$ (`AltoBeam`, `ZhenShiInfor`) e APs vizinhos (`PTInovacao`, `TpLinkTechno`).

A Tabela 3 sintetiza a comparação quantitativa e qualitativa entre os dois ensaios multi-banda.

| Métrica / Característica | Ensaio 2 — Banda de $5\text{ GHz}$ (`week8_5ghz.pcap`) | Ensaio 3 — Banda de $2{,}4\text{ GHz}$ (`week8_24ghz.pcap`) |
| :--- | :--- | :--- |
| **Norma PHY Descodificada** | IEEE 802.11a (*Non-HT* OFDM, $20\text{ MHz}$) | IEEE 802.11g (**ERP-OFDM puro**, $20\text{ MHz}$) |
| **Duração da Captura** | $105{,}909\text{ s}$ (`00:01:45`) | $71{,}577\text{ s}$ (`00:01:11`) |
| **Pacotes Válidos (CRC-32 OK)** | **$203$ pacotes** ($1{,}9\text{ pps}$) | **$130$ pacotes** ($1{,}8\text{ pps}$) |
| **Volume Total / Débito Médio** | $34\,609\text{ B}$ ($2\,614\text{ bits/s}$) | $5\,834\text{ B}$ ($652\text{ bits/s}$) |
| **Tamanho Médio dos Pacotes** | **$170\text{ B}$** | **$45\text{ B}$** ($44{,}88\text{ B}$ exatos) |
| **Cabeçalhos *Radiotap* ($17\text{ B}$)** | $3\,451\text{ B}$ ($10{,}0\%$) | $2\,210\text{ B}$ ($37{,}9\%$) |
| **Tramas `Beacon` Captadas** | **$76$** ($3$ BSSIDs `UbeeInteract`, até $418\text{ B}$) | **$0$** (*Beacons* emitidos em 802.11b DSSS/CCK) |
| **Tramas `Data` / `LLC`** | $13$ `Data` / **$2$ `LLC`** (rede aberta `MEO-WiFi`) | $0$ `Data` / **$0$ `LLC`** |
| **Composição Principal** | *Beacons*, `Data` *multicast*, `Block Ack`, `NDP Ann.`, `Null` | **$126$ `Block Ack`** ($45\text{ B}$) + **$4$ `Null function`** ($41\text{ B}$) |
| **Estabilidade a $20\text{ Msps}$** | Sem *overruns*, `Retry: 0` ($0{,}0\%$) | Sem *overruns*, receção estável em canal congestionado |

*Tabela 3: Comparação quantitativa e funcional entre a receção em $5\text{ GHz}$ (IEEE 802.11a) e $2{,}4\text{ GHz}$ (IEEE 802.11g ERP-OFDM) com o ADALM-PLUTO a $20\text{ Msps}$.*

---

## Referências

1. B. Bloessl, M. Segata, C. Sommer, and F. Dressler, "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio," in *Proceedings of the Second ACM SIGCOMM Workshop on Software Radio Implementation Forum (SRIF '13)*, pp. 9–16, Aug. 2013.
2. IEEE Computer Society, *IEEE Std 802.11-2012: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications*, IEEE, 2012.
3. B. Bloessl, `gr-ieee802-11` (*branch* `maint-3.10`, ficheiros `lib/viterbi_decoder/base.cc` e `lib/viterbi_decoder/viterbi_decoder_x86.cc`), Repositório GitHub. Disponível em: https://github.com/bastibl/gr-ieee802-11

---

## Declaração de Uso de Ferramentas de Inteligência Artificial

Em conformidade com as normas da UC de Comunicações Digitais (FEUP):

* **Ferramenta Utilizada:** Google Gemini.
* **Finalidade:** Apoio na análise técnica do código C++ do descodificador de Viterbi SSE2 e *depuncturing* (`gr-ieee802-11`, `maint-3.10`), validação da decomposição matemática e interpretação comparativa dos ensaios de interoperabilidade em $5\text{ GHz}$ e $2{,}4\text{ GHz}$ com o ADALM-PLUTO, bem como revisão da estrutura e formatação final do relatório em Markdown compatível com GitHub Wiki.