# Varianta 1

## Krok 1 - generovat sestavu
```py
gen = genererujCenoveUdajeDleKU(username, passwd)
gen.paramaters = { 'ku': 73892, 'rok': 2020, 'mesic_od': 1, 'mesic_do': 3 }

@property
def parameters(self):
   ...

# or
gen.get_paramaters_from_file('params.json')

{
'ku': 73892,
'rok': 2020,
'mesic_od: 1,
'mesic_do: 2
}

id = gen.process() # -> raise exception on error
```

## Krok 2 - seznam sestav

```py
sez = seznamSestav(username, passwd, id) -> raise exception on invalid id (?)
stav = sez.process() # -> raise exception on error
print(stav) # pouze pro informaci
```

## Krok 3 - vrat sestav

```py
vrat = vratSestavu(username, passwd, id)
stav = vrat.process()
print(stav)
vrat.write_output("/cesta/k/adresari") -> /cesta/k/adresari/id_mesic.csv
```

## Krok 4 - smaz sestavu

```py
smaz = smaztSestavu(username, passwd, id)
stav = smaz.process()
print(stav)
```

## ctios

Note 1: input

```json
[
"m+o3Qoxrit4ZwyJIPjx3X788EOgtJieiZYw/eqwxTPERjsqLramxBhGoAaAnooYAliQoVBYy7Q7fN2cVAxsAoUoPFaReqsfYWOZJjMBj/6Q=",
"\nmSH6sS5yv6vA2jEOtyHeXaXIJpC2m0Ai56aKzsVmEphUNyjFQYgC8MOLnu3+3Zugm8JQW2AJqEJYcSiqXdPbnb/03PKgyNkYWaS876wv0tg="
]
```

Note 2: write_output

```py

cti = CtiOsCsv(user, passwd)
...
cti.write_output("/cesta/k/souboru.csv")
```

# Varianta 2

```py
gen = genererujCenoveUdajeDleKU(username, passwd)
gen.paramaters = { 'ku': 73892, 'rok': 2020, 'mesic_od': 1, 'mesic_do': 3 }

gen.process()

gen.wrote_output("/cesta/k/adresari")
```
