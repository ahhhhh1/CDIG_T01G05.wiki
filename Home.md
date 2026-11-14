# Recetor OFDM IEEE 802.11a/g/p em GNU Radio com SDR ADALM-PLUTO

**Unidade Curricular:** Comunicações Digitais (M.EEC) — FEUP  
**Ano Letivo:** 2026/2027  
**Turma / Grupo:** T1 / G5  

---

## Índice de Progresso Semanal

* **[Week 1 — Parâmetros de Projeto IEEE 802.11a e Preâmbulo PLCP](Week-1)**
* **[Week 2 — Sincronização Temporal e Deteção de Preâmbulo Curto (STS)](Week-2)**
* **[Week 3 — Correção de Desvio de Frequência (CFO) e Sync Long](Week-3:-Correção-de-CFO-e-Sync-Long)**

---

## Ambiente de Desenvolvimento e Hardware
* **Hardware SDR:** Analog Devices ADALM-PLUTO (Transceiver AD9363, 325 MHz – 3.8 GHz / mod até 6 GHz)
* **Framework DSP:** GNU Radio Companion (v3.10) + biblioteca de aceleração SIMD `VOLK`
* **Módulo Base:** `gr-ieee802-11` (Bastian Bloessl et al.)