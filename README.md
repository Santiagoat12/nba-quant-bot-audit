# NBA Quant Bot v4.2.4 — estado para auditoría

Este snapshot contiene el desarrollo actual; la verificación visual final de v4.2.4 y el empaquetado de la versión siguen pendientes. No implica que se haya actualizado el proceso local del usuario.

Empieza por [AUDIT_CONTEXT.md](AUDIT_CONTEXT.md): alcance, cambios, limitaciones y pruebas. El repositorio no contiene credenciales, bases de datos, saldos ni historial personal de apuestas.

Instalación limpia en WSL:
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt pytest
cp .env.example .env
# Configura los valores de .env localmente.
python -m pytest
python run_all.py
```

El proceso permanece abierto. Panel: http://127.0.0.1:8000. Para detenerlo: Ctrl+C.

---

# NBA Quant Bot v4.2.1

Abre http://127.0.0.1:8000 y entra en **Partidos & candidatos** para ver toda la jornada, bajas y descartes. **Picks del modelo** se agrupa por partido. Las rotaciones sin resolver quedan en revisión.

Telegram: `/picks` para todos los partidos; `/candidatos SGA` para buscar un jugador.

```bash
cd ~/proyectos/nba-quant-bot-v4.2.1
source .venv/bin/activate
python run_all.py
```

[Qué cambió en v4.2.1](CHANGELOG_v4.2.1.md) · [Pruebas de la versión](RELEASE_CHECKS_v4.2.1.md)

---

# NBA Quant Bot v4.2.0

La instalación local está preparada en `~/proyectos/nba-quant-bot-v4.2.0`.

- Dashboard: http://127.0.0.1:8000
- **Cuotas & Casas**: contratos exactos de BetPlay, Rushbet, Betano y Stake. Las celdas vacías indican falta de cobertura. La referencia internacional se consulta por botones con coste indicado.
- **Registrar bet** guarda el monto y cuota que tomaste. Para registrar una decisión distinta de las sugerencias, marca la confirmación manual. No puede exceder el saldo disponible.
- **Mis apuestas** permite liquidar ganada, perdida o anulada y consultar aciertos, ROI y ganancia.
- **Laboratorio modelos** compara familias usando fechas posteriores al ajuste. **Ganador & Spread** permanece en papel.
- Telegram: `/bets`, `/bank`, `/ganada ID`, `/perdida ID`, `/anulada ID`. Usa `/start` para ver los comandos.

Arranque en WSL:
```bash
cd ~/proyectos/nba-quant-bot-v4.2.0
source .venv/bin/activate
python run_all.py
```

[Verificación v4.2.0](RELEASE_CHECKS_v4.2.0.md) · [Cambios](CHANGELOG_v4.2.0.md) · [Metodología y fuentes](RESEARCH_MODELS_v4.2.md)

---

# NBA Quant Bot Colombia — v4.2.0

Consulta [CHANGELOG_v4.2.0.md](CHANGELOG_v4.2.0.md) para cuotas, UI, registro de apuestas y Telegram, y [RESEARCH_MODELS_v4.2.md](RESEARCH_MODELS_v4.2.md) para las fuentes y la evaluación temporal.


Bot local de analisis cuantitativo de player props NBA para casas reguladas de Colombia (BetPlay, Rushbet, Stake CO, Betano CO), con API FastAPI, terminal web cuantitativa en tiempo real, SQLite y bot de Telegram cliente.

## Correcciones de auditoría v4.2.0

Consulta [CHANGELOG_v4.2.0.md](CHANGELOG_v4.2.0.md) para los cambios y el procedimiento de actualización en WSL. Esta versión incorpora predicciones inmutables, validación prospectiva, vigencia común, cierres por casa, privacidad financiera y presupuesto conjunto.

## Base estadística heredada de v4.1.0 (Minutos x Tasa + EWMA + Capa Alpha en Unidades)

- **Capa Alpha independiente del bankroll:** Tiers A/B/C, `alpha_score` (0-100) y tamano en unidades (`u`) no dependen del bankroll en COP.
- **Minutos x Tasa + Volumen NBA (`models/quant_v4.py`, `collectors/nba_stats.py`):** EWMA por vida media (7 juegos minutos, 16 juegos tasas), `3PA x 3P%` Beta-Binomial, Gamma-Poisson Bayesiana, Tracking opcional (`Potential Assists`, `Rebound Chances`) y perfil defensivo rival por stat (`opp_pts`, `opp_reb`, `opp_ast`, `opp_fg3a`).
- **Teoria de juegos y guardas NBA:** atenuacion por seleccion adversa (Glosten-Milgrom), confluencia cross-book, detector de regreso de lesion, volatilidad de minutos y fatiga B2B visita vs local.
- **Jornada cronologica y Backtest Walk-Forward:** `GET /api/nba/slate`, `GET /api/nba/insights` y `GET /api/analytics/backtest` (Brier, Log-Loss y curva de calibracion SVG en el dashboard).

### Base heredada y verificada de v3.3–v3.4

- **Distribuciones calibradas (`models/distributions.py`):**
  - Binomial Negativa / Poisson para conteos (`threes`, `assists`, `rebounds`).
  - Normal truncada en 0 calibrada por momento exacto (`E[X | X >= 0] == proyeccion`) mediante Brent root-finding y correccion de continuidad en lineas enteras de puntos.
  - CDF empírica para combinadas (`PRA`, `PR`, `PA`, `RA`) con pesos inclinados sobre conteos enteros y respaldo normal truncado. La mezcla se hace sobre masas incondicionales y las líneas .5 nunca tienen push.
- **Bootstrap conjunto Over/Under (`models/hybrid_engine.py`):**
  - Evalua `p_over` para Over y `p_under` para Under (corrige el bug critico donde todos los Under usaban `p_over`).
  - Incorpora incertidumbre conjunta en media y dispersion (Normal + Chi-cuadrado) y remuestreo empirico en combinadas.
- **Devigging Power, Push y Winner's Curse:**
  - `remove_vig_two_way` usa el metodo **Power** (`p_a^k + p_b^k = 1`), reduciendo el sesgo favorite-longshot en cuotas asimetricas.
  - El EV en lineas enteras descuenta `(1 - p_push)` tanto en el valor puntual como dentro del bootstrap.
  - Contraccion de EV (`ev_shrunk = max(0, ev - 0.50 * SE)`) y ajuste de Kelly por incertidumbre (Baker-McHale).
  - `BLOCK_NEEDS_REVIEW_STAKE=true`: picks con `ev < K_EDGE * SE` u one-sided reciben `stake = $0 COP` (`bettable = false`) y no consumen exposicion.
- **Proyeccion y Varianza:**
  - Respeta promedios reales de `0.0` en L5/L10 y elimina el doble conteo de minutos (el ajuste por rol se aplica solo al ancla de temporada).
  - Varianza empirica directa sin regresion OLS redundante, con filtro de partidos truncados por lesion (`<35%` de mediana de minutos) y shrinkage jerarquico en espacio de varianza (`sigma^2`).
  - Prioridad cuantitativa antes de consumir cupo de exposicion (Tier A apostable antes que Tier C).
- **CLV y Cierres:**
  - `build_closing_line_rows` incluye `player` en la clave para no perder cierres cuando varios jugadores comparten linea.
  - El scheduler de cierres solo marca un partido como capturado si realmente guardo filas y restaura el estado desde SQLite tras reiniciar.
- **Seguridad y Bot:**
  - `API_TOKEN` obligatorio en todos los `POST`, `GET /api/nba/contrast` y endpoints financieros (`GET /api/bankroll`, `/api/bets`, `/api/clv`, `/api/clv/{id}`, `/api/exposure`, `/api/analytics/validation`).
  - `_find_pick` exige coincidencia unica y `/bet` rechaza cuotas con desviacion >15% o picks `needs_review`.
  - TTL de 30 dias (`POSITIONS_TTL_DAYS`) en la cache `player_positions`.
- **Dashboard Web Quant (`api/static/index.html`):**
  - Interfaz redisenada por 4 pestanas (`Picks & Edge`, `Explorador de Lineas`, `Diagnostico & Embudo`, `Validacion & Bankroll`), inspector lateral estadistico con grafico SVG de game logs, cascada de proyeccion (waterfall) e intervalo bootstrap `[P05 - P95]`, banner destacado de snapshot `stale`/bloqueado y modal de `API_TOKEN`.

## Instalacion en WSL

```bash
cd ~/proyectos
unzip /mnt/c/Users/santi/Downloads/nba-quant-bot-v4.2.0.zip
cd nba-quant-bot-v4.2.0

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Define API_TOKEN (obligatorio) y credenciales opcionales en .env (NUNCA lo subas)
```

## Ejecucion

```bash
# API + bot de Telegram (si TELEGRAM_BOT_TOKEN y TELEGRAM_CHAT_ID son validos)
python run_all.py

# Solo API y dashboard
python run_all.py --api-only
```

Dashboard: <http://127.0.0.1:8000> (haz clic en el boton **API Token** en la esquina superior derecha para guardar tu token en el navegador y habilitar refrescos y metricas financieras).

Primer refresh (requiere `X-API-Token`):

```bash
curl -X POST -H "X-API-Token: TU_API_TOKEN" http://127.0.0.1:8000/api/nba/refresh
curl -X POST -H "X-API-Token: TU_API_TOKEN" "http://127.0.0.1:8000/api/nba/refresh?refresh_stats=true"
```

Consulta el progreso en `GET /api/nba/refresh/status`. Los `GET` de datos nunca disparan scraping y devuelven `404` si no hay snapshot.

## Endpoints principales

- **Lectura de mercado (sin token):** `/health`, `/`, `/api/nba/picks`, `/api/nba/events`, `/api/nba/markets`, `/api/nba/props`, `/api/nba/odds-history`, `/api/nba/player/{nombre}`, `/api/nba/injuries`, `/api/nba/b2b`.
- **Protegidos (`X-API-Token` o `Authorization: Bearer`):**
  - Escrituras: `POST /api/nba/refresh`, `POST /api/bankroll`, `POST /api/bets`, `POST /api/bets/{id}/settle`.
  - Financieros y validacion: `GET /api/bankroll`, `GET /api/bets`, `GET /api/clv`, `GET /api/clv/{bet_id}`, `GET /api/exposure`, `GET /api/analytics/validation`, `GET /api/nba/contrast`.

## Tests

```bash
pytest -v
```

## Validacion obligatoria en modo papel

Antes de apostar dinero real:
1. Registrar al menos **150 picks con CLV** (`>= 100` en Tier A) y **250 props liquidados** en modo papel.
2. Verificar en **Validación & Bankroll** que CLV de la misma casa supera +1% en Tier A y que las métricas prospectivas del modelo actual mejoran al mercado. Se exigen al menos 250 resultados distintos en 14 jornadas, mejora Brier con intervalo por jornada positivo, menor log-loss, ECE no peor y retorno simulado positivo. El detalle completo está en CHANGELOG_v4.2.0.md.
3. No relajar umbrales de EV, Kelly o `K_EDGE` para forzar volumen. El backtest sintético y las apuestas manuales sin predicción vinculada no cuentan como calibración prospectiva.
4. Registrar el conteo final mediante el formulario de Validación usando el ID del pick, una vez terminado el partido. La carga es manual, queda registrada y no liquida apuestas reales.

## Limitaciones conocidas

- **Betano / Stake:** Betano usa fallback `hot/trending` (`sixPackBlocks`) y Stake conserva parser HTML porque sus endpoints JSON publicos devuelven 404. Ninguno aporta player props al modelo.
- **Props Kambi:** BetPlay y Rushbet son la fuente de player props. Los props live se capturan para visualizacion pero el motor los descarta.
- **Lesiones:** Los jugadores `OUT` bloquean sus propios props pero no suman bump a companeros (sus ausencias prolongadas ya estan en los game logs); solo `DOUBTFUL`/`QUESTIONABLE`/`GTD`/`DAY-TO-DAY` suman bump.
- **Push:** El motor descuenta `p_push` del EV en lineas enteras; la liquidacion real de un empate debe registrarse manualmente como `VOID`.

## Aviso

Herramienta de analisis cuantitativo en fase de validacion en modo papel. No constituye garantia de rentabilidad.
