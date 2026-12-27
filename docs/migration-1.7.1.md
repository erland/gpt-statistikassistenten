# Migration till GPT Byggaren 1.7.1

- Källprojektet inventerades och alla 262 filer verifierades mot GitHub. Originalet är oförändrat.
- Originalmotorns integritetskontroll och självtest passerade. Kopierande migration installerade motorn och utökade från fem till sex aktiva runtime-mål. `claude_projects` normaliserades till `claude_project`.
- Claude Plugin använder `statistikassistenten:start` och tre tidigare domänskills. Distributionsnamn saknar `gpt-`-prefix.
- Statistikmotorns deklarerade resurser, självtest och canonical statistikbeteende bevarades. Skillresurser deklareras explicit efter inventering av 29 deklarerade runtime-skript: källskill får planerare/adaptrar; kvalitet får kalkyl/kvalitetsgate; presentation får export/kvalitetsgate. Källregister och metodreferens är gemensamma eftersom kärnan använder dem. Inga interna byggskript paketeras som runtimeverktyg.
- Äldre byggverktyg i `tools/gpt_builder/` bevaras som historik tills eventuell separat städning; CI anropar nu den versionslåsta kanoniska motorn. Gamla migrations- och testdokument bevaras för spårbarhet.
- Värdmiljö och live-API har inte testats; funktionell runtimeparitet påstås inte. CI och release måste verifieras på GitHub före releasegodkännande.

## Lokala verifieringar

- Regressionstest: 150 passerade; en deprecation-varning i beroendet anyio/pytest.
- Kanonisk lint: 0 fel, 0 varningar. Modellrobusthet och slutlig projekthygien: PASS.
- Sex runtime-distributioner, projekt-ZIP och separat Engine: byggda och validerade med aktuellt leveranskontrakt.
- Plugin/Engine: 32 deklarerade filer, integritet och självtest från uppackad Engine PASS.
- SHA-256 för samtliga åtta arkiv kontrolleras. CI/release och funktionell hostparitet ännu ej verifierade.
