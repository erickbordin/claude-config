---
name: corrida-do-relogio
description: "Apple Watch e Garmin entram pelo Apple Saúde, sem tela no pulso; no ar desde 01/12/2026; falta validar no TestFlight"
metadata:
  type: project
---

Em 01/12/2026 o Erick escolheu: o relógio só grava (sem tela do SeuCorre no pulso), plugin próprio em Swift lendo o Apple Saúde, Garmin incluído sem mapa, corridas confirmadas no prompt do Gemini. PRs erickbordin/seucorre#234 e erickbordin/seucorre-site#17 mesclados em 01/12/2026, backend com a V31 no ar.

**Why:** "ninguém gosta de correr com o celular no bolso"; a API da Garmin estava com pedidos pausados.

**How to apply:** nada foi validado em aparelho: precisa da conta Apple paga, HealthKit ligado no App ID e alguém com o relógio no TestFlight. Etapas futuras possíveis: treino com blocos no app Exercício (WorkoutKit), app Connect IQ no Garmin, API da Garmin. Ligado a [[lancar-na-app-store]].
