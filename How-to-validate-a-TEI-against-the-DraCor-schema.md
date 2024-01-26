So you have a TEI XML and want to check if its ready for DraCor. Typically if your DraCor corpus is already on [dracor github](https://github.com/dracor-org), the automatic validation action will be set up and initiated with each push. That's enough. But if for some reason you want to check on your own, here are two ways:

## With Oxygen

1. include the `<?xml-model href="https://dracor.org/schema.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?>` declaration at the beginning of your TEI file 
1. Open the TEI file in Oxygen
1. When Oxygen warns if it is allowed to connect to https://dracor.org/schema.rng (the The application tried to connect to https://dracor.org/schema.rng. warning), click Allow ![pic](https://raw.githubusercontent.com/DanilSko/mytestrepo/master/Screenshot%202024-01-26%20at%2012.34.01.png)
1. If 'Validation successful', you're good to go. If 'Validation failed', check the validation errors in the 'Results' submenu. ![pic](https://raw.githubusercontent.com/DanilSko/mytestrepo/master/Screenshot%202024-01-26%20at%2018.13.55.png)

## With Python

```
#!/usr/bin/env python
# coding: utf-8
from lxml import etree
# reading the XML
with open('somefilename.xml') as some_xml:
    doc = etree.parse(some_xml)
# reading the dracor RNG schema against which to validate
with open('schema.rng') as schema:
    relaxng_doc = etree.parse(schema)
relaxng = etree.RelaxNG(relaxng_doc)
if relaxng.validate(doc):
    print('valid')
else:
    print('Invalid')
log = relaxng.error_log
print('Errors:')
print(log)
```
NB schema.rng should be in the working directory ([download here](https://dracor.org/schema.rng))