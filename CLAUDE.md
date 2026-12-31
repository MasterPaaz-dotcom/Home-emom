# HOME EMOM
PWA ya mazoezi ya nyumbani (Kiswahili/English). HTML, CSS na JS tupu: hakuna framework, build wala npm. Faili zote ziko flat kwenye root. Accounts, points, leaderboard na 1v1 ziko Supabase.

## Ramani (tafuta kwa grep, usisome `app.js` yote)
| Unachotafuta | Mahali |
|---|---|
| Mazoezi na reps | `app.js`: `PROGRAMMES` (women, men, mama), `ADVANCED`, `EXLIB`, `KM`/`KEGEL` |
| Tafsiri za Kiswahili | `app.js`: `SW`, `REPS_SW`, `WARM_SW`; helper `T('English')` na `L(en, sw)` |
| Hesabu ya timer | `app.js`: `calc`, `start`, `tick`, `finish` |
| Server | `app.js`: `rpc(...)`, ujumbe wa makosa `ERR`, foleni ya offline `flushQueue` |
| Leaderboard / history / admin | `app.js`: `openBoard`, `openHistory`, `openAdmin` |
| 1v1 | `app.js`: `openDuel`, `duAct`, `loadAdmDuels` |
| Screens | `index.html`: `<section id="..." class="view">`; hubadilishwa na `show(id)` |
| Rangi | juu ya `style.css` |
| SQL | `v10.sql`; `v13.sql` (1v1) iko ndani ya `home-emom-v15.zip` tu |

Historia ya versions iko `readme.md` (v2-v13) na `README.md` (v17). Soma ukiihitaji tu.

## Sheria
- Ukibadili faili lolote la app, pandisha version sehemu zote: `VERSION` kwenye `service-worker.js`; `EMOM_JS` kwenye `app.js`; `style.css?v=`, `app.js?v=` na `page v` kwenye `index.html`. Bila hivyo simu zinaweza kubaki na app ya zamani.
- Maandishi mapya ya UI yawe na English na Kiswahili.
- Zoezi jipya: ongeza `ex-<jina>.svg` na uiorodheshe kwenye `FILES` ya `service-worker.js`. Faili moja lisipopatikana, install ya offline inafeli.
- Usiondoe ukaguzi wa usalama wa MAMA (ruhusa ya daktari) wala ule wa kawaida kabla ya zoezi la kwanza.
- Data ya mtumiaji (kama jina) ipite kwenye `esc()` kabla ya `innerHTML`.
- Repo isiwe na siri. `SB_KEY` ni publishable key; usiweke service key kamwe.
- Muulize Mp kwanza kabla ya kubadili database ya Supabase au kufuta data. Usijaribu signup, login au points kwenye database halisi bila ruhusa.

## Jikague kabla ya kukabidhi
1. `node --check app.js && node --check service-worker.js`
2. `grep -n "EMOM_JS =\|VERSION =\|?v=\|page v" app.js service-worker.js index.html`: namba zote zilingane.
3. `python3 -m http.server 8123`, fungua kwa Playwright (390x844): hakuna error, na sehemu iliyobadilishwa inafanya kazi kwa EN na SW.
4. Mwambie Mp ulichojaribu na ambacho hukujaribu. Ikifeli mara 3, simama umwambie.

## Kuchunga tokens
- Soma sehemu inayohusika tu. Usisome SVG, PDF au zip bila sababu.
- Usitumie subagents bila Mp kuomba. Kazi kubwa: mpango mfupi kwanza.
- Jibu kwa Kiswahili rahisi, fupi.
