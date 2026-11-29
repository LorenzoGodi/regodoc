# Rilascio e versione fissata

Come si costruisce e si pubblica una versione di regodoc, e come chi lo usa, Rego per primo,
installa proprio quella versione verificandone le impronte (contratto, §11: «Copia fissata del
motore»).

## Che cosa costruisce la CI

A ogni commit il job «pacchetto riproducibile e installazione con le impronte» della CI:

1. installa flit_core con `pip install --require-hashes` da `tools/requirements/build.txt` e,
   con quell'interprete e `REGODOC_TEST_BUILD=1`, lancia le prove della costruzione
   (`tests/test_packaging.py`), che negli altri job si saltano: due costruzioni uguali, file
   non tracciati che restano fuori, `--commit` e la ricostruzione dei commit dei rilasci, con
   le impronte annunciate nella tabella qui sotto;
2. costruisce con `tools/build_release.py --check` il wheel `regodoc-<versione>-py3-none-any.whl`
   e l'archivio sorgente `regodoc-<versione>.tar.gz`, con la data dell'ultimo commit come
   `SOURCE_DATE_EPOCH`; li costruisce una seconda volta con un'altra umask e ne confronta i
   byte; controlla nei metadati del wheel la versione e `License-Expression: Apache-2.0`;
3. scrive `SHA256SUMS`, nella forma di `sha256sum`;
4. installa il wheel con la sua impronta in un ambiente pulito, prova `regodoc info` e lancia
   tutte le prove con il motore importato dal wheel invece che da `src/`
   (`REGODOC_TEST_INSTALLED=1`): un file che manca nel wheel, o diverso da quello del
   sorgente, le fa fallire;
5. carica i tre file come artefatto `regodoc-<commit>`, con lo SHA completo del commit.

Nella stessa corsa il job «TeX sull'immagine di riferimento», sulla base dell'immagine di Rego e
con i suoi pacchetti TeX, scarica quell'artefatto e installa il wheel in un venv suo con
`--require-hashes` sull'impronta calcolata dal job del pacchetto, e la scrive nel log. Poi
lancia tutte le prove contro il wheel installato, con TeX obbligatorio, e
`tools/check_install.py`, che avvia il motore come lo avvia Rego: `info` con i controlli
della sezione «La versione fissata in Rego», poi `validate`, `canon` e `build` in PDF del
pacchetto d'esempio, ciascuno con `-I -B`, stdin da `/dev/null`, una cartella corrente vuota,
solo `PATH` e `TMPDIR` nell'ambiente e il gruppo di processi ucciso allo scadere del tempo
dichiarato più 10 secondi (contratto, §2.2 e §2.3).

Chiunque può rifare la costruzione dallo stesso commit e ottenere gli stessi byte. Lo
strumento costruisce dai file del commit estratti con `git archive`, non dall'albero di
lavoro: modifiche non committate e file non tracciati restano fuori, e lo strumento lo dice.
Basta un checkout del commit, anche non pulito:

```sh
python3 -m venv .venv-build
.venv-build/bin/python -m pip install --require-hashes --no-deps -r tools/requirements/build.txt
.venv-build/bin/python tools/build_release.py --out dist --check
```

`tools/build_release.py` vuole un `python3` di almeno 3.10: con 3.9 si ferma subito, alla
prima annotazione `str | None`, con un `TypeError`, prima di costruire qualunque cosa. Il
motore vuole 3.12, ma per costruirlo basta 3.10. Su un Mac il `python3` di sistema è 3.9.6;
l'ambiente di costruzione si crea allora con l'interprete di Homebrew:

```sh
/opt/homebrew/bin/python3.12 -m venv .venv-build
```

I due comandi che seguono restano gli stessi, perché usano l'interprete di `.venv-build`.

## Il rilascio

Lo fa Lorenzo, a mano; la versione non va su PyPI.

Il commit del rilascio non è per forza la testa di `main`: è il commit della consegna che ha
annunciato le impronte della versione, e `main` può essere andato avanti dopo, con commit che
non toccano il motore. Il wheel di un commit successivo ha lo stesso motore ma byte diversi
(date, `README.md` nei metadati, `RECORD`), quindi impronte diverse da quelle annunciate. Il
tag va sul commit del rilascio, non sulla testa.

1. **Scegliere il commit.** È quello della consegna con le impronte annunciate, registrato
   nella tabella qui sotto. Deve stare in `main`, con la CI verde, e `__version__` in
   `src/regodoc/__init__.py` in quel commit deve essere la versione da rilasciare, senza
   `.dev`. `git merge-base --is-ancestor` non scrive niente e risponde solo con il codice
   d'uscita, 0 se il commit sta in `main` e 1 se no; per vederlo:

   ```sh
   git fetch origin main
   git merge-base --is-ancestor 2a7d943 origin/main && echo "in main"
   ```
2. **Verificarlo.** Ricostruisce il pacchetto dai file di quel commit con lo strumento di oggi
   e confronta le impronte con quelle annunciate:

   ```sh
   .venv-build/bin/python tools/build_release.py --commit <commit> --out dist --check
   ```

   Lo strumento estrae i file del commit con `git archive`, quindi basta un checkout di `main`
   anche non pulito. Se le impronte non coincidono, il rilascio si ferma.
3. **Pubblicare.** Crea il tag annotato `v<versione>` su quel commit, non sulla testa di
   `main`, e lo spinge; per la 0.1.0, la 0.2.0, la 0.3.0, la 0.4.0 e la 0.5.0:

   ```sh
   git tag -a v0.1.0 2a7d943 -m "regodoc 0.1.0"
   git push origin v0.1.0
   git tag -a v0.2.0 794a2a1 -m "regodoc 0.2.0"
   git push origin v0.2.0
   git tag -a v0.3.0 ea0a224 -m "regodoc 0.3.0"
   git push origin v0.3.0
   git tag -a v0.4.0 231bc2b -m "regodoc 0.4.0"
   git push origin v0.4.0
   git tag -a v0.5.0 58541df -m "regodoc 0.5.0"
   git push origin v0.5.0
   ```

   Poi crea la release su GitHub da quel tag con i due file e `SHA256SUMS` della
   ricostruzione, oppure dell'artefatto `regodoc-<commit>` della CI di quel commit, verificato
   con `sha256sum -c SHA256SUMS`; nelle note della release copia il contenuto di
   `SHA256SUMS`.

| Versione | Commit del rilascio | Consegna | `SHA256SUMS` |
|---|---|---|---|
| 0.1.0 | `2a7d943` | L7 | vedi sotto |
| 0.2.0 | `794a2a1` | L16 | vedi sotto |
| 0.3.0 | `ea0a224` | L18 | vedi sotto |
| 0.4.0 | `231bc2b` | L19 | vedi sotto |
| 0.5.0 | `58541df` | L20 | vedi sotto |

```text
a96095e8de0098e1cb1e6fc2a5232bb7a83555178b802f3503f07f7316636c49  regodoc-0.1.0-py3-none-any.whl
190c6c87833b9d782263bf3e038328566d41dbeec8351a40a7bc9462c070925c  regodoc-0.1.0.tar.gz
```

```text
7a3185ff62d06bfda71d7a5758295866d568b8fd7ec5d837fa737db80c2bfcfb  regodoc-0.2.0-py3-none-any.whl
57304ecd103d8967e4b44136dce40f2f472e052185b87a82577e28ecb504572b  regodoc-0.2.0.tar.gz
```

```text
1c18fac696931fa6505f852c504750d8ac729fc80b623ac8d7142a68f6257248  regodoc-0.3.0-py3-none-any.whl
e620dc996d5c1232206968ee62c1a13db14175628a45053a284d3b3d16bdf4e8  regodoc-0.3.0.tar.gz
```

```text
f8fd9a5746bc444dc1451a1ba2570f7985b80378bd0ece0e1ea345012f0ee716  regodoc-0.4.0-py3-none-any.whl
b6b1164a20afbeee375b4be2631c4bb8d330e2d06301365175e00e4c94d53ca3  regodoc-0.4.0.tar.gz
```

```text
406e613869f7e6af963406e85cd55f8d67e027cd11920c6494fb08a6e28bf657  regodoc-0.5.0-py3-none-any.whl
327ae1dad9ab2e15ce1872b27cde86b2783f6bd58db8b33b535c5d8374a11121  regodoc-0.5.0.tar.gz
```

Una prova del job del pacchetto ricostruisce a ogni commit i commit dei rilasci di questa
tabella e confronta le loro impronte con queste.

**La versione dopo il rilascio.** Dopo il tag, `main` resta alla versione rilasciata finché
non entra il primo commit che cambia il motore, cioè un file sotto `src/regodoc/` (in
`__init__.py` conta tutto tranne la riga di `__version__`). Quel commit, o uno dello stesso
lotto, porta `__version__` a una versione `.dev` successiva: `0.1.1.dev0` dopo `0.1.0`, o
`0.2.0.dev0` se il lotto aggiunge funzioni. Così un wheel costruito da `main` dopo il rilascio
non porta il numero della release. I commit che non toccano il motore, come documenti, prove
e strumenti, lasciano la versione com'è. Il commit del rilascio successivo toglie `.dev`.
`tools/check_version.py --base origin/main`, nel job d'igiene della CI, rifiuta un lotto che
cambia il motore sopra una versione rilasciata senza alzarla, e ogni versione che scende o
non ha la forma `N.N.N` o `N.N.N.devN`.

## La versione fissata in Rego

Rego non installa il wheel: usa una copia vendorizzata di `src/regodoc`, in `tools/regodoc`
del suo repository, con `LICENSE`, un manifesto con il commit e l'impronta di ogni file e uno
script che la verifica; la gestisce Rego. La copia viene da un tag di rilascio solo dal pin di
F5-o, con il tag `v0.2.0`; la versione che fissa la sceglie Rego, che la sposta alla 0.3.0
dopo il rilascio. L'installazione del
wheel con la sua impronta, qui sotto, vale per gli altri usi del motore. Per Rego valgono
comunque il controllo di `info`, il `--contract` e la sezione «Immagine di Rego» per i
pacchetti TeX, l'ambiente, l'avvio e il limite di tempo.

Chi installa il wheel della release lo mette nel proprio ambiente virtuale, con un file di
requisiti che porta l'indirizzo del file e la sua impronta, presa da `SHA256SUMS` della
release:

```text
regodoc @ https://github.com/LorenzoGodi/regodoc/releases/download/v0.5.0/regodoc-0.5.0-py3-none-any.whl \
    --hash=sha256:<impronta del wheel>
```

```sh
python -m pip install --require-hashes --no-deps -r requirements-regodoc.txt
python -I -B -m regodoc --contract 1 info
```

`--no-deps` è sicuro: il motore non ha dipendenze. Dopo ogni installazione chi chiama legge
`info` e controlla almeno `version`, che `contracts` contenga il contratto che usa, `expat` non
più vecchio di `expat_min` e `grammars`; poi chiama sempre il motore con `--contract`
(contratto, §2.1 e §5).

Per cambiare versione si cambiano indirizzo e impronta nello stesso file e si rilegge `info`;
per tornare indietro segue le condizioni del contratto, §11.

## Immagine di Rego

Questa sezione è solo documentazione: il Dockerfile di Rego lo cambia Rego, non questo
repository. Qui c'è quello che l'immagine deve dare al motore perché funzioni come lo prova la
CI (job «TeX sull'immagine di riferimento») e come lo promette il contratto.

**Base e pacchetti.** La stessa base della CI, `python:3.12-slim` su Debian trixie fissata per
digest, con i pacchetti apt, senza i raccomandati:

```text
lmodern texlive-latex-base texlive-latex-recommended texlive-latex-extra
texlive-fonts-recommended texlive-fonts-extra texlive-lang-italian texlive-pictures
texlive-science
```

Le versioni apt non sono fissate: la riproducibilità dei PDF si verifica sull'immagine con due
compilazioni dello stesso pacchetto (contratto, §10).

**Installazione.** In Rego il motore è la copia vendorizzata del tag (sezione precedente),
in sola lettura nell'immagine. `python -I` esclude `PYTHONPATH` e la cartella corrente, quindi
la cartella che contiene `regodoc` deve stare sul percorso dei moduli dell'interprete, per
esempio con un file `.pth` nel suo `site-packages`, che `-I` legge comunque. Per gli altri usi,
un venv dedicato al motore, per esempio `/opt/regodoc`, creato con l'interprete dell'immagine;
il wheel della release si installa con il file di requisiti della sezione precedente,
`--require-hashes --no-deps`, durante la costruzione dell'immagine. In tutti e due i casi i
file del motore appartengono a root e il servizio non può scriverci.

**Esecuzione.** Il servizio che chiama il motore gira con un utente non root. Per ogni
chiamata:

- l'interprete del venv con `-I -B -m regodoc --contract 1` e `--json`;
- stdin da `/dev/null` e come cartella corrente una cartella temporanea vuota;
- nell'ambiente solo `PATH`, che deve contenere `pdflatex`, `TMPDIR`, una cartella
  scrivibile e pulita del servizio, e, se serve, `SOURCE_DATE_EPOCH`: il motore ignora ogni
  altra variabile (contratto, §2.2);
- un gruppo di processi suo (`start_new_session`), ucciso per intero con `SIGKILL` allo
  scadere di `resources.time_seconds` del comando più 10 secondi, trattando il caso come
  codice 3 con `regodoc.limit.time` (contratto, §2.3).

`tools/check_install.py` fa esattamente questo, ed è il riferimento da cui copiare:

```sh
python3 tools/check_install.py --python /opt/regodoc/bin/python --version 0.5.0
```

**Controllo di `info`.** All'avvio del servizio, o alla costruzione dell'immagine, Rego legge
`info` e confronta almeno questi campi; per la 0.5.0 i valori attesi sono:

```json
{
  "version": "0.5.0",
  "contract": 1,
  "contracts": [1],
  "expat_min": "2.6.0",
  "grammars": {"current": "rego/2", "read": ["rego/1", "rego/2"]},
  "commands": {
    "build": "ready",
    "canon": "ready",
    "import": "ready",
    "info": "ready",
    "upgrade": "ready",
    "validate": "ready"
  },
  "resources": {
    "enforced": true,
    "memory_bytes": 1073741824,
    "memory_enforced_on": ["linux"],
    "time_seconds": {
      "build": 300, "canon": 60, "import": 60, "info": 5, "upgrade": 60, "validate": 30
    }
  }
}
```

Per la 0.4.0 valgono gli stessi valori con `"version": "0.4.0"`: le figure in PDF della 0.5
cambiano le capacità e i limiti, non questi campi. Per la 0.3.0, la versione fissata in Rego
finché non la sposta, valgono gli stessi valori con `"version": "0.3.0"` e senza `import`, né
in `commands` né in `time_seconds`; per la 0.2.0, anche con
`"grammars": {"current": "rego/1", "read": ["rego/1"]}`.

`expat` dipende dalla libreria dell'interprete e non ha un valore atteso: deve essere almeno
`expat_min`, confrontando le versioni come numeri (`2.10.0` è più recente di `2.6.0`). Un
esempio sintetico del controllo, lo stesso di `info_problems` in `tools/check_install.py`:

```python
def info_problems(info: dict, version: str) -> list[str]:
    def number(text: str) -> tuple[int, ...]:
        return tuple(int(part) for part in text.split("."))

    problems = []
    if info["version"] != version:
        problems.append("versione diversa da quella fissata")
    if 1 not in info["contracts"]:
        problems.append("il motore non supporta il contratto 1")
    if number(info["expat"]) < number(info["expat_min"]):
        problems.append("expat troppo vecchio")
    if "rego/1" not in info["grammars"]["read"]:
        problems.append("il motore non legge la grammatica rego/1")
    return problems
```

Con un problema il servizio non usa il motore e lo segnala; non prova a chiamarlo comunque.
