# CI och releaseautomation

CI (`.github/workflows/ci.yml`) kör vid push, pull request och manuell dispatch. Den verifierar SHA-256 för GPT Byggaren 1.7.1, installerar den kanoniska motorn, kör lint, modellrobusthet, regressionstester, statistikmotorns självtest och projekthygien. Därefter byggs och valideras åtta ZIP: projekt, Chat, OpenAI Plugin, Claude Projects, Claude Skills, Claude Plugin, OpenCode och statistik-Engine. Handoff-kontrollen jämför Engine-resurser och kör självtest från uppackad Engine. Claude Plugin kontrolleras för manifest och start-skill.

Release (`.github/workflows/release.yml`) kör samma gates med versionsnummer från publicerad release-tagg, exempelvis `v1.7.0`, och laddar upp samtliga åtta ZIP-filer, `SHA256SUMS.txt` och `DELIVERY-MANIFEST.json`. Custom GPT är ett historiskt källkontrakt, inte ett aktivt distributionsmål. GitHub Actions och faktiska hosttester måste granskas separat från lokala strukturella tester.
