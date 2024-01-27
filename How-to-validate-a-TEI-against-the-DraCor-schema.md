So you have a TEI XML and want to check if its ready for DraCor. Typically if your DraCor corpus is already on [dracor github](https://github.com/dracor-org), the automatic validation action will be set up and initiated with each push. That's enough. But if for some reason you want to check on your own, here are two ways:

## With Oxygen

1. include the `<?xml-model href="https://dracor.org/schema.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?>` declaration at the beginning of your TEI file 
1. Open the TEI file in Oxygen
1. When Oxygen warns if it is allowed to connect to https://dracor.org/schema.rng (the The application tried to connect to https://dracor.org/schema.rng. warning), click Allow ![pic](https://raw.githubusercontent.com/DanilSko/mytestrepo/master/Screenshot%202024-01-26%20at%2012.34.01.png)
1. If 'Validation successful', you're good to go. If 'Validation failed', check the validation errors in the 'Results' submenu. ![pic](https://raw.githubusercontent.com/DanilSko/mytestrepo/master/Screenshot%202024-01-26%20at%2018.13.55.png)

## With Python
first install the lxml library (e.g. with `pip install lxml`). Then execute this code

```
from lxml import etree

def validate_xml(xml_file, rng_schema):
    try:
        xml_doc = etree.parse(xml_file)
        rng_doc = etree.parse(rng_schema)
        rng_validator = etree.RelaxNG(rng_doc)

        if rng_validator.validate(xml_doc):
            print(f"{xml_file} is valid against {rng_schema}")
        else:
            print(f"{xml_file} is not valid against {rng_schema}")
            print("Validation errors:")
            for error in rng_validator.error_log:
                print(f"  Line {error.line}, Column {error.column}: {error.message}")

    except etree.XMLSyntaxError as e:
        print(f"Error parsing XML file: {str(e)}")
    except etree.XMLSchemaError as e:
        print(f"Error parsing RNG schema: {str(e)}")

# Example usage
xml_file_path = "someteifile.xml"
rng_schema_path = "schema.rng"

validate_xml(xml_file_path, rng_schema_path)
```
[schema.rng](https://dracor.org/schema.rng)) should be in the working directory (or alter the 'rng_schema_path' variable if it's somewhere else)
someteifile.xml should be in the working directory (or alter the 'xml_file_path' variable)