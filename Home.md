```py
gen = genererujCenoveUdajeDleKU()
gen.paramaters = { 'ku': 73892, 'rok': 2020, 'mesic_od': 1, 'mesic_do': 3 }

@property
def parameters(self):
   ...

# or
gen.paramaters_from_file('params.json')

{
'ku': 73892,
'rok': 2020,
'mesic_od: 1,
'mesic_do: 2
}
```