## CLI

Krok 1:

```
ogrinfo data.vfk
```

Krok 2:

```
./ctios.py --user u1 --passwd p1 [--limit posidenti.txt] --db data.db
```

### Vylepseni

* vyzadani hesla ze standardniho vstupu, pokud neni zadana volba `--passwd`
* `--vfk data.vfk` misto `--db data.db`
* pri volbe `--limit` zkontrolovat, zda posidenti existuji v databazi

## Knihovna