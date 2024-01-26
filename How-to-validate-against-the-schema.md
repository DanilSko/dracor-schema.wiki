So you have a TEI XML and want to check if its ready for DraCor:

## With Oxygen

include the <?xml-model href="https://dracor.org/schema.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?> declaration at the beginning of your TEI file 
Open the TEI file in Oxygen
When Oxygen warns if it is allowed to connect to https://dracor.org/schema.rng (the The application tried to connect to https://dracor.org/schema.rng. warning), click Allow

If 'Validation successful', you're good to go. If 'Validation failed', check the validation errors in the 'Results' submenu.

