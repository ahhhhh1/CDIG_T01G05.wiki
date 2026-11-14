---

## 1. Arquitetura e Função do Bloco `OFDM Sync Long`

Após a deteção da *Short Training Sequence* (STS, $160\text{ amostras} = 8.0\ \mu\text{s}$) pelo bloco `OFDM Sync Short` (Bloessl et al., 2013), o fluxo de amostras complexas $I/Q$ a $f_s = 20\text{ Msps}$ ($T_s = 50\text{ ns}$) é encaminhado para o bloco `OFDM Sync Long` (designado `WiFi Sync Long` em `gr-ieee802-11` v3.10). Este bloco executa três operações críticas antes da conversão para o domínio da frequência (FFT de 64 pontos):

1. **Compensação de Desvio de Frequência (*Carrier Frequency Offset* — CFO):** Estima e corrige a rotação de fase contínua provocada pela diferença entre os osciladores locais do transmissor e do SDR ADALM-PLUTO.
2. **Alinhamento Fino de Símbolo (*Symbol Alignment*):** Localiza a fronteira exata do primeiro símbolo OFDM útil (campo `SIGNAL`) através de filtragem adaptada (*matched filtering*) sobre a *Long Training Sequence* (LTS, composta por $2.5$ repetições de $64\text{ amostras} = 160\text{ amostras}$, antecedida de prefixo cíclico duplo de $32\text{ amostras}$).
3. **Remoção do Prefixo Cíclico (CP), *Stream Tagging* e Conversão Série-Paralelo (`Stream to Vector`):** Descarta o preâmbulo físico PLCP ($320\text{ amostras} = 16.0\ \mu\text{s}$) e remove as $16\text{ amostras}$ de CP ($0.8\ \mu\text{s}$) de cada símbolo OFDM de $80\text{ amostras}$ ($4.0\ \mu\text{s}$), debitando em série blocos alinhados de $64\text{ amostras}$ ($3.2\ \mu\text{s}$) com a *tag* `wifi_start` posicionada na amostra inicial do símbolo `SIGNAL`. De seguida, o bloco `Stream to Vector (Num Items = 64)` agrupa cada conjunto de $64\text{ amostras}$ consecutivas num vetor paralelo de comprimento $64$, formato exigido à entrada do bloco `FFT (FFT Size = 64)` para converter cada símbolo OFDM completo do domínio do tempo para o domínio da frequência.

| Porta / Parâmetro | Tipo / Valor | Origem no Flowgraph | Função no Processamento |
| :--- | :--- | :--- | :--- |
| `in (ninput[0])` | Complex | Saída direta de `Sync Short` | Cálculo da correlação cruzada com a LTS na janela inicial de busca (estado `SYNC` / `state 0`). |
| `in delayed (ninput[1])` | Complex | Saída do bloco `Delay (240)` | Retém as amostras $I/Q$ originais durante a janela de análise para recorte causal em `state 1`. |
| `sync_length` | Int ($240\text{ am.}$) | Parâmetro interno | Comprimento da janela de observação ($12.0\ \mu\text{s}$) acumulada antes de decidir o índice $n_p$. |

*Tabela 1: Mapeamento das portas e parâmetros do bloco `OFDM Sync Long` (`gr-ieee802-11` v3.10).*

---

## 2. Algoritmo de Correção de Desvio de Frequência (CFO)

### 2.1 Formulação Analítica, Escolha de Filtragem Adaptada e Localização no Código

Durante a STS, cada padrão de $16\text{ amostras}$ repete-se ciclicamente, pelo que na ausência de ruído e de CFO se verificaria $s[n] = s[n+16]$, sendo o produto $s[n]\overline{s}[n+16]$ um número real positivo. Na presença de um desvio de frequência portadora $\Delta f$, cada amostra sofre uma rotação de fase acumulada, e o argumento do produto complexo entre amostras distanciadas de $D = 16$ reflete $16$ vezes o desvio de fase por amostra (Bloessl et al., 2013; Sourour et al., 2004):

$$df = \frac{1}{16} \arg\left( \sum_{n=0}^{N_{\text{short}}-1-16} s[n]\overline{s}[n+16] \right) \qquad (1)$$

$$s[n] \leftarrow s[n] e^{i(n \cdot df)} \qquad (2)$$

Calcula-se o **argumento da soma dos produtos** na Equação (1) e não a média dos argumentos individuais porque no somatório complexo as amostras de maior amplitude têm maior peso vetorial do que amostras de baixa amplitude corrompidas por ruído AWGN. Quanto à implementação no código-fonte de `gr-ieee802-11` (v3.10), a correção de CFO e a sincronização dividem-se em duas fases:

* **Estimativa Grosseira (*Coarse CFO* em `lib/sync_short.cc`):** Como o filtro FIR da etapa de deteção já entrega o somatório da Equação (1) na porta `abs`, o bloco `Sync Short` calcula `d_freq_offset = arg(in_abs[i]) / 16` no instante de disparo, corrige a rotação de primeira ordem e anexa o valor estimado na *tag* `wifi_start`.
* **Estimativa Fina e Alinhamento por Filtro Adaptado (*Fine CFO* em `lib/sync_long.cc`):** Enquanto na deteção de trama (`Sync Short`) se utiliza autocorrelação recursiva por exigir apenas $1$ multiplicação complexa por amostra (tornando viável o processamento contínuo a $20\text{ Msps}$), no alinhamento de símbolo é indispensável precisão ao nível da amostra, pelo que se recorre a **filtragem adaptada (*matched filtering*)**. O filtro adaptado não é usado na deteção inicial porque exigiria $16$ (na STS) ou $64$ (na LTS) multiplicações complexas por cada amostra recebida do SDR; contudo, no bloco `Sync Long` a válvula do `Sync Short` já bloqueou o ruído entre tramas e o filtro adaptado FIR de $64$ coeficientes (sequência conhecida $LT$) apenas atua sobre a janela curta de `sync_length = 240` amostras no início de cada trama para localizar os picos da LTS (Equação 3):

$$N_p = \mathop{\arg\max_3}\limits_{n \in \{0, \dots, N_{\text{preamble}}\}} \sum_{k=0}^{63} s[n+k]\overline{LT}[k], \qquad n_p = \max(N_p) + 64 \qquad (3)$$

Adiciona-se **$64$** na Equação (3) porque o último pico do filtro adaptado marca o início da segunda repetição completa da LTS ($64\text{ amostras}$ antes do final do preâmbulo); somar $64$ posiciona $n_p$ exatamente na primeira amostra do campo `SIGNAL`. A partir da diferença de fase entre os dois picos da LTS separados por $64\text{ amostras}$, `sync_long.cc` estima o CFO residual fino (`d_freq_offset = arg(p1 * conj(p2)) / 64`) e compensa cada amostra debitada no estado `COPY` (`state 1`) segundo a Equação (2).

### 2.2 Limite de Captura de CFO e Validação Experimental ($+30\text{ kHz}$ vs. $+650\text{ kHz}$)

Como o operador $\arg(\cdot)$ está limitado ao intervalo principal $[-\pi, +\pi]\text{ radianos}$, a diferença de fase máxima estimável sem ambiguidade (*phase wrapping*) num atraso de $D$ amostras é $|\Delta\varphi_{\max}| = \pi\text{ rad}$. Para a estimativa pela STS ($D = 16$, $T_s = 50\text{ ns}$), o intervalo máximo de captura de frequência é:

$$|\Delta f_{\max,\text{STS}}| = \frac{f_s}{2 \cdot D} = \frac{20\text{ MHz}}{2 \times 16} = \pm 625\text{ kHz}, \qquad |\Delta f_{\max,\text{LTS}}| = \frac{20\text{ MHz}}{2 \times 64} = \pm 156.25\text{ kHz} \qquad (4)$$

Para validar experimentalmente a robustez da correção, introduziram-se desvios intencionais na frequência central `center_freq` do bloco `iio_pluto_source_0` face ao canal nominal ($5.5\text{ GHz}$) com `Debug = True`:

* **Desvio Moderado ($\Delta f = +30\text{ kHz}$):** Corresponde a uma rotação de $\Delta\varphi = 2\pi \cdot 30\text{ kHz} \cdot 0.8\ \mu\text{s} = 0.048\pi\text{ rad} \approx 0.151\text{ rad}$ na STS (bem abaixo do limite de $\pi\text{ rad}$). O algoritmo converge corretamente e extrai símbolos OFDM completos no `state 1`, mantendo a razão exata `produced / consumed` $= 64 / 80 = 0.8$ (ex.: $256 / 320$ para $4$ símbolos e $2048 / 2560$ para $32$ símbolos).
* **Desvio Acima do Limite ($\Delta f = +650\text{ kHz}$):** Excede o limite de $\pm 625\text{ kHz}$ da Equação (4). A rotação acumulada em $16\text{ amostras}$ atinge $\Delta\varphi = 2\pi \cdot 650\text{ kHz} \cdot 0.8\ \mu\text{s} = +1.04\pi\text{ rad}$. Devido ao *aliasing* de fase no intervalo $[-\pi, +\pi]$, o bloco lê $+1.04\pi - 2\pi = -0.96\pi\text{ rad}$ (estimando $-600\text{ kHz}$ em vez de $+650\text{ kHz}$). Ao aplicar a Equação (2) no sentido oposto, duplica o erro residual para $1.25\text{ MHz}$ ($4$ vezes o espaçamento entre subportadoras $\Delta f_{\text{sc}} = 312.5\text{ kHz}$). Embora a máquina de estados transite obrigatoriamente para `state 1` após consumir as $240\text{ amostras}$ (pois a magnitude da autocorrelação em `Sync Short` é insensível à fase), os picos da LTS colapsam e os símbolos alinhados ficam irreconhecíveis.

```text
# Registo experimental com Debug = True (Transicao state 0 -> state 1 e razao 64:80 a +30 kHz):
LONG ninput[0] 1784   ninput[1] 2084   noutput 4096   state 0 -> produced: 0     consumed: 240  (Janela SYNC)
LONG ninput[0] 544    ninput[1] 332    noutput 256    state 1 -> produced: 256   consumed: 320  (4 simbolos OFDM)
LONG ninput[0] 3796   ninput[1] 4096   noutput 2048   state 1 -> produced: 2048  consumed: 2560 (32 simbolos OFDM)
```

---

## 3. Papel da Entrada Atrasada (`in delayed`) e Variação de Parâmetros

### 3.1 Necessidade do Ramo Atrasado e Registos de Sincronização (`Log = True`)

O bloco `OFDM Sync Long` opera como uma máquina de estados finita com dois estados: `SYNC` (`state 0`) e `COPY` (`state 1`). No `state 0`, o bloco precisa de acumular `sync_length = 240` amostras na porta `in` (`produced: 0, consumed: 240`) antes de conseguir determinar quais são os três maiores picos de correlação da LTS na Equação (3). Sem o bloco externo `Delay (240)` ligado à porta `in delayed`, as amostras correspondentes ao preâmbulo e aos primeiros símbolos já teriam sido descartadas quando o índice $n_p$ fosse conhecido. O atraso de $240\text{ amostras}$ ($12.0\ \mu\text{s}$) garante alinhamento temporal causal entre os dois ramos.

```text
# Registo experimental com Log = True (Indices de inicio do campo SIGNAL n_p = max(N_p) + 64):
sync_long :info: LONG: frame start at 153   [Trama valida: ultimo pico LTS em 153 - 64 = 89]
sync_long :info: LONG: frame start at 152   [Trama valida: ultimo pico LTS em 152 - 64 = 88]
sync_long :info: LONG: frame start at 140   [Trama valida de 2.o emissor: ultimo pico LTS em 140 - 64 = 76]
sync_long :info: LONG: frame start at 240   [Falso alarme / ruido: saturacao no limite sync_length = 240]
```

Na consola (com `Log = True`, acompanhado das tramas da Figura 1), os índices convergentes em $152/153$ e $140/144$ confirmam a localização consistente do último pico da LTS em $n = 88/89$ (e do primeiro pico $64\text{ amostras}$ antes, em $n = 24/25$), ao passo que o valor $240$ ocorre quando um falso disparo do `Sync Short` (como o pico transitório no final da trama quando a potência $p[n]$ cai para o piso de ruído) não contém qualquer sequência LTS, saturando no fim da janela.

<div align="center">
  <img width="850" alt="Figura 1: Captura de múltiplas tramas IEEE 802.11a em tempo real (5.5 GHz)" src="https://github.com/user-attachments/assets/6a4a5a45-f56e-4f3c-8528-bbe374e424b2" />
  <br>
  <em>Figura 1: Captura de múltiplas tramas IEEE 802.11a em tempo real (5.5 GHz): saída do <code>Sync Short</code> (topo), saída do <code>Sync Long</code> com remoção de preâmbulo e CP (centro) e métrica de autocorrelação <code>c[n]</code> (base).</em>
</div>

### 3.2 Impacto Experimental da Variação de `Delay` e `sync_length`

A Tabela 2 e a Figura 2 sintetizam o comportamento experimental do recetor para três combinações de parâmetros entre o bloco `Delay` externo e o parâmetro `sync_length` do bloco `OFDM Sync Long`. Note-se que nos gráficos do `QT GUI Time Sink` o eixo horizontal representa o índice das amostras enviadas para cada *sink* multiplicado por $T_s = 50\text{ ns}$; como o `Sync Long` apaga as $320\text{ amostras}$ do preâmbulo ($16\ \mu\text{s}$) e $16\text{ amostras}$ de CP por cada símbolo de $80\text{ amostras}$, as tramas no gráfico intermédio encolhem no tempo e deslocam as tramas seguintes para a esquerda.

| Configuração (`Delay` vs. `sync_length`) | Duração 1.ª Trama (Entrada $\rightarrow$ Saída) | Alinhamento das Tags `wifi_start` | Impacto Físico na Cadeia de Descodificação |
| :--- | :--- | :--- | :--- |
| **Nominal:** $240$ vs. $240$ ($12.0\ \mu\text{s}$) | $\approx 35.0\ \mu\text{s} \rightarrow 15.2\ \mu\text{s}$ | Tag única e precisa no início do campo `SIGNAL`. | **Ótimo:** Remove exatamente $16\ \mu\text{s}$ de preâmbulo e $20\%$ de CP: $(35 - 16) \times 0.8 = 15.2\ \mu\text{s}$. |
| **Desigual:** $300$ vs. $240$ ($+3.0\ \mu\text{s}$ de atraso) | $\approx 34.0\ \mu\text{s} \rightarrow 14.5\ \mu\text{s}$ (corte desfasado) | Tag deslocada $-60\text{ amostras}$ face ao símbolo real. | **Erro de Fronteira (ISI/ICI):** O ramo `in delayed` chega $60\text{ amostras}$ atrasado; o bloco inclui o fim da LTS como se fosse o símbolo `SIGNAL`. |
| **Insuficiente:** $100$ vs. $100$ ($5.0\ \mu\text{s}$) | Fragmentação severa das tramas | Múltiplas tags espúrias dispersas na trama e no ruído. | **Falha Total:** Como a STS dura $160\text{ amostras}$ ($8\ \mu\text{s}$), a janela de $100\text{ amostras}$ termina antes da LTS começar, impossibilitando a Equação (3). |

*Tabela 2: Comparação experimental da variação conjunta e dessincronizada de `Delay` e `sync_length`.*

<div align="center">
  <img width="850" alt="Figura 2(a): Configuração nominal (Delay = 240, sync_length = 240)" src="https://github.com/user-attachments/assets/bc9a4022-0165-4bb2-b1fc-88f7670082b3" />
  <br>
  <strong>(a)</strong> Configuração nominal (<code>Delay</code> = 240, <code>sync_length</code> = 240): remoção limpa do preâmbulo (16 μs) e dos prefixos cíclicos.
  <br><br>

  <img width="850" alt="Figura 2(b): Ramos dessincronizados (Delay = 300, sync_length = 240)" src="https://github.com/user-attachments/assets/380c0e98-65b1-4ba8-99e4-343201222c31" />
  <br>
  <strong>(b)</strong> Ramos dessincronizados (<code>Delay</code> = 300, <code>sync_length</code> = 240): erro de corte de 60 amostras (3 μs).
  <br><br>

  <img width="850" alt="Figura 2(c): Janela curta (Delay = 100, sync_length = 100)" src="https://github.com/user-attachments/assets/d401aae6-32b4-4100-80d2-5d53bb8cd780" />
  <br>
  <strong>(c)</strong> Janela curta (<code>Delay</code> = 100, <code>sync_length</code> = 100): janela termina antes da LTS, gerando múltiplas tags falsas.
  <br><br>

  <em>Figura 2: Avaliação experimental do impacto da variação de <code>Delay</code> e <code>sync_length</code> nos sinais à saída do <code>Sync Short</code> (topo), saída do <code>Sync Long</code> (centro) e autocorrelação <code>c[n]</code> (base).</em>
</div>
---

## Referências

1. B. Bloessl, M. Segata, C. Sommer, and F. Dressler, "An IEEE 802.11a/g/p OFDM Receiver for GNU Radio," in *Proceedings of the Second ACM SIGCOMM Workshop on Software Radio Implementation Forum (SRIF '13)*, pp. 9–16, Aug. 2013.
2. E. Sourour, H. El-Ghoroury, and D. McNeill, "Frequency Offset Estimation and Correction in the IEEE 802.11a WLAN," in *IEEE Vehicular Technology Conference (VTC2004-Fall)*, pp. 4923–4927, Sept. 2004.

---

## Declaração de Uso de Ferramentas de Inteligência Artificial

Em conformidade com as normas da UC de Comunicações Digitais (FEUP):
* **Ferramenta Utilizada:** Google Gemini.
* **Finalidade:** Melhoria da clareza e estruturação do texto, formatação de código Markdown/$\text{\LaTeX}$ (tabelas e equações) e apoio na discussão teórica sobre as diferenças entre o artigo de Bloessl et al. (2013) e a implementação atual de `gr-ieee802-11` (v3.10).