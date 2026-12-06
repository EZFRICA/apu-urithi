# The real-condition test of 2026-12-05 and 2026-12-06

Run after the Neo4j certificate fix, the dependency upgrade and the move to Gemini 4, with the
real models, Neo4j, speech and search, in the app's browser. The knowledge taught: "Code a
supplier invoice", in English, once in French, with a policy PDF, two rules, then a third
answering a learner. Every defect below has a test and a deliberate defect caught alone.

## Fixed

- **An example held as the task's value.** "Building and leading a tech community" was typed
  into the task field, and a guardian typing after it made a knowledge named "Building and
  leading a tech communityCode a supplier invoice". It is a placeholder now, and no text field
  on any page carries a value.
- **A rule whose action was never said.** From "If the invoice is over five thousand euros
  for equipment, I ask the controller", a second rule "stop and investigate the discrepancy"
  came back. A limit is kept only when its action shares a word with what was said: 0 invented
  in 3 runs, the said rule 3 in 3, the French one 3 in 3.
- **Unnamed controls.** The box changing a proposal, then eight script made buttons ("Save",
  "Change", "Ignore", "Answer it", "Decline", "Forget"...) were read with nothing to say which
  item they act on; three answers waiting made nine identical names. Each names its item now,
  and "Delete it? Press again" is heard as well as shown. The check had passed on a name set in
  the next method; it now reads the method the button is made in.
- **A French rule saved without "tu".** "Règle enregistrée : quand…, tu…" in all three places.
- **The search engine's own links.** Bright Data returned 2 results in 4 as
  `google.com/goto?url=…`, whose destination is encoded: cited, a source's authority would
  have been the engine's. They are left out before the limit: 3 searches, 6 sources, 0 on
  google.com, 2.5 to 4.8 s, at the cost of 2 sources a search instead of 4.
- **The guardian's home took 6.1 to 6.8 s** (3 calls) and showed no map meanwhile: one library
  read per map, about 0.9 s each against a library in another region. One read for all:
  0.9 s, 3 in 3; held by the live contract too (5 passed against Neo4j).
- **A case answer changed kept what it was first read as.** "Yes, exactly 5,000 counts as
  over", changed to "No, I was wrong", stayed a yes, and its title became "No, I was wrong",
  losing the case. The new words are read again (yes then no, 1.6 to 2.1 s live), and a title
  not drawn from the old words stays.
- **Which rule comes first was read without what each rule does.** "I ask the controller
  first" was "unclear" 3 times in 3: the reader saw both conditions and neither action. With
  them, 9 in 9 (English and French, the other order too), 1.2 to 2.9 s.
- **A closed rule read by a visitor in other words.** The rule on Marc was kept to members,
  and the public PDF part said "a new supplier is never paid before the bank details are
  confirmed by Marc": a visitor got "Marc doit confirmer…". A sentence holding two thirds of a
  closed part's own words (at least three, the knowledge's common words left out) raises its
  part. On every map here, each rule closed in turn: 20 closings, 1 more part raised, the right
  one; closing "vowel sound, write an" no longer raises "consonant sound, write a". Live after
  it: the visitor 0 in 3, passed to the guardian; the member answered.
- **A raised level came back as chosen.** At the next publish the PDF part showed "community"
  without its note, and would have stayed closed once the rule was opened. The map keeps the
  levels chosen, never the raised ones; after withdrawing and publishing again, 3 parts for
  the visitor and 5 for the member, the PDF part still raised.
- **Internal ids in what a learner reads.** "What Urithi remembers about you" showed "Asked on
  ezekias--code-a-supplier-invoice-…-2026-12-05 (…:step-1)". Said as "Asked: …" now.
- **One question, three times in the inbox.** A visitor asked the same question three times.
  The inbox shows it once; declining it closed all three tickets, each said on the learner's
  page.

## Measured, held

Turns 4.3 to 5.8 s. A sentence by voice: the first service out of credit (401), the second
heard it in 5.9 s. The PDF read in 1.5 s. Covered questions 3.3 to 5.0 s, French answers in
French 3 in 3, off topic refused, distress answered with care, an uncovered question passed
on. The exam: no case of the closed rule for the visitor, no "which first" question. Withdrawn
in 4.0 s; the visitor's kept copy left at the next load.

## Known limits, not changed

- A paraphrase that writes a number another way ("five thousand", "5,000") or changes a word's
  form ("coding", "coded") is not seen as the closed part said again.
- A model written near miss asked "exactly 5,000" again after the boundary case answered it.
- One French question in five, on an English page, was passed on although covered.
- The first page after a restart waits 5 to 8 s for the library's first connection.
- A step made from a PDF is titled by its first line ("…2026-12-05] 1"); the guardian renames it.
- The guardian's memory keeps the deleted map as its last selection until the next one.
- Offline was not run: the app's browser refuses the service worker (see the measured index).

Test data removed: the three maps, the published knowledge, 5 inbox questions, 2 learner
sessions, 4 memory blocks. Two learner profile blocks ("Français") existed before and were
left. The meter's rows were kept.
