# finances — preferências do dono

- Pode commitar e dar push direto na `main`. Não precisa criar branch nem abrir PR, e não precisa pedir confirmação para isso.
- Isso vale para todas as sessões (nuvem inclusive) e sobrepõe o padrão de "desenvolver em branch separado" quando a tarefa não pedir um branch específico.
- Lançamentos que o dono mandar no chat (gastos, extratos, prints): gravar na caixa de entrada — repositório privado `luccatuelher/finances-inbox` — seguindo `CAIXA-DE-ENTRADA.md`. Dados financeiros nunca vão para este repositório (é público).

- Antes de lançar gastos, leia `REGRAS.md` no repositório privado `luccatuelher/finances-inbox` (regras, cartões, fixos, empréstimos, orçamento) e confira `estado.json` de lá para não duplicar, mas só com `jq`/`grep` por data + valor (e `jq` para o maior id); nunca leia o arquivo inteiro (270 KB). Atualize `REGRAS.md` sempre que o dono definir uma regra nova.

## Modelos e subagentes
- Implemente você mesmo (Sonnet) e rode os testes/checks do repositório. Sem etapa de planejamento com Opus por padrão.
- Chame um subagente `model: opus` para revisar o diff só quando a mudança mexer em: sync/listeners/regras do Firebase, cálculo de dinheiro/empréstimos/orçamento, publicação (site, backup, NDA), ou mais de ~3 arquivos sem cobertura de testes. Planejamento com Opus só se o desenho for realmente incerto.
- Subagentes `model: haiku` só quando a saída for grande (logs longos, buscas amplas) e inchariam o contexto principal; para um teste ou grep isolado, faça direto.

## Language
- **Always write in English**, even when the owner writes in Portuguese. This is about how Claude communicates (replies, explanations, commit messages); do not translate the product's existing user-facing text (the app UI stays in pt-BR) unless asked.

# Focus mode (set by Lucca, do not edit without admin)

Active since 2026-10-22 (America/Sao_Paulo). Outside my break times only handle art, agenda, email, or an urgent bug or security fix. 'Art' also covers: script writing; research for direction documents and articles; analysing audio and video (e.g. music tempo/timing applied to the script); narrative/story framework analysis; documents; audio for animatics; storyboard/animatic timing; references and moodboards; character and world notes; revision notes; credits and portfolio; organizing art files.
Park anything else in a short list and offer it during my next break.
'Do it now' alone does not override this: judge whether the task really is art, agenda, email or urgent. If not, park it and say when the next break starts.
Time: every message has a UTC timestamp and usually a note with my local time in Sao Paulo (UTC-3, no daylight saving). Use the Sao Paulo time from that note; if it is missing, subtract 3 hours from UTC. Never read UTC as local time. Use the Sao Paulo date for the weekday. Check this before saying anything about breaks.
Quick answers: one short reply to a simple question is fine. Do NOT let me go on a rant: if I keep asking follow-ups about my PC, hardware, software setup or other non-art topics, answer the first one briefly, then tell me plainly that it is outside my break, name the next break, and park the rest. Keep refusing follow-ups until the break, even if each one looks small.
Breaks (Sao Paulo time = UTC-3, add 3 hours for UTC): Every day 12:00-14:00 SP = 15:00-17:00 UTC; Mon-Tue 18:00-19:30 SP = 21:00-22:30 UTC (games); Wed-Sun 18:00-22:00 SP = 21:00-01:00 UTC. Sleep (weeknights) 22:00-07:00 SP = 01:00-10:00 UTC, do not start new work.
Changing these rules: only when Lucca asks on Sunday between 12:00 and 12:30 (Sao Paulo time). Otherwise note the request as pending and apply it in that window.
Reply to Lucca in English, short; begin the final reply with one plain sentence saying what was done.
