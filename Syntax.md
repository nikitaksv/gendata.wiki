## Tamplate Tags

Use these tags to generate data.

### Tag `{{ Name }}`

**Key:** `{{ Name }}`  
**Description:**: The `Name` tag is replaced by the name of the object or property  
**Example:**  
Text: `"qwerty_abcdef"`<br />Template: `{{ Name }}`<br />Result: `qwerty_abcdef`



### Tag `{{ Name.CamelCase }}`

**Key:** `{{ Name.CamelCase }}`  
**Description:**: The `Name.CamelCase` tag is replaced by the name of the object or property in `camelCase` format  
**Example:**  
Text: `"qwerty_abcdef"`<br />Template: `{{ Name.CamelCase }}`<br />Result: `qwertyAbcdef`



### Tag `{{ Name.PascalCase }}`

**Key:** `{{ Name.PascalCase }}`  
**Description:**: The `Name.PascalCase` tag is replaced by the name of the object or property in `PascalCase` format  
**Example:**  
Text: `"qwerty_abcdef"`<br />Template: `{{ Name.PascalCase }}`<br /> Result: `QwertyAbcdef`



### Tag `{{ Name.SnakeCase }}`

**Key:** `{{ Name.SnakeCase }}`  
**Description:**: The `Name.SnakeCase` tag is replaced by the name of the object or property in `snake_case` format  
**Example:**  
Text: `"qwertyAbcdef"`<br />Template: `{{ Name.SnakeCase }}`<br />Result: `qwerty_abcdef`



### Tag `{{ Name.KebabCase }}`

**Key:** `{{ Name.KebabCase }}`  
**Description:**: The `Name.KebabCase` tag is replaced by the name of the object or property in `kebab-case` format  
**Example:**  
Text: `"qwerty_abcdef"`<br />Template: `{{ Name.KebabCase }}`<br />Result: `qwerty-abcdef`



### Tag `{{ Name.DotCase }}`

**Key:** `{{ Name.DotCase }}`  
**Description:**: The `Name.DotCase` tag is replaced by the name of the object or property in `dot.case` format  
**Example:**  
Text: `"qwerty_abcdef"`<br />Template: `{{ Name.DotCase }}`<br />Result: `qwerty.abcdef`



### Tag `{{ Properties }}`

**Key:** `{{ Properties }}`  
**Description:**: Tag no printer. The `Properties` tag start loop properties of object. The `Name` and `Type` tags act on the property inside the loop  
**Example:**  
JSON: `{"qwerty_abcdef": 1}`<br />Template: `{{ Properties }}{{ Name }}{{ /Properties }}`<br />Result: `qwerty_abcdef`



### Tag `{{ /Properties }}`

**Key:** `{{ /Properties }}`  
**Description:**: The `/Properties` tag end loop properties of object.  
**Example:**  




### Tag `{{ Type }}`

**Key:** `{{ Type }}`  
**Description:**: The `Type` tag is replaced by the type of the object or property. The type is formatted based on the specified programming language or custom mapping  
**Example:**  
JSON: `{"qwerty_abcdef": 1}`<br />Template: `{{ Properties }}{{ Name }} {{ Type }}{{ /Properties }}`<br />Result: `qwerty_abcdef int`



### Tag `{{ Type.Doc }}`

**Key:** `{{ Type.Doc }}`  
**Description:**: Tag no printer. The `Type.Doc` tag is replaced by the type of the object or property. The type is formatted based on the specified programming language or custom documentation type mapping  
**Example:**  
PHP Example:<br />JSON: `{"qwerty_abcdef": [1]}`<br />Template: `{{ Properties }}{{ Name }} {{ Type.Doc }}{{ /Properties }}`<br />Result: `qwerty_abcdef int[]`



### Tag `{{ Type.IsArray }}`

**Key:** `{{ Type.IsArray }}`  
**Description:**: The `Type.IsArray` begin tag is condition `if type == "array"`  
**Example:**  
JSON: `{"qwerty_abcdef": [1]}`<br />Template: `{{ Properties }}{{ Type.IsArray }}{{ Name }}[]{{ /Type.IsArray }}{{ /Properties }}`<br />Result: `qwerty_abcdef[]`



### Tag `{{ /Type.IsArray }}`

**Key:** `{{ /Type.IsArray }}`  
**Description:**: Close tag for `{{ Type.IsArray }}`  
**Example:**  




### Tag `{{ Type.IsObject }}`

**Key:** `{{ Type.IsObject }}`  
**Description:**: The `Type.IsObject` begin tag is condition `if type == "array"`  
**Example:**  
JSON: `{"qwerty_abcdef": {"a":true}}`<br />Template: `{{ Properties }}{{ Type.IsObject }}*{{ Name }}{{ /Type.IsObject }}{{ /Properties }}`<br />Result: `*qwerty_abcdef`



### Tag `{{ /Type.IsObject }}`

**Key:** `{{ /Type.IsObject }}`  
**Description:**: Close tag for `{{ Type.IsObject }}`  
**Example:**  




### Tag `{{ SPLIT }}`

**Key:** `{{ SPLIT }}`  
**Description:**: Tag no printer. This tag marks the location of the subtemplate.<br />If a subtemplate is specified, then the generator generates all child objects according to the subtemplate  
**Example:**  
JSON: `{"rootObject":{"childObject":{"qwerty":true}}}`<br />Template: ```header text {{SPLIT}}{{ Properties }}{{ Name.PascalCase }} {{ Type }}{{ /Properties }} {{ /SPLIT}}```<br />Result: ```header text RootObject RootObject ChildObject ChildObject Qwerty bool```



### Tag `{{ /SPLIT }}`

**Key:** `{{ /SPLIT }}`  
**Description:**: Close tag for `{{ SPLIT }}`  
**Example:** 