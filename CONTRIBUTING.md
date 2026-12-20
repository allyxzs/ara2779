# Contributing to ARA 2779 — Habitat Guardian · Dogs

Thank you for helping dogs live in safer, kinder places. ARA 2779 is local-first and trilingual (EN/PT/ES); contributions should protect habitat welfare, privacy and language parity.

## Principles
- **Local-first:** observations, habitat plans and exports stay on the user's device unless the user explicitly chooses to share a summary. Do not add trackers, accounts or mandatory cloud services.
- **Habitat welfare first:** shade, clean water, dry rest, safety, choice and enrichment come before aesthetics. Never recommend punishment, tethering as a solution, or designs that trap a dog without escape routes.
- **Protect sensitive locations:** never commit exact addresses or coordinates of vulnerable community dogs, dens, litters or informal shelters, and never include faces, licence plates or identifiable homes in examples or images.
- **Wildlife and neighbours:** consider escape routes for birds, cats and small mammals, secure food waste, and neighbour agreements in any habitat guidance.

## i18n parity (EN/PT/ES)
Every user-facing string, guide section and scenario summary must exist in English, Portuguese and Spanish with the same meaning. If you change one language, update the other two in the same pull request and note any term you were unsure about (for example shade cloth / tela de sombra / malla de sombra).

## Tests
Run the test suite before opening a pull request:

```sh
node tests/run.mjs
```

All tests must pass. If you add a feature, add or update a test that covers it without requiring network access or real location data.

## Pull requests
Keep changes small and specific, describe the habitat problem you are solving, list the languages you touched, and confirm `node tests/run.mjs` passes. Use fictional streets and dogs in examples.

## Português
Contribua mantendo o princípio local-first, paridade i18n EN/PT/ES, bem-estar do habitat (sombra, água limpa, descanso seco, segurança, escolha e enriquecimento) e sem publicar localizações sensíveis. Rode `node tests/run.mjs` antes do pull request.

## Español
Contribuye manteniendo el principio local-first, paridad i18n EN/PT/ES, bienestar del hábitat (sombra, agua limpia, descanso seco, seguridad, elección y enriquecimiento) y sin publicar ubicaciones sensibles. Ejecuta `node tests/run.mjs` antes del pull request.
