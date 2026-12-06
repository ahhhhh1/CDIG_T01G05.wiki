# Recetor OFDM IEEE 802.11a/g/p em GNU Radio com SDR ADALM-PLUTO

**Unidade Curricular:** Comunicações Digitais (M.EEC) — FEUP  
**Ano Letivo:** 2026/2027  
**Turma / Grupo:** T1 / G5  

---

## Índice de Progresso Semanal

- **[Week 1 — Parâmetros de Projeto IEEE 802.11a e Preâmbulo PLCP](Week-1)**
- **[Week 2 — Sincronização Temporal e Deteção de Preâmbulo Curto (STS)](Week-2)**
- **[Week 3 — Correção de Desvio de Frequência (CFO) e Sync Long](Week-3)**
- **[Week 4 — Alinhamento de Símbolos (Matched Filter), Stream to Vector e FFT](Week-4)**
- **[Week 5 — Correção de Desvio de Fase, Estimação de Canal e Equalização OFDM](Week-5)**
- **[Week 6 — Enquadramento (*Framing*), Estrutura de Tramas e Descodificação do Campo SIGNAL](Week-6)**
- **[Week 7 — Descodificação do *Payload*, Validação FCS (CRC-32) e Camada MAC](Week-7)**
- **[Week 8 — Descodificação Convolucional de Viterbi, *Depuncturing*, Socket PDU e Interoperabilidade Multi-Banda (Relatório Final)](Week-8)**
---

## Ambiente de Desenvolvimento e Hardware
- **Hardware SDR:** Analog Devices ADALM-PLUTO (Transceiver AD9363, 325 MHz – 3.8 GHz / mod até 6 GHz)
- **Framework DSP:** GNU Radio Companion (v3.10) + biblioteca de aceleração SIMD `VOLK`
- **Módulo Base:** `gr-ieee802-11` (*branch* `maint-3.10`, Bastian Bloessl et al.)