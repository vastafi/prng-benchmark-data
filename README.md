# prng-benchmark-data

Date generate de repo-ul `prng-benchmark`: pentru fiecare combinație limbaj/metodă, **50 de repetări × 4.000.000 de cifre (0..9)**; plus cifrele lui **π** (50 de blocuri × 4.000.000 de zecimale) ca set de referință, în același format.

## Structură

```
data/<limbaj>/<metoda>/rep_01.txt.gz … rep_50.txt.gz   # câte 4.000.000 caractere 0-9 (gzip reproductibil, ~1,7 MB fiecare)
data/pi/pi_decimals/rep_01.txt.gz … rep_50.txt.gz      # câte 4.000.000 zecimale ale lui π
timings/<limbaj>.csv, timings/all.csv                  # lang,method,rep,seed,seconds
catalog.csv                                            # lang,method,rep,seeded,file,bytes,sha256
MANIFEST.sha256                                        # sha256sum -c MANIFEST.sha256
environment/<limbaj>.txt                               # versiunile limbajului/bibliotecilor (din tools/collect_env.sh)
tools/validate.py                                      # validare pe fișiere decomprimate
```

`rep_kk` = repetarea `kk` (1..50); `seed = kk` la metodele cu seed (`seeded=True`), cu o excepție: `cpp/minstd_rand_uid` folosește `seed = 48271^(kk·⌊(2^31−2)/50⌋) mod (2^31−1)`, ca repetările să nu se suprapună (perioada generatorului e 2^31−2). La π, `rep_k` = zecimalele `(k-1)·4.000.000+1 … k·4.000.000`.

## Citire

```python
import gzip
reps = []
for k in range(1, 51):
    with gzip.open(f"data/python/random_randint/rep_{k:02d}.txt.gz", "rt") as f:
        reps.append(f.read())          # șir de 4.000.000 cifre
```

## Descărcare

Arhivele cu datele (~12 GB, câte un `.tar` pe limbaj, plus `SHA256SUMS`) sunt atașate release-ului **v1.0**: https://github.com/vastafi/prng-benchmark-data/releases/tag/v1.0

```
tar -xf python.tar                       # creează python/<metoda>/rep_01.txt.gz … rep_50.txt.gz
shasum -a 256 -c SHA256SUMS --ignore-missing
```

Codul care a generat datele: https://github.com/vastafi/prng-benchmark

## Conținut

**128 de metode în 17 limbaje/aplicații + π**, fiecare cu 50 de repetări × 4.000.000 de cifre 0..9 (6.450 de fișiere de ~1,7 MB comprimat, inclusiv π, aproximativ 10 GB în total):

Python 14 · R 11 · Java 10 · Excel 9 · PHP 9 · C++ 8 · JavaScript 8 · Mathematica 8 · Rust 8 · C# 7 · Go 7 · Julia 7 · C 6 · Ruby 5 · F# 4 · Octave 4 · Perl 3 · π 1 (50 de blocuri).

Fișierul `identical_methods.csv` (din `prng-benchmark`, `tools/find_identical.py`) listează metodele care produc fișiere **identice** (14 grupuri; 128 de metode = 104 serii distincte). La analiză numără fiecare grup o singură dată.
Excel/VBA: `vba_rnd_int` folosește `Rnd -rep` (pe Mac, `Randomize` ignoră seed-ul); `Rnd` are perioadă 2^24, deci repetările se suprapun. Detalii în `prng-benchmark/excel/README.md`.
Datele sunt generate pe un MacBook (arm64, macOS); notează versiunile limbajelor în `environment/`. Seed-urile sunt reproductibile doar în aceeași versiune.
