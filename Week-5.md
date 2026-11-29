# Comunicações Digitais (CDIG) — Relatório Laboratorial: Week 5

**Tema:** Correção de Desvio de Fase, Estimação de Canal e Equalização OFDM (`WiFi Frame Equalizer`)

**Turma/Grupo:** T1/G5 | **Ano Letivo:** 2026/2027

> **Nota de continuidade:** Na **Week 4** concluíram-se a inspeção do *matched filter* (`lib/sync_long.cc`), a verificação da preservação dos dois símbolos da *Long Training Sequence* (LTS) na saída do `WiFi Sync Long` e a validação espetral na `FFT` (`window.rectangular(64)`, `Shift: Yes`). Este relatório fecha integralmente a **Week 5** do guião da UC (Secções 2.5 e 2.6 de Bloessl et al., 2013): integração do bloco `WiFi Frame Equalizer`, análise da correção de desvio de fase e estimação de canal no código C++ (`maint-3.10`) e validação experimental *over-the-air* com o ADALM-PLUTO no Canal 52 ($5{,}26\text{ GHz}$).

---

## 1. Bancada Experimental e Evolução do Fluxograma no GRC

Todas as experiências reportadas nesta semana foram conduzidas em tempo real sobre tráfego IEEE 802.11a real captado *over-the-air* com o SDR **ADALM-PLUTO** no GNU Radio Companion v3.10 (`gr-ieee802-11`, *branch* `maint-3.10`), mantendo a mesma frequência central da Week 4 (Canal 52, $5{,}26\text{ GHz}$). A Tabela 1 resume a parametrização da cadeia atualizada.

| Bloco / Etapa | Parâmetro | Valor Configurado |
| :--- | :--- | :--- |
| `PlutoSDR Source` | Canal / Frequência Central ($f_c$) | Canal 52 ($5000 + 5 \times 52 = 5{,}26\text{ GHz}$) |
| `PlutoSDR Source` | Taxa de Amostragem ($f_s$) / Largura RF | $20\text{ Msps}$ ($T_s = 50\text{ ns}$), $\text{BW} = 20\text{ MHz}$ |
| `PlutoSDR Source` | Ganho Manual RX1 | $65\text{ dB}$ (nominal inicial) $\to$ $45\text{ dB}$ (otimizado) |
| `Stream to Vector` / `FFT` | Comprimento / Janela / `Shift` | $64$ / `window.rectangular(64)` / `Yes` |
| `WiFi Frame Equalizer` | `Algorithm` | `Equalizer.LS` e `Equalizer.LMS` |
| `WiFi Frame Equalizer` | `Frequency` / `Bandwidth` | `center_freq` ($5{,}26\text{ GHz}$) / `samp_rate` ($20\text{ MHz}$) |
| `Null Sink` (porta `out`) | `Input Type` / `Vector Length` | `Byte` / $48$ (terminação temporária pré-MAC) |
| `PDU to Tagged Stream` | `Type` (ligado à porta `symbols`) | `Complex` (vetores de $48$ símbolos equalizados) |
| `QT GUI Constellation Sink` | `Number of Points` / Eixos $I, Q$ | $1024$ / $[-2, +2]$ (antes e depois do equalizador) |
| `QT GUI Vector Sink` | `Vector Size` / Eixo $x$ / Eixo $y$ | $64$ / `Start: -32`, `Step: 1` / $[0, 35]$ |

*Tabela 1: Parametrização da bancada experimental e dos blocos integrados na Week 5.*

### Arquitetura Integrada no GNU Radio Companion

A jusante da `FFT` de $64$ pontos (onde cada vetor representa as $64$ subportadoras OFDM ordenadas de $k = -32$ a $k = +31$), integrou-se a etapa de equalização e os ramos de diagnóstico visual:

- **Evolução arquitetural (`OFDM Equalize Symbols` $\to$ `WiFi Frame Equalizer`):** No artigo original de Bloessl et al. (2013), o processamento no domínio da frequência estava repartido por dois blocos sequenciais (`OFDM Equalize Symbols`, Secções 2.5–2.6, seguido de `OFDM Decode Signal`, Secção 2.7). Na versão `maint-3.10` do módulo `gr-ieee802-11`, ambos foram fundidos no bloco **`WiFi Frame Equalizer`**, que recebe vetores de $64$ complexos, corrige a fase, estima e iguala o canal, descodifica o campo `SIGNAL` e entrega vetores de $48$ *bytes* na porta `out` e os $48$ símbolos complexos equalizados na porta de mensagens `symbols`.
- **Circuitos de diagnóstico em paralelo:**
  - Ligou-se a porta `out` do `WiFi Frame Equalizer` temporariamente a um **`Null Sink`** (`Byte`, `Vector Length: 48`), uma vez que a descodificação MAC será integrada no seguinte relatório.
  - Ligou-se a porta de mensagens `symbols` a um **`PDU to Tagged Stream`** (`Complex`) seguido de um **`QT GUI Constellation Sink`** ($1024$ pontos) para inspecionar a constelação após equalização.
  - Em paralelo à saída da `FFT`, manteve-se o monitor espetral (`Complex to Mag` $\to$ `QT GUI Vector Sink`) e adicionou-se um ramo `Vector to Stream` (`Num Items: 64`, `Vector Length: 1`) $\to$ `QT GUI Constellation Sink` para confrontar diretamente os símbolos antes e depois da equalização.

A Figura 1 ilustra o fluxograma atualizado no GNU Radio Companion no final da Week 5, integrando o `WiFi Frame Equalizer`, a terminação temporária em `Null Sink` e os ramos de inspeção espetral e de constelação.

<div align="center">
  <img width="850" alt="Figura 1: Fluxograma atualizado no GNU Radio Companion para a Week 5" src="https://github.com/user-attachments/assets/d53657bf-592a-4443-b119-1c6c225cfc16" />
</div>

*Figura 1: Fluxograma do recetor IEEE 802.11a no GNU Radio Companion v3.10 na Week 5, evidenciando a integração do bloco `WiFi Frame Equalizer`, o `Null Sink` (`Vector Length: 48`) na porta `out` e a visualização da constelação via `PDU to Tagged Stream` na porta `symbols`.*

---

## 2. Correção de Desvio de Fase (Secção 2.5)

### 2.1 Porque é Necessário Corrigir a Fase?

Mesmo após a compensação grosseira (*coarse*) e fina (*fine*) do desvio de frequência da portadora (CFO) efetuada no domínio do tempo pelos blocos `WiFi Sync Short` e `WiFi Sync Long`, subsistem três fontes de erro que provocam rotações na constelação no domínio da frequência:

1. **Desvio de Frequência de Amostragem (SFO — *Sampling Frequency Offset*):** Os relógios de amostragem do emissor e do recetor não são perfeitamente sincronizados, originando um desfasamento temporal progressivo que cresce de símbolo para símbolo.
2. **Alinhamento imperfeito da janela da `FFT`:** Qualquer deslocamento temporal residual no início do símbolo OFDM traduz-se, pela propriedade de deslocamento da DFT, numa rotação de fase que varia **linearmente com o índice da subportadora $k$ (frequência)**, tal como descrito na Secção 2.5 de Bloessl et al. (2013).
3. **Desvio de Frequência Residual (RFO — *Residual Frequency Offset*):** Qualquer erro residual na estimativa inicial do CFO introduz uma rotação de fase comum (*Common Phase Error*) que gira toda a constelação progressivamente ao longo da trama.

Sem esta correção, os símbolos no plano $I/Q$ aparecem rodados em torno da origem, inviabilizando a decisão correta dos bits na desmodulação.

### 2.2 Onde e Como o Código Estima o Desvio de Fase (`lib/frame_equalizer_impl.cc`)

Na formulação original da Secção 2.5 de Bloessl et al. (2013), o desvio de fase linear com a frequência era estimado diretamente por **regressão linear sobre as $4$ subportadoras piloto**. Na versão `maint-3.10` analisada (`lib/frame_equalizer_impl.cc`, apoiada nas sequências normativas de `lib/equalizer/base.cc`), a estimação foi refinada em dois passos complementares: compensação do declive linear de SFO a partir da etiqueta de CFO e dos pilotos, seguida da remoção da fase comum residual $\beta$.

#### Passo A: Leitura da etiqueta `wifi_start` e estimativa inicial de SFO (`d_epsilon0`)

Quando o `WiFi Sync Long` sinaliza o início de uma nova trama com a *stream tag* `wifi_start` (cujo valor transporta o desvio angular $\Delta\omega_{\text{tag}} = \Delta\omega_{\text{short}} - \Delta\omega_{\text{fine}}$, em $\text{rad/amostra}$), o bloco reinicia o contador de símbolos (`d_current_symbol = 0`) e calcula a estimativa inicial do desvio relativo de amostragem $\epsilon_0$:

$$
\Delta f_{\text{CFO}} = \frac{\Delta\omega_{\text{tag}}\thinspace B}{2\pi}, \qquad \epsilon_0 = \frac{\Delta f_{\text{CFO}}}{f_c} = \frac{\Delta\omega_{\text{tag}}\thinspace B}{2\pi f_c}
$$

Esta inicialização explora o facto de, nos transceptores IEEE 802.11, o oscilador local de RF ($f_c$) e o relógio de amostragem em banda base ($f_s = B$) serem derivados do mesmo oscilador de referência a cristal, partilhando o mesmo erro relativo em *ppm*.

```cpp
// lib/frame_equalizer_impl.cc
get_tags_in_window(tags, 0, i, i + 1, pmt::string_to_symbol("wifi_start"));

// new frame
if (tags.size()) {
    d_current_symbol = 0;
    d_frame_symbols = 0;
    d_frame_mod = d_bpsk;

    d_freq_offset_from_synclong =
        pmt::to_double(tags.front().value) * d_bw / (2 * M_PI);
    d_epsilon0 = pmt::to_double(tags.front().value) * d_bw / (2 * M_PI * d_freq);
    d_er = 0;
}
```

#### Passo B: Estimação da fase comum ($\beta$) e do desvio residual ($e_r$) nos 4 pilotos

A norma IEEE 802.11a reserva $4$ subportadoras piloto nas posições $k \in \lbrace -21, -7, +7, +21 \rbrace$. Como a saída da `FFT` está centrada com `Shift: Yes` (colocando a subportadora DC $k = 0$ no índice `32`), os pilotos ocupam os índices **`11`, `25`, `39` e `53`** do vetor `current_symbol`:

$$
11 - 32 = -21, \qquad 25 - 32 = -7, \qquad 39 - 32 = +7, \qquad 53 - 32 = +21
$$

Nos dois símbolos da LTS (`d_current_symbol < 2`), as subportadoras de referência (pilotos) assumem sinais conhecidos e fixos definidos em `base::LONG` ($+1, -1, +1, +1$). No campo `SIGNAL` e nos símbolos de dados (`d_current_symbol >= 2`), os pilotos transportam a sequência BPSK fixa $[+1, +1, +1, -1]$ multiplicada por uma sequência pseudoaleatória de polaridade (sinal $+1$ ou $-1$) de período $127$ (`equalizer::base::POLARITY`), que vai alternando ao longo da trama consoante o índice do símbolo (`d_current_symbol`). É por este motivo que a sincronização do início exato da trama através da etiqueta `wifi_start` é indispensável para calcular a fase $\beta$:

```cpp
// lib/frame_equalizer_impl.cc
gr_complex p = equalizer::base::POLARITY[(d_current_symbol - 2) % 127];

double beta;
if (d_current_symbol < 2) {
    // Símbolos da LTS (polaridades em base::LONG: +1, -1, +1, +1)
    beta = arg(current_symbol[11] - current_symbol[25] + current_symbol[39] +
               current_symbol[53]);
} else {
    // Campo SIGNAL e Dados (polaridades piloto: +p, +p, +p, -p)
    beta = arg((current_symbol[11] * p) + (current_symbol[39] * p) +
               (current_symbol[25] * p) + (current_symbol[53] * -p));
}

// Erro residual por diferença de fase dos pilotos entre símbolos consecutivos
double er = arg((conj(d_prev_pilots[0]) * current_symbol[11] * p) +
                (conj(d_prev_pilots[1]) * current_symbol[25] * p) +
                (conj(d_prev_pilots[2]) * current_symbol[39] * p) +
                (conj(d_prev_pilots[3]) * current_symbol[53] * -p));

er *= d_bw / (2 * M_PI * d_freq * 80);

if (d_current_symbol >= 2) {
    double alpha = 0.1;
    d_er = (1 - alpha) * d_er + alpha * er;
}
```

Tal como na Equação 4 do artigo (CFO), o cálculo de $\beta$ e $e_r$ através do argumento da **soma complexa** dos quatro pilotos (em vez da média dos ângulos) atribui automaticamente menor peso a pilotos afetados por desvanecimento, aumentando a robustez ao ruído. O desvio residual entre símbolos consecutivos (separados por $80$ amostras, ou seja, $T_{\text{sym}} = 80/B = 4\thinspace\mu\text{s}$) é convertido em erro relativo adimensional e filtrado por média móvel exponencial ($\alpha = 0{,}1$):

$$
e_r = \frac{\Delta\phi_{\text{pilotos}} \cdot B}{2\pi\thinspace f_c \cdot 80}, \qquad d_{\text{er}}[m] = (1 - \alpha)\thinspace d_{\text{er}}[m-1] + \alpha\thinspace e_r
$$

### 2.3 Como é Corrigida a Fase e Que Valores São Alterados?

Os valores diretamente alterados são **todas as $64$ amostras complexas no domínio da frequência** do vetor `current_symbol[i]` ($i \in \lbrace 0,\dots,63 \rbrace$) à saída da `FFT`, antes de entrarem no algoritmo de equalização do canal. A correção consiste em duas rotações unitárias de fase em `general_work()`:

1. **Compensação do desvio de amostragem (aplicada antes da leitura dos pilotos):** Como um desvio relativo $\epsilon = \epsilon_0 + d_{\text{er}}$ acumula um desfasamento temporal $\Delta t_m = 80 m \epsilon T_s$ após $m$ símbolos (`d_current_symbol`), a rotação linear na subportadora $k = i - 32$, com frequência $f_k = \frac{k}{64 T_s}$, é compensada multiplicando cada amostra por:

$$
X'_m[i] = X_m[i] \cdot \exp \left( j \frac{2\pi m \cdot 80 \cdot (\epsilon_0 + d_{\text{er}}) \cdot (i - 32)}{64} \right)
$$

```cpp
// lib/frame_equalizer_impl.cc
// compensate sampling offset
for (int i = 0; i < 64; i++) {
    current_symbol[i] *= exp(gr_complex(0,
                                        2 * M_PI * d_current_symbol * 80 *
                                            (d_epsilon0 + d_er) * (i - 32) / 64));
}
```

2. **Compensação da rotação de fase comum/residual (aplicada após o cálculo de $\beta$):** Desroda todas as $64$ subportadoras pelo ângulo simétrico $-\beta$:

$$
X''_m[i] = X'_m[i] \cdot e^{-j\beta}
$$

```cpp
// lib/frame_equalizer_impl.cc
// compensate residual frequency offset
for (int i = 0; i < 64; i++) {
    current_symbol[i] *= exp(gr_complex(0, -beta));
}
```

---

## 3. Análise do Módulo de Equalização (`WiFi Frame Equalizer`, Secção 2.6)

### 3.1 O Que Faz o Bloco: Estimação de Canal e Equalização (`ls.cc` vs. `lms.cc`)

Após a correção de fase, o método `d_equalizer->equalize(...)` estima e compensa a resposta complexa em frequência do canal $H[i]$ (atenuação seletiva em amplitude e distorção de fase por multipercurso) para cada subportadora ativa.

Nos dois algoritmos avaliados — **LS** (*Least Squares*, `lib/equalizer/ls.cc`) e **LMS** (*Least Mean Squares*, `lib/equalizer/lms.cc`) — os dois primeiros símbolos OFDM recebidos (`n == 0` e `n == 1`) correspondem às duas repetições da LTS (`base::LONG` em `lib/equalizer/base.cc`, preservadas pelo `WiFi Sync Long` conforme verificado na Week 4). O bloco calcula a média das duas repetições e divide pelos valores de referência para estimar $H[i]$ nas $52$ subportadoras ativas ($\mathcal{A} = \lbrace 6,\dots,58 \rbrace \setminus \lbrace 32 \rbrace$), utilizando simultaneamente a soma e a diferença das duas repetições para estimar a Relação Sinal-Ruído (SNR):

$$
\hat{H}[i] = \frac{Y_0[i] + Y_1[i]}{2 \cdot \text{LONG}[i]}, \qquad \text{SNR}_{\text{dB}} = 10\log_{10} \left( \frac{\sum_{i \in \mathcal{A}} |Y_0[i] + Y_1[i]|^2}{2 \sum_{i \in \mathcal{A}} |Y_0[i] - Y_1[i]|^2} \right)
$$

O fator $2$ no denominador resulta de a soma reforçar coerentemente a potência do sinal por um fator $4$ ($\mathbb{E}[|Y_0 + Y_1|^2] = 4P_s + 2P_n \approx 4P_s$ em regime de SNR moderada/elevada), enquanto a diferença cancela o sinal e soma as potências de ruído independente ($\mathbb{E}[|Y_0 - Y_1|^2] = 2P_n$), resultando numa razão bruta de $2\thinspace\text{SNR}$.

```cpp
// lib/equalizer/ls.cc (inicialização idêntica em lib/equalizer/lms.cc)
if (n == 0) {
    std::memcpy(d_H, in, 64 * sizeof(gr_complex));

} else if (n == 1) {
    double signal = 0;
    double noise = 0;
    for (int i = 0; i < 64; i++) {
        if ((i == 32) || (i < 6) || (i > 58)) {
            continue;
        }
        noise += std::pow(std::abs(d_H[i] - in[i]), 2);
        signal += std::pow(std::abs(d_H[i] + in[i]), 2);
        d_H[i] += in[i];
        d_H[i] /= LONG[i] * gr_complex(2, 0);
    }

    d_snr = 10 * std::log10(signal / noise / 2);
}
```

A partir do símbolo `n >= 2`, os dois algoritmos diferem na atualização do canal ao longo da trama:

* **LS (`ls.cc`):** Mantém a estimativa inicial $\hat{H}[i]$ fixa durante toda a trama, aplicando equalização *zero-forcing* direta por subportadora:
  ```cpp
  symbols[c] = in[i] / d_H[i];
  bits[c] = mod->decision_maker(&symbols[c]);
  ```
* **LMS (`lms.cc`):** Utiliza atualização adaptativa (*decision-directed*). Após equalizar o símbolo e decidir o ponto mais próximo da constelação ($\hat{X}_m[i]$, variável `point`), atualiza $\hat{H}[i]$ símbolo a símbolo, permitindo acompanhar variações do canal em tramas mais longas:

  $$
  \hat{H}_m[i] = (1 - \alpha)\thinspace\hat{H}_{m-1}[i] + \alpha\thinspace\frac{Y_m[i]}{\hat{X}_m[i]}
  $$

  ```cpp
  symbols[c] = in[i] / d_H[i];
  bits[c] = mod->decision_maker(&symbols[c]);
  gr_complex point;
  mod->map_to_points(bits[c], &point);
  d_H[i] = gr_complex(1 - alpha, 0) * d_H[i] +
           gr_complex(alpha, 0) * in[i] / point;
  ```

### 3.2 Porque Estava a Implementação do Artigo Limitada a BPSK e QPSK?

Em modulações puramente de fase (**BPSK** e **QPSK**), todos os pontos da constelação encontram-se à mesma distância da origem, pelo que a informação reside apenas no ângulo (fase) do símbolo. Em contraste, nas modulações **16-QAM** e **64-QAM**, a **magnitude (amplitude)** da subportadora também codifica bits, tornando indispensável uma estimação rigorosa da resposta em amplitude $\lvert H[i] \rvert$.

Na implementação original descrita na Secção 2.6 de Bloessl et al. (2013), o `Sync Long` descartava a LTS e o equalizador assumia uma resposta em magnitude analítica fixa com forma de $\text{sinc}$ para compensar não-linearidades dos filtros de hardware. Como os autores verificaram experimentalmente que esse perfil variava consoante o transmissor utilizado, a correção em amplitude era insuficiente para 16-QAM e 64-QAM, restringindo o recetor a BPSK e QPSK. A Tabela 2 contrasta essa implementação original com a versão `maint-3.10` utilizada no laboratório.

| Aspeto | Artigo de 2013 (Secções 2.5–2.6) | Implementação Real (`maint-3.10`) |
| :--- | :--- | :--- |
| **Arquitetura de blocos** | Dois blocos distintos: `OFDM Equalize Symbols` e `OFDM Decode Signal`. | Bloco unificado `WiFi Frame Equalizer` (`lib/frame_equalizer_impl.cc`). |
| **Correção de fase** | Regressão linear direta sobre as $4$ subportadoras piloto em cada símbolo. | Compensação de SFO ($\epsilon_0 + d_{\text{er}}$) linear em $k$ + desrotação de fase comum $-\beta$ pelos $4$ pilotos. |
| **Estimação de canal $H[i]$** | Perfil fixo em magnitude com forma $\text{sinc}$ (sem LTS no equalizador). | Estimação individual por subportadora via $2$ símbolos da LTS, com algoritmos `LS`, `LMS`, `STA` e `Comb`. |
| **Modulações suportadas** | Limitado a **BPSK** e **QPSK** (apenas decisão por fase). | Suporte completo a **BPSK**, **QPSK**, **16-QAM** e **64-QAM** (`d_bpsk`, `d_qpsk`, `d_16qam`, `d_64qam`). |

*Tabela 2: Contraste técnico entre a arquitetura de Bloessl et al. (2013) e o código-fonte `maint-3.10` analisado na Week 5.*

### 3.3 Outras Funções Desempenhadas pelo Bloco

Em conformidade com a Secção 2.6 do artigo e com o código `maint-3.10`, além da correção de fase e da equalização do canal, o bloco desempenha ainda as seguintes funções:

1. **Filtragem de subportadoras ($64 \to 48$, Secção 2.6 do artigo):** Descarta as $16$ subportadoras que não transportam dados úteis, reduzindo o vetor de $64$ para $48$ elementos (justificando `Vector Length: 48` na saída):
   ```cpp
   // lib/equalizer/ls.cc e lib/equalizer/lms.cc
   if ((i == 11) || (i == 25) || (i == 32) || (i == 39) || (i == 53) ||
       (i < 6) || (i > 58)) {
       continue;
   }
   ```
   * **$11$ subportadoras de guarda:** `i < 6` ($k \in [-32, -27]$, $6$ *bins*) e `i > 58` ($k \in [+27, +31]$, $5$ *bins*);
   * **$1$ subportadora DC nula:** `i == 32` ($k = 0$), perfazendo com as bandas de guarda as $12$ subportadoras nulas da norma;
   * **$4$ subportadoras piloto:** `i == 11, 25, 39, 53` ($k \in \lbrace -21, -7, +7, +21 \rbrace$).
2. **Descodificação do campo `SIGNAL` (incorporada em `maint-3.10`):** No símbolo `d_current_symbol == 2`, a função `decode_signal_field()` efetua o *de-interleaving* e a descodificação convolucional (BPSK $1/2$) do cabeçalho físico (Secção 2.7 do artigo, a aprofundar no seguinte relatório), valida a paridade, configura o esquema de modulação (`d_frame_mod`) e o comprimento da trama (`d_frame_bytes`), e anexa *stream tags* (`frame bytes`, `encoding`, `snr`, `csi`, `beta`, `frequency offset`) para o bloco `WiFi Decode MAC`.
3. **Publicação de símbolos equalizados:** Para cada símbolo de dados (`d_current_symbol > 2`), publica um vetor PDU de $48$ complexos na porta `symbols` para monitorização da constelação.

---

## 4. Resultados Experimentais e Análise de Desempenho

As capturas foram obtidas em tempo real no **Canal 52 ($5{,}26\text{ GHz}$, $f_s = 20\text{ Msps}$)**, recebendo tramas Wi-Fi reais *over-the-air* (predominantemente *Beacons* e tramas de gestão/controlo moduladas em BPSK $1/2$).

### 4.1 Espetro OFDM e Constelação Equalizada com LS (Ganho $65\text{ dB}$)

As Figuras 2 e 3 ilustram o funcionamento do recetor com o algoritmo `Equalizer.LS` e ganho manual RX1 inicial de $65\text{ dB}$.

<div align="center">
  <img width="850" alt="Figura 2: Espetro OFDM ativo e constelação LS a 65 dB" src="https://github.com/user-attachments/assets/8f1fe057-dbe6-41ee-b290-fa5af6d7e4e5" />
</div>

*Figura 2: Espetro OFDM ativo à saída da `FFT` (topo) e constelação após `WiFi Frame Equalizer` com algoritmo `LS` e ganho de 65 dB no Canal 52 (base).*

<div align="center">
  <img width="850" alt="Figura 3: Constelação BPSK limpa com LS a 65 dB" src="https://github.com/user-attachments/assets/93a0f741-0d48-455e-b559-8a31a4309e17" />
</div>

*Figura 3: Intervalo de silêncio entre tramas no `Vector Sink` (topo) e constelação BPSK com menor dispersão acumulada no `Constellation Sink` usando `LS` a 65 dB (base).*

* **Validação espetral (Figura 2, topo):** Confirma a máscara física do símbolo OFDM 802.11a — amplitude reduzida nas $11$ subportadoras de guarda ($k \in [-32, -27]$ e $[+27, +31]$), vale pronunciado na subportadora DC ($k = 0$, $\approx 2{,}5$) e forte seletividade em frequência nas $52$ subportadoras ativas (picos de $\approx 16{,}8$ em $k = +3$ e $\approx 13{,}8$ em $k = -16$, contrastando com desvanecimentos de $\approx 1{,}5$ em $k = -9$ e $\approx 2{,}8$ em $k = +15$).
* **Recuperação de fase e amplitude (Figuras 2 e 3, base):** Os pontos equalizados formam dois aglomerados BPSK centrados em $(-1, 0)$ e $(+1, 0)$ e alinhados horizontalmente sobre o eixo real (*Quadrature* $\approx 0$), confirmando a eficácia da correção de fase. Na Figura 2 observa-se maior dispersão e alguns pontos periféricos — como $(1{,}1518;\thinspace 0{,}5111)$ —, enquanto na Figura 3, captada após uma trama com melhor relação sinal-ruído (enquanto o `Vector Sink` já exibia o intervalo de silêncio devido à retenção de $1024$ pontos no `Constellation Sink`), os dois aglomerados surgem claramente mais definidos.

### 4.2 Comparação Direta: Antes versus Depois do Equalizador

A Figura 4 confronta em simultâneo os símbolos complexos imediatamente à saída da `FFT` (topo) com os símbolos publicados na porta `symbols` do `WiFi Frame Equalizer` (base).

<div align="center">
  <img width="850" alt="Figura 4: Comparação antes e depois do equalizador" src="https://github.com/user-attachments/assets/52725381-83ce-46a4-94c3-dce459706fb3" />
</div>

*Figura 4: Comparação direta no plano I/Q: saída bruta da `FFT` via `Vector to Stream` antes da equalização (topo) versus saída `symbols` após o `WiFi Frame Equalizer` (base).*

* **Antes do equalizador (topo):** O gráfico desenha continuamente todas as $64$ subportadoras (incluindo ruído térmico entre pacotes, DC e bandas de guarda), exibindo uma nuvem concentrada em torno da origem $(0, 0)$ (aproximadamente em $[-0{,}25, +0{,}25]$) nos intervalos de silêncio e símbolos sem normalização nem alinhamento de fase durante as rajadas.
* **Depois do equalizador (base):** Apenas os $48$ símbolos de dados pertencentes a tramas sincronizadas com cabeçalho `SIGNAL` válido são publicados, já normalizados em amplitude e alinhados em fase em $(-1, 0)$ e $(+1, 0)$.

### 4.3 Avaliação do Algoritmo Adaptativo LMS (Ganho $65\text{ dB}$)

Substituiu-se o algoritmo do equalizador de `Equalizer.LS` para `Equalizer.LMS`, mantendo o ganho em $65\text{ dB}$ (Figura 5).

<div align="center">
  <img width="850" alt="Figura 5: Espetro OFDM e constelação com algoritmo LMS a 65 dB" src="https://github.com/user-attachments/assets/9358efca-6e2b-45ee-a428-726acfb439e4" />
</div>

*Figura 5: Espetro OFDM ativo (topo, evidenciando nulo DC acentuado de cerca de 0,4 e bandas de guarda bem recortadas) e constelação BPSK equalizada com `Equalizer.LMS` a 65 dB (base).*

O espetro superior exibe um recorte muito nítido da máscara OFDM (bandas de guarda entre $\approx 0{,}5$ e $1{,}8$, nulo DC profundo de $\approx 0{,}4$ em $k = 0$ e subportadoras ativas até $\approx 10{,}3$ em $k = +25$). Na constelação inferior, o algoritmo **LMS** apresenta dois aglomerados estáveis em $(-1, 0)$ e $(+1, 0)$ com desempenho visual muito semelhante ao **LS**, o que é fisicamente esperado num ambiente *indoor* estacionário com tramas curtas de gestão, cuja duração é muito inferior ao tempo de coerência do canal.

### 4.4 Variação de Ganho Manual ($65\text{ dB} \to 45\text{ dB}$) e Observações Físicas

Durante os testes a $65\text{ dB}$ notou-se que, ao encostar o dedo à antena de receção (RX), os pontos da constelação ficavam mais concentrados. Este comportamento indicou que o ganho de **$65\text{ dB}$** era demasiado elevado para a potência incidente de pontos de acesso próximos, aproximando o *front-end* RF / ADC do ADALM-PLUTO da zona de saturação/compressão (a atenuação introduzida pelo contacto devolvia o recetor à região linear).

Para validar esta hipótese de forma controlada (contribuindo também para o estudo paramétrico do ganho previsto na avaliação da UC), reduziu-se o `Manual Gain (RX1)` de **$65\text{ dB}$** para **$45\text{ dB}$** sem tocar na antena (Figura 6).

<div align="center">
  <img width="850" alt="Figura 6: Constelação BPSK compacta com ganho manual de 45 dB" src="https://github.com/user-attachments/assets/a8709269-3ba1-4350-999f-97e155dd3a3a" />
</div>

*Figura 6: Efeito da redução do ganho manual RX1 para 45 dB no Canal 52: constelação BPSK altamente concentrada em (-1, 0) e (+1, 0) na base (com intervalo de silêncio no `Vector Sink` no topo).*

* **Otimização do ganho ($45\text{ dB}$):** A redução de $20\text{ dB}$ eliminou a compressão no *front-end*, diminuindo drasticamente a dispersão dos símbolos (aglomerados compactos em torno de $(-1, 0)$ e $(+1, 0)$, confinados a cerca de $\pm 0{,}15$). Este valor de ganho será adotado como referência para a Week 6, maximizando a margem de ruído antes da descodificação Viterbi e verificação do *checksum* (FCS).
* **Nota física (receção sem antena):** Confirmou-se ainda que, mesmo desconectando fisicamente a antena RX, o sistema continua a captar atividade esporádica. A $f_c = 5{,}26\text{ GHz}$, o comprimento de onda no espaço livre é curto ($\lambda = c/f_c \approx 5{,}70\text{ cm}$), permitindo que o próprio conector SMA e as pistas RF da placa atuem como elementos radiantes para transmissores próximos; adicionalmente, o `Vector Sink` atualiza continuamente o piso de ruído interno e o `Constellation Sink` retém os últimos $1024$ pontos até receber novas tramas.

### 4.5 Síntese Comparativa dos Ensaios

A Tabela 3 resume o impacto de cada configuração experimental sobre a qualidade da constelação recebida.

| Configuração Testada | Ganho RX1 | Algoritmo | Aspeto da Constelação $I/Q$ | Interpretação Física / Técnica |
| :--- | :---: | :---: | :--- | :--- |
| Pré-equalizador (`FFT` $\to$ `Vector to Stream`, Fig. 4) | $65\text{ dB}$ | — | Nuvem em $(0, 0)$ entre tramas; símbolos não normalizados | Inclui ruído, DC e guarda; sem correção de fase nem ganho |
| `WiFi Frame Equalizer` (Fig. 2–3) | $65\text{ dB}$ | `LS` | Polos BPSK em $(\pm 1, 0)$ alinhados, com dispersão moderada | Correção de fase eficaz; ligeira compressão no ADC a $65\text{ dB}$ |
| `WiFi Frame Equalizer` (Fig. 5) | $65\text{ dB}$ | `LMS` | Polos BPSK em $(\pm 1, 0)$ estáveis, idênticos ao `LS` | Canal estacionário durante tramas curtas (*Beacons*) |
| `WiFi Frame Equalizer` (Fig. 6) | $45\text{ dB}$ | `LS` / `LMS` | Aglomerados BPSK altamente compactos ($\approx \pm 0{,}15$) | Operação na região linear do ADALM-PLUTO (sem saturação) |

*Tabela 3: Síntese comparativa das configurações experimentais avaliadas na Week 5 (Canal 52, 5,26 GHz).*

---

## Referências

1. B. Bloessl, M. Segata, C. Sommer, and F. Dressler, "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio," in *Proceedings of the Second ACM SIGCOMM Workshop on Software Radio Implementation Forum (SRIF '13)*, pp. 9–16, Aug. 2013.
2. IEEE Computer Society, *IEEE Std 802.11-2012: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications*, IEEE, 2012.
3. B. Bloessl, `gr-ieee802-11` (*branch* `maint-3.10`, ficheiros `lib/frame_equalizer_impl.cc`, `lib/equalizer/ls.cc`, `lib/equalizer/lms.cc` e `lib/equalizer/base.cc`), Repositório GitHub. Disponível em: https://github.com/bastibl/gr-ieee802-11

---

## Declaração de Uso de Ferramentas de Inteligência Artificial

Em conformidade com as normas da UC de Comunicações Digitais (FEUP):

* **Ferramenta Utilizada:** Google Gemini.
* **Finalidade:** Apoio na discussão conceptual sobre os mecanismos de correção de fase e equalização no `gr-ieee802-11`, revisão crítica da interpretação dos resultados experimentais obtidos no ADALM-PLUTO, bem como melhoria da redação e formatação do relatório em Markdown.