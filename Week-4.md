# Comunicações Digitais (CDIG) — Relatório Laboratorial: Week 4

**Tema:** Análise do Código do *Matched Filter* (`WiFi Sync Long`), Alinhamento de Símbolos e Transição Tempo–Frequência (`Stream to Vector` e `FFT`)

**Turma/Grupo:** T1/G5 | **Ano Letivo:** 2026/2027

> **Nota de continuidade:** A arquitetura do bloco `WiFi Sync Long`, a compensação de desvio de frequência (CFO, Secção 2.3) e a variação experimental de `Delay` e `sync_length` foram concluídas na **Week 3**. Este relatório fecha integralmente a **Week 4** do guião (Secção 2.4 — inspeção do código C++ do *matched filter*, validação experimental no terminal e bloco `Stream to Vector`) e estende a verificação ao domínio da frequência (`FFT`), preparando a entrada na **Week 5**.

---

## 1. Bancada Experimental e Condições de Captura

Todas as experiências reportadas nesta semana foram realizadas em tempo real sobre tráfego IEEE 802.11a/g real captado *over-the-air* com o SDR **ADALM-PLUTO** no GNU Radio Companion v3.10 (`gr-ieee802-11`, *branch* `maint-3.10`). A Tabela 1 resume a parametrização nominal utilizada.

| Bloco / Etapa | Parâmetro | Valor Configurado |
| :--- | :--- | :--- |
| `PlutoSDR Source` | Canal / Frequência Central ($f_c$) | Canal 108 ($5000 + 5 \times 108 = 5{,}54\text{ GHz}$) |
| `PlutoSDR Source` | Taxa de Amostragem ($f_s$) e Largura RF | $20\text{ Msps}$ ($T_s = 50\text{ ns}$), $\text{BW} = 20\text{ MHz}$ |
| `PlutoSDR Source` | Ganho RX1 / Correções DC | Manual $65\text{ dB}$ (`RF DC` e `BB DC`: `True`) |
| `WiFi Sync Short` | Janela / Limiar / Patamar Mínimo | $N_{\text{win}} = 48$, $\gamma = 0{,}8$ (`800m`), `Min Plateau = 2` |
| `WiFi Sync Long` | `Sync Length` / `Delay` / Diagnóstico | $240$ amostras ($12{,}0\ \mu\text{s}$), `Log` e `Debug`: `Enable` |
| `Stream to Vector` | `IO Type` / `Num Items` / `Vec. Length` | `complex` / $64$ / $1$ |
| `FFT` | Dimensão / Direção / Janela / `Shift` | $64$ / `Forward` / `window.rectangular(64)` / `Yes` |
| `QT GUI Vector Sink` | `Vector Size` / Eixo $x$ / Eixo $y$ | $64$ / `Start: -32`, `Step: 1` / $[0,\,35]$ |

*Tabela 1: Parametrização nominal da bancada experimental na Week 4.*

---

## 2. Implementação do *Matched Filter* em `lib/sync_long.cc` (Equações 6 e 7)

Conforme justificado na Secção 2.1 da Week 3, a filtragem adaptada (*matched filtering*) não é utilizada na deteção inicial de trama (`WiFi Sync Short`) por exigir $16$ ou $64$ multiplicações complexas por amostra sobre o fluxo contínuo de $20\text{ Msps}$, ao passo que a autocorrelação recursiva requer apenas $1$ multiplicação complexa por amostra. No `WiFi Sync Long`, porém, a válvula do `Sync Short` já filtrou o ruído entre tramas, permitindo aplicar o *matched filter* apenas sobre a janela curta de $240$ amostras no início de cada trama para obter alinhamento exato à amostra.

### 2.1 Estrutura do Código: Filtro FIR, Seleção de Picos e Máquina de Estados

Na formulação original de Bloessl et al. (2013), o alinhamento de símbolo identifica os três maiores picos da correlação com a *Long Training Sequence* (LTS) de $64$ amostras (Equação 6) e avança diretamente $64$ amostras após o último pico para iniciar a leitura no primeiro símbolo de dados `SIGNAL` (Equação 7):

$$
N_p = \underset{n \in \{0,\dots,N_{\text{preamble}}\}}{\arg\max_3} \left| \sum_{k=0}^{63} s[n+k]\,\overline{LT}[k] \right|, \qquad n_p = \max(N_p) + 64
$$

A soma de $64$ amostras na Equação 7 deve-se ao facto de o último pico do *matched filter* assinalar o início da segunda repetição completa da LTS ($64$ amostras antes do fim do preâmbulo físico), tal como discutido na Week 3. Contudo, a inspeção direta do código-fonte `lib/sync_long.cc` na versão `maint-3.10` revela um refinamento importante face ao artigo de 2013: o *matched filter* é implementado através de um filtro FIR complexo otimizado com VOLK (`gr::filter::kernel::fir_filter_ccc d_fir(LONG)`), inicializado com o vetor estático `LONG` de $64$ amostras complexas (um período temporal da LTS), mas em vez de descartar a LTS com o avanço de $+64$, a implementação atual fixa `d_frame_start` no **primeiro** dos dois picos válidos da LTS e **preserva ambos os símbolos da LTS** ($128$ amostras) na saída para permitir estimação de canal a jusante (`OFDM Equalize Symbols`).

O excerto abaixo sintetiza a máquina de estados em `general_work()` e a pesquisa de picos em `search_frame_start()`:

```cpp
// Em general_work(): correlação no estado SYNC e extração no estado COPY
case SYNC:
    d_fir.filterN(d_correlation, in, std::min(SYNC_LENGTH, std::max(ninput - 63, 0)));
    while (i + 63 < ninput) {
        d_cor.push_back(pair<gr_complex, int>(d_correlation[i], d_offset));
        i++;
        d_offset++;
        if (d_offset == SYNC_LENGTH) {
            search_frame_start();
            mylog("LONG: frame start at {}", d_frame_start);
            d_offset = 0;
            d_count = 0;
            d_state = COPY;
            break;
        }
    }
    break;

case COPY:
    while (i < ninput && o < noutput) {
        int rel = d_offset - d_frame_start;
        if (!rel) {
            add_item_tag(0, nitems_written(0), pmt::string_to_symbol("wifi_start"),
                         pmt::from_double(d_freq_offset_short - d_freq_offset),
                         pmt::string_to_symbol(name()));
        }
        // Preserva 2 símbolos LTS (rel < 128); depois remove CP de 16 em 80 amostras
        if (rel >= 0 && (rel < 128 || ((rel - 128) % 80) > 15)) {
            out[o] = in_delayed[i] * exp(gr_complex(0, d_offset * d_freq_offset));
            o++;
        }
        i++;
        d_offset++;
    }
    break;

// Pesquisa dos 4 maiores picos e pares separados por 64 (+/-1) amostras
void search_frame_start() {
    d_cor.sort(compare_abs); // ordena por |d_correlation[i]| decrescente
    vector<pair<gr_complex, int>> vec(d_cor.begin(), d_cor.end());
    d_cor.clear();
    d_frame_start = SYNC_LENGTH; // fallback

    for (int i = 0; i < 3; i++) {
        for (int k = i + 1; k < 4; k++) {
            gr_complex first  = (get<1>(vec[i]) > get<1>(vec[k])) ? get<0>(vec[k]) : get<0>(vec[i]);
            gr_complex second = (get<1>(vec[i]) > get<1>(vec[k])) ? get<0>(vec[i]) : get<0>(vec[k]);
            int diff = abs(get<1>(vec[i]) - get<1>(vec[k]));
            if (diff == 64) {
                d_frame_start = min(get<1>(vec[i]), get<1>(vec[k]));
                d_freq_offset = arg(first * conj(second)) / 64;
                return;
            } else if (diff == 63 || diff == 65) {
                d_frame_start = min(get<1>(vec[i]), get<1>(vec[k]));
                d_freq_offset = arg(first * conj(second)) / diff;
            }
        }
    }
}
```

### 2.2 Contraste Técnico: Artigo de Bloessl et al. (2013) vs. `maint-3.10`

A Tabela 2 sistematiza as evoluções detetadas no código real face à descrição original de 2013 (refinando também a modelação teórica assumida na Week 3 antes da leitura integral de `lib/sync_long.cc`).

| Aspeto | Artigo de 2013 (Eqs. 6 e 7) | Implementação Real (`maint-3.10`) |
| :--- | :--- | :--- |
| **Critério de picos** | Seleciona os **3 maiores picos** ($N_p$) e usa diretamente $\max(N_p)$ sem validar a distância entre picos. | Ordena por magnitude (`compare_abs`) e testa os $6$ pares entre os **4 maiores picos** (`i < 3`, `k < 4`), exigindo espaçamento $\Delta = 64$ (retorno imediato) ou tolerância $\pm 1$ ($\Delta \in \{63, 65\}$). |
| **Informação guardada** | Apenas o módulo da correlação para localização temporal. | Armazena o par complexo `(d_correlation[i], d_offset)`, preservando a informação de fase dos picos. |
| **Estimação de CFO** | Estima o CFO **apenas** na STS (*coarse CFO*); sem refinamento na LTS. | Acrescenta *fine CFO* a partir dos dois picos complexos da LTS: $\Delta\omega_{\text{fine}} = \frac{1}{\Delta}\arg(c_{\text{first}}\overline{c}_{\text{second}})$, aplicado em `COPY` via $e^{j \cdot \text{d\_offset}\cdot\Delta\omega_{\text{fine}}}$. |
| **Início de saída (Eq. 7)** | Avança $n_p = \max(N_p)+64$, descartando a LTS e emitindo logo o símbolo `SIGNAL`. | Define `d_frame_start = min(i_1, i_2)` e **preserva os 2 símbolos da LTS** ($0 \le \text{rel} < 128$) para estimação de canal a jusante; remove o CP de $16$ amostras apenas para $\text{rel} \ge 128$. |
| **Alinhamento entre tramas** | Não especificado na formulação base. | O estado `RESET` injeta *zero-padding* até `((d_count + o) % 64) == 0`, preservando o alinhamento vetorial da FFT entre tramas. |

*Tabela 2: Contraste técnico entre a formulação de Bloessl et al. (2013) e o código-fonte `lib/sync_long.cc` (`maint-3.10`).*

### 2.3 Validação Experimental no Terminal do GRC

Ativando `Log: Enable` e `Debug: Enable` no bloco `WiFi Sync Long` durante a receção no Canal 108 ($5{,}54\text{ GHz}$), obteve-se o seguinte registo:

```text
sync_long :info: LONG: frame start at 240
produced : 0 consumed: 240
LONG ninput[0] 7951   ninput[1] 7951  noutput 4096   state 1
produced : 4096 consumed: 5328
...
LONG ninput[0] 1808   ninput[1] 2048  noutput 1024   state 1
produced : 1024 consumed: 1280
LONG ninput[0] 3984   ninput[1] 4224  noutput 2048   state 1
produced : 2048 consumed: 2560
...
LONG ninput[0] 1060   ninput[1] 1264  noutput 4096   state 0
sync_long :info: LONG: frame start at 145
produced : 0 consumed: 240
LONG ninput[0] 1876   ninput[1] 2116  noutput 1024   state 1
produced : 144 consumed: 305
LONG ninput[0] 1571   ninput[1] 1811  noutput 1024   state 1
produced : 48 consumed: 0
LONG ninput[0] 1571   ninput[1] 1811  noutput 4096   state 0
```

A contabilidade exata das amostras valida integralmente a máquina de estados e comprova empiricamente a preservação da LTS em `maint-3.10`:

1. **Convergência na janela de correlação (`state 0` / `SYNC`):** O bloco acumula exatamente $240$ amostras sem produzir saída (`produced : 0`, `consumed: 240`). A deteção `frame start at 145` confirma o encontro de um par válido de picos da LTS dentro da janela de pesquisa, enquanto `frame start at 240` corresponde ao valor de *fallback* (`d_frame_start = SYNC_LENGTH`) na ausência de correlação válida.
2. **Preservação da LTS e remoção do CP (`state 1` / `COPY`):** Após `frame start at 240`, o ciclo imediato reporta `produced : 4096` e `consumed : 5328`, o que se decompõe exatamente em:
   * Alinhamento inicial: $240$ consumidas ($0$ produzidas);
   * Preservação integral dos $2$ símbolos da LTS ($0 \le \text{rel} < 128$): $128$ consumidas $\to$ $128$ produzidas;
   * Remoção do prefixo cíclico em $62$ símbolos OFDM ($80 \to 64$ amostras): $62 \times 80 = 4960$ consumidas $\to$ $62 \times 64 = 3968$ produzidas;
   * **Totais exatos:** $240 + 128 + 4960 = 5328$ consumidas e $128 + 3968 = 4096$ produzidas.
3. **Regime estacionário de remoção de CP:** Nos ciclos seguintes em `state 1`, a razão consumo/produção mantém-se rigorosamente igual a $80/64 = 1{,}25$ (`1280` $\to$ `1024` e `2560` $\to$ `2048`).
4. **Alinhamento de fim de trama (`RESET`):** Na trama com `frame start at 145`, o bloco produz $144$ amostras a partir de $305$ consumidas ($145$ de alinhamento $+ 128$ da LTS $+ 16$ de CP $+ 16$ de dados $= 305$; $128 + 16 = 144$ produzidas) antes de receber nova etiqueta `wifi_start`. Entra então em `RESET` e debita `produced : 48` com `consumed : 0`, inserindo $48$ zeros para completar um múltiplo inteiro de $64$ amostras ($144 + 48 = 192 = 3 \times 64$) antes de regressar a `state 0`.

---

## 3. Transição Tempo–Frequência: `Stream to Vector` e Validação Espetral na `FFT`

### 3.1 Papel do Bloco `Stream to Vector` e Arquitetura Adicionada

O bloco `WiFi Sync Long` entrega um fluxo escalar contínuo de amostras complexas $I/Q$ alinhadas por símbolo OFDM, sem prefixo cíclico e terminadas em múltiplos exatos de $64$ amostras. Para realizar a desmodulação espetral símbolo a símbolo, adicionou-se a cadeia `Stream to Vector` $\to$ `FFT` $\to$ `Complex to Mag` $\to$ `QT GUI Vector Sink` (Figura 1).

* **`Stream to Vector` (`IO Type: complex`, `Num Items: 64`, `Vector Length: 1`):** Executa a conversão série–paralelo, agrupando cada conjunto contíguo de $N = 64$ amostras ($T_{\text{FFT}} = 64 \times 50\text{ ns} = 3{,}2\ \mu\text{s}$) num único vetor $\mathbf{x}_m \in \mathbb{C}^{64}$ correspondente ao $m$-ésimo símbolo OFDM. Reduz a taxa de itens de $20\text{ Msps}$ para $312{,}5\text{ kvetores/s}$, preservando o débito de informação e propagando as *stream tags* (`wifi_start`) na fronteira do vetor.
* **`FFT` (`Size: 64`, `Forward`, `Shift: Yes`):** Transforma cada vetor para o domínio da frequência com espaçamento entre subportadoras $\Delta f = f_s / N = 20\text{ MHz} / 64 = 312{,}5\text{ kHz}$:

$$
X_m[k] = \sum_{n=0}^{63} w[n]\, x_m[n]\, e^{-j\frac{2\pi}{64} k n}, \qquad k \in \{-32,\dots,+31\}
$$

* **`QT GUI Vector Sink` (`Vector Size: 64`, `X-Axis Start Value: -32`, `X-Axis Step Value: 1`):** Faz coincidir o eixo horizontal diretamente com os índices normativos das subportadoras IEEE 802.11a ($k \in [-32, +31]$), mantendo a escala vertical fixa em $[0,\,35]$.

<div align="center">
  <img width="850" alt="Figura 1: Fluxograma atualizado no GNU Radio Companion" src="https://github.com/user-attachments/assets/721a69f8-840c-43df-a5c0-61b543f62013" />
</div>

*Figura 1: Fluxograma atualizado no GNU Radio Companion evidenciando o ramo de desmodulação espetral (`Stream to Vector` $\to$ `FFT` $\to$ `Complex to Mag` $\to$ `QT GUI Vector Sink`) a jusante do `WiFi Sync Long`.*

### 3.2 Espetro OFDM Nominal versus Estado em Repouso

As figuras seguintes confrontam a operação nominal (`window.rectangular(64)`, `Shift: Yes`) durante a receção de tramas reais no Canal 108 ($5{,}54\text{ GHz}$) e em estado de repouso (piso de ruído).

<div align="center">
  <img width="850" alt="Figura 2: Receção nominal ativa no Canal 52" src="https://github.com/user-attachments/assets/a3abfc6b-d044-4752-93fe-8fc6b0e3aeaa" />
</div>

*Figura 2: Receção nominal ativa no Canal 108 ($5{,}54\text{ GHz}$, `window.rectangular(64)`, `Shift: Yes`): espetro OFDM no `Vector Sink` (topo), rajadas $I/Q$ alinhadas com etiquetas `wifi_start` (meio) e patamares planos da STS em $1{,}0 > 0{,}8$ (base).*

<div align="center">
  <img width="850" alt="Figura 3: Estado de repouso na janela da FFT" src="https://github.com/user-attachments/assets/1952ae7b-74a4-4f25-a4f1-d86d72eae4b5" />
</div>

*Figura 3: Estado de repouso na janela da FFT (piso de ruído): curva instantânea `Data 0` plana junto a $0{,}0$ em todos os $64$ bins.*

A análise quantitativa das Figuras 2 e 3 confirma a conformidade com a norma IEEE 802.11a:

* **52 subportadoras ativas ($k \in [-26,-1] \cup [+1,+26]$):** Na curva instantânea (`Data 0`, azul), as subportadoras ativas exibem energia não nula entre $\approx 0{,}5$ e $\approx 5{,}0$, enquanto o `Max Hold` atinge um pico de $\approx 19{,}3$ perto de $k = +4$ face a $\approx 7{,}4$ em $k = -19$. Esta variação evidencia a **seletividade em frequência** ($|H[k]|$) do canal *indoor* por multipercurso, motivando diretamente a etapa da Week 5 de correção de fase e equalização (`OFDM Equalize Symbols`).
* **Subportadora DC nula ($k = 0$):** A curva `Data 0` anula-se rigorosamente em $k = 0$ ($0{,}0$) e o `Max Hold` apresenta um vale acentuado ($\approx 6{,}7$), confirmando a supressão da portadora central para evitar degradação por fuga do oscilador local (LO).
* **12 subportadoras de guarda ($k \in [-32,-27] \cup [+27,+31]$):** Mantêm-se nulas ($0{,}0$) em `Data 0`, garantindo isolamento face a canais adjacentes.
* **Controlo em repouso (Figura 3):** Na ausência de tráfego útil na janela de cálculo da FFT, o espetro `Data 0` permanece plano em $0{,}0$ nos $64$ *bins*, provando que a energia espetral da Figura 2 provém exclusivamente das tramas 802.11a sincronizadas.

### 3.3 Impacto do Deslocamento Espetral (`Shift: Yes` vs. `Shift: No`)

Mantendo `window.rectangular(64)` e `X-Axis Start Value = -32`, alterou-se apenas `Shift: No` no bloco `FFT` (Figura 4).

<div align="center">
  <img width="850" alt="Figura 4: Efeito de Shift No na FFT" src="https://github.com/user-attachments/assets/223763f9-f03f-4dd3-a980-02ec5b5c5137" />
</div>

*Figura 4: Espetro OFDM com `Shift: No` (mantendo o eixo $x$ em $[-32, +31]$): dobramento espetral com a subportadora DC na extremidade esquerda e as bandas de guarda centradas.*

Sem o rearranjo circular de $N/2 = 32$ posições (`fftshift`), a saída natural da DFT distribui as frequências em $[0, f_s)$ em vez de $[-f_s/2, +f_s/2)$:

* A **subportadora DC** (*bin* $0$) desloca-se para a extremidade esquerda ($x = -32$, vale em $\approx 4{,}7$);
* As $26$ **subportadoras positivas** ocupam a metade esquerda ($x \in [-31, -6]$, pico `Max Hold` de $\approx 17{,}2$ em $x = -16$);
* As $12$ **subportadoras de guarda** surgem dobradas no centro ($x \in [-5, +5]$, depressão até $\approx 2{,}1$);
* As $26$ **subportadoras negativas** ocupam a metade direita ($x \in [+6, +31]$, até $\approx 16{,}9$).

Esta experiência justifica a obrigatoriedade de `Shift: Yes` antes da equalização, pois o bloco `OFDM Equalize Symbols` espera o vetor ordenado de $-32$ a $+31$ para extrair os $4$ pilotos BPSK em $k \in \{-21, -7, +7, +21\}$ e descartar a DC ($k=0$) e as bandas de guarda.

### 3.4 Impacto da Janela da FFT: Ortogonalidade e Interferência Entre Subportadoras (ICI)

Reposto `Shift: Yes`, compararam-se três janelas de comprimento $64$: `window.rectangular(64)`, `window.hamming(64)` e `window.blackmanharris(64)` (Figura 5 e Tabela 3).

<div align="center">
  <img width="850" alt="Figura 5(a): Janela Retangular" src="https://github.com/user-attachments/assets/5f24fd72-a345-46e9-be64-c4962b2d74c0" />
</div>

**(a)** `window.rectangular(64)`: patamar bem recortado das $52$ subportadoras ativas, nulo nítido na DC ($k = 0$) e fronteiras definidas nas bandas de guarda.

<div align="center">
  <img width="850" alt="Figura 5(b): Janela Hamming" src="https://github.com/user-attachments/assets/eeb8c6c8-7fb6-424f-abd5-ffef257bad3e" />
</div>

**(b)** `window.hamming(64)`: alargamento do lóbulo principal e fuga espetral preenchendo o vale da DC (`Data 0` $\approx 0{,}9$ em $k = 0$) e as bandas de guarda.

<div align="center">
  <img width="850" alt="Figura 5(c): Janela Blackman-Harris" src="https://github.com/user-attachments/assets/296810c6-bf2b-4d9e-bb1c-46179a5cbc0c" />
</div>

**(c)** `window.blackmanharris(64)`: perda severa de ortogonalidade (ICI), desaparecimento do vale da DC (`Max Hold` entre $\approx 2{,}9$ e $3{,}5$ em $k = 0$) e redução acentuada de amplitude.

*Figura 5: Comparação experimental do espetro OFDM à saída da FFT para três funções de janela de comprimento $64$.*

Em OFDM, a ortogonalidade exige que cada subportadora $k$ tenha resposta $\mathrm{sinc}((f - k\Delta f)T_{\text{FFT}})$, cujos zeros coincidem exatamente com todas as restantes subportadoras $m \neq k$. Esta condição só é satisfeita pela **janela retangular** ($w[n] = 1$). A aplicação de janelas de *tapering* (Hamming ou Blackman-Harris) equivale a uma convolução circular no domínio da frequência com uma janela $W[k]$ de lóbulo principal $2\times$ a $4\times$ mais largo, provocando dois efeitos:

1. **Perda de ortogonalidade (ICI) e fuga espetral (*spectral leakage*):** A energia das subportadoras ativas derrama para os *bins* adjacentes. Esta degradação é **invariante à potência da trama recebida**: enquanto a janela retangular mantém `Data 0` $= 0{,}0$ na DC e nas bandas de guarda (Figura 2), a Hamming eleva a DC instantânea para $\approx 0{,}9$ e introduz energia em $k = \pm 27$ ($\approx 0{,}4$ a $0{,}5$), e a Blackman-Harris destrói por completo o vale central da DC (`Max Hold` entre $\approx 2{,}9$ e $3{,}5$ em $k = 0$).
2. **Redução do ganho coerente ($G_c$):** O ganho coerente $G_c = \frac{1}{N}\sum_{n=0}^{N-1} w[n]$ diminui de $1{,}000$ (Retangular) para $0{,}540$ (Hamming, $-5{,}35\text{ dB}$) e $0{,}359$ (Blackman-Harris, $-8{,}90\text{ dB}$). Apesar de o tráfego *over-the-air* envolver tramas com potências recebidas variáveis, a queda progressiva observada nos picos de `Max Hold` ($\approx 19{,}3 / 15{,}2 \to 13{,}0 \to 10{,}7$) é consistente com a atenuação coerente teórica.

| Janela da FFT | Ganho Coerente $G_c$ | Pico `Max Hold` | Comportamento em $k = 0$ (DC) | Ortogonalidade / ICI |
| :--- | :---: | :---: | :--- | :--- |
| `window.rectangular(64)` | $1{,}000$ ($0{,}00\text{ dB}$) | $\approx 19{,}3$ (Fig. 2) / $15{,}2$ | Nulo exato (`Data 0` $= 0{,}0$); vale nítido | Preservada (sem ICI) |
| `window.hamming(64)` | $0{,}540$ ($-5{,}35\text{ dB}$) | $\approx 13{,}0$ ($k = +9$) | Preenchida (`Data 0` $\approx 0{,}9$; `Max` $\approx 4{,}6$) | Quebrada (fuga para DC/guarda) |
| `window.blackmanharris(64)` | $0{,}359$ ($-8{,}90\text{ dB}$) | $\approx 10{,}7$ ($k = -6$) | Vale destruído (`Max` $\approx 2{,}9$ a $3{,}5$) | Severamente degradada |

*Tabela 3: Síntese comparativa do impacto das funções de janela na FFT de $64$ pontos.*

---

## Referências

1. B. Bloessl, M. Segata, C. Sommer, and F. Dressler, "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio," in *Proceedings of the Second ACM SIGCOMM Workshop on Software Radio Implementation Forum (SRIF '13)*, pp. 9–16, Aug. 2013.
2. IEEE Computer Society, *IEEE Std 802.11-2012: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications*, IEEE, 2012.
3. B. Bloessl, `gr-ieee802-11` (*branch* `maint-3.10`, ficheiro `lib/sync_long.cc`), Repositório GitHub. Disponível em: https://github.com/bastibl/gr-ieee802-11

---

## Declaração de Uso de Ferramentas de Inteligência Artificial

Em conformidade com as normas da UC de Comunicações Digitais (FEUP):

* **Ferramenta Utilizada:** Google Gemini.
* **Finalidade:** Discussão teórica sobre o funcionamento do *matched filter* e da FFT (efeitos de *spectral leakage* e *fftshift*), verificação do mapeamento face aos tópicos do guião laboratorial, melhoria da clareza do texto e formatação em Markdown/$\text{\LaTeX}$ para a GitHub Wiki.