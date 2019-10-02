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

```
   pos = [...]
 
   co = ctios('u1', 'p1')

   # zadani vstupu (volitelne)
   co.set_posidents(pos)
   # co.set_posidents_from_file('soubor.txt')

   # zadani vystupu
   co.set_db('data.db')   
   
   # poslat dotaz
   co.query()
```

Verze 1:

```
class ctios:
    # konstruktor
    def __init__(self, user, passwd)
       self.user = user
       ...

    def set_posidents(self, pos):
       self.posidents = pos

    def set_db(self, db):
       self.db = db
       # kdyz je definovan self.posidents, tak provest kontrolu

    def query(self):
      # 0. skonci vyjimkou pokud neni definovan self.db
      # 1. pokud nejsou definovani posidenti, nacist z db
      # 2. poslat dotaz na sluzbu (po 100 posidentech)
      # 3. vysledek dotazu (xml) prevest sql a ulozit db
      self._funkce()

   def _funkce(self):
      # ...
```