# MicroTrack

Supplement-Tracker der mvs2-App-Familie: <https://mvs2-bot.github.io/MicroTrack/>

- **Heute:** Einnahmen nach Zeitfenstern abhaken, Menge wählen (z. B. 1–2 Kapseln), Bei-Bedarf-Mittel notieren, Abstände (z. B. Eisen ↔ Kaffee) als Hinweis.
- **Vorrat:** Reichweite in Tagen, Nachkauf-Hinweis, Einkaufsliste, „Nachgefüllt“.
- **Verlauf:** 14/30-Tage-Raster, Einnahmetreue, Serie.
- **Labor:** Laborwerte mit Referenzband, Kernbefunde, Kontrolltermine.
- **Plan:** Supplements, Zeitfenster, Import einer `supplements.json`, Sicherung als JSON.

Login über das gemeinsame Konto; Zugang vergibt der Admin (App `microtrack`, Rolle member). Alle Daten sind privat pro Konto (RLS).
Schema: Repo `supabase-core`, Migration `…_microtrack_core`.
