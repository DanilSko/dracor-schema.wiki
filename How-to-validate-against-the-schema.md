So you have a TEI XML and want to check if its ready for DraCor:

## With Oxygen

1. include the `<?xml-model href="https://dracor.org/schema.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?>` declaration at the beginning of your TEI file 
1. Open the TEI file in Oxygen
1. When Oxygen warns if it is allowed to connect to https://dracor.org/schema.rng (the The application tried to connect to https://dracor.org/schema.rng. warning), click Allow ![pic](https://raw.githubusercontent.com/DanilSko/mytestrepo/master/Screenshot%202024-01-26%20at%2012.34.01.png)
1. If 'Validation successful', you're good to go. If 'Validation failed', check the validation errors in the 'Results' submenu.

## With Python

