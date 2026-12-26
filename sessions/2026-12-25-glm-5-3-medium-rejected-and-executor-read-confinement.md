---
title: "GLM 5.3 rifiuta reasoning_effort medium (HTTP 400/1210) e letture confinate per gli esecutori claude -p"
date: "2026-12-25"
author: "kos-domus"
status: "processed"
tags: ["troubleshooting", "configuration", "security", "permissions", "automation", "multi-agent"]
session_type: "hermes"
client: ""
openclaw_version: ""
environment:
  os: "Ubuntu (mini PC)"
  ide: "VS Code + Claude Code 2.1.330"
  model: "claude-opus-5-6"
---

## Objective

Capire perché un agente Hermes passava di continuo da `glm-5.3` al fallback `glm-5.2`, e chiudere le letture degli esecutori `claude -p` usati per eseguire i piani.

## Context

- Hermes v0.23.6, provider `zai` sull'endpoint Coding Plan (`api.z.ai/api/coding/paas/v4`).
- Sette profili su `glm-5.3` con `agent.reasoning_effort: medium`. Due hanno un fallback; cinque hanno `fallback_providers: []`.

## Steps Taken

### 1. Diagnosi del fallback

- In `agent.log`: `HTTP 400 ... This model always engages in thinking and cannot be disabled; please use low, high, or max`, poi `Fallback activated: glm-5.3 → glm-5.2`.
- Nessuna modifica locale: alle 09:56 del 25/12 la stessa configurazione funzionava, dalle 16:38 falliva a ogni turno.
- Nel codice, `GLM53_EFFORTS` in `agent/reasoning_effort.py` contiene `medium`, con la nota che ad agosto l'endpoint lo accettava. Il ramo `main` letto il 25/12 lo contiene ancora: aggiornare non risolve.
- Prova dal vivo ai tre livelli: `low` e `high` rispondono con `glm-5.3`, `medium` dà 400 e fa scattare il fallback.

**Result**: è cambiato il servizio, non l'installazione.

### 2. Rimedio

`agent.reasoning_effort: high` nei sette profili, con copia di riserva dei file. Il gateway rilegge la configurazione da solo: nessun riavvio.

**Result**: i due profili provati dopo la modifica rispondono con `glm-5.3`, senza fallback. Per tre dei cinque profili specialisti la prova dalla CLI è scaduta in attesa del gateway, prima di chiamare il modello: lì la modifica è applicata ma non verificata.

### 3. Letture confinate per gli esecutori `claude -p`

- Problema: `Read` senza percorso fra gli strumenti ammessi lasciava leggere tutta la home; i divieti coprivano solo Edit e Write.
- Soluzione: `--restricted --strict-mcp-config --disable-slash-commands --tools "Read,Edit,Write,Glob,Grep"`, regole `Read(//cartella/**)` e `--add-dir` solo per le cartelle dichiarate, più divieti espliciti sulle cartelle con credenziali.
- Per una sessione senza istruzioni né memoria di altri progetti si aggiunge `--safe-mode`.

**Result**: prova con un esecutore vero e file esca. Letture fuori dalla cartella, Grep, Glob, collegamenti simbolici e scritture nelle cartelle di sola lettura: tutti bloccati.

## Configuration Changes

- `~/.hermes/config.yaml` e sei profili: `agent.reasoning_effort` da `medium` a `high`.

## Key Discoveries

- Un valore accettato e «verificato dal vivo» in una versione passata può essere tolto dal fornitore senza preavviso: il primo segno è un fallback a ogni turno.
- Con `fallback_providers: []` lo stesso errore non si vede come fallback: il turno fallisce.
- `--restricted` ignora i permessi delle impostazioni utente e progetto, e segue i collegamenti simbolici prima di decidere.
- L'evento `init` di `--output-format stream-json` elenca strumenti e server MCP: è una prova migliore di ciò che il modello racconta di sé.

## Errors & Solutions

| Error | Cause | Solution |
|-------|-------|----------|
| HTTP 400, codice 1210 su `glm-5.3` | Z.ai non accetta più `medium` | `reasoning_effort: high` (o `low`, `max`) |
| `invalid_params` dalla CLI | Combinazione di opzioni della prova, causa non isolata | Rilanciare con le sole `-Q --reasoning -q` |
| CLI ferma fino al timeout su tre profili | Attesa del gateway in `_ensure_gateway_session`, causa non indagata | Aperto |

## Final State

I due profili con fallback usano di nuovo `glm-5.3`. Gli esecutori leggono solo le cartelle dichiarate; 18 prove automatiche passate.

## Open Questions

- Perché la CLI resta in attesa del gateway sui profili specialisti?
- Segnalare a monte che `medium` va tolto da `GLM53_EFFORTS`?
