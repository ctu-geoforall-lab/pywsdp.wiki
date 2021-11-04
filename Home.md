## Krok 1 - generovat sestavu
```py
gen = genererujCenoveUdajeDleKU()
gen.paramaters = { 'ku': 73892, 'rok': 2020, 'mesic_od': 1, 'mesic_do': 3 }

@property
def parameters(self):
   ...

@property
def id(self):
   return self._id # or raise exception

# or
gen.get_paramaters_from_file('params.json')

{
'ku': 73892,
'rok': 2020,
'mesic_od: 1,
'mesic_do: 2
}

gen.process() # -> raise exception on error
```

## Krok 2 - seznam sestav

```py
sez = seznamSestav(gen.id) -> raise exception on invalid id
```

## ctios

```json
[
"m+o3Qoxrit4ZwyJIPjx3X788EOgtJieiZYw/eqwxTPERjsqLramxBhGoAaAnooYAliQoVBYy7Q7fN2cVAxsAoUoPFaReqsfYWOZJjMBj/6Q=",
"\nmSH6sS5yv6vA2jEOtyHeXaXIJpC2m0Ai56aKzsVmEphUNyjFQYgC8MOLnu3+3Zugm8JQW2AJqEJYcSiqXdPbnb/03PKgyNkYWaS876wv0tg="
]
