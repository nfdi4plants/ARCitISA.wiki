Building Blocks are necessary to sustain ontology information in an [Annotation table](https://github.com/nfdi4plants/Swate/wiki/Docs02-Annotation-Table) and they are designed to follow the core idea behind the [ISA-Tab](https://isa-specs.readthedocs.io/en/latest/isatab.html) format, altough simplified.

1. [Usage](#Usage)
    1. [Adding a Building Block](#adding-a-building-block)
    2. [Adding/Changing Unit of existing Building Block](#addingchanging-unit-of-existing-building-block)
2. [Building Block Types](#building-block-types)
    1. [Input Building Block/ Source Name](#input-building-blocksource-name)
    2. [Descriptive Building Blocks](#descriptive-building-blocks)
        1. [Parameter](#parameter)
        2. [Factor](#factor)
        3. [Characteristic](#characteristic)
    3. [Output Building Blocks](#output-building-blocks)
        1. [Sample Name](#sample-name)
        2. [Data File Name](#data-file-name)

# Usage

1. Navigate to the `Building Blocks` tab in the <a href="images/UserDocs/Swate-Overlay-Exp.jpg" target="_blank">navbar</a>.
2. This page shows two functions, one to add new building blocks and one to update existing building blocks with a unit.

## Adding a Building Block

<p align="center">
<img src="images/UserDocs/Swate-AddBuildingBlock-Exp.jpg?v31.01.22" height="300">
</p>

3. Choose the type of building block you want to add (A). For more information on building block types, click [here](#building-block-types).
4. If you chose a [descriptive building block](#descriptive-building-blocks) type, use searchfield (B) to [search for a Ontology Term](https://github.com/nfdi4plants/Swate/wiki/docs04-Ontology-Term-Search). This term together with your building block type describes your workflow.
    - Example 1: `Parameter [instrument model]` will describe any mass spectrometry instrument model used in your workflow ([source](http://www.ontobee.org/ontology/MS?iri=http://purl.obolibrary.org/obo/MS_1000031)).
    - <details><summary>Example 1 | Table</summary>
        <p>

        | Parameter [instrument model] 	| Term Source REF (MS:1000031) 	| Term Accession Number (MS:1000031) 	|
        |------------------------------	|------------------------------	|------------------------------------	|

        </p>
        </details>
    - Example 2 with unit: If you want to add a building block with a unit, check box (C) and use searchfield (D) to look for a fitting unit term. `Factor [temperature]` and `degree Celsius` as unit.
    - <details><summary>Example 2 with unit | Table</summary>
        <p>

        | Factor [temperature] 	| Unit 	| Term Source REF (PATO:0000146) 	| Term Accession Number (PATO:0000146) 	|
        |----------------------	|------	|--------------------------------	|--------------------------------------	|

        </p>
        </details>
5. Click 'Add building block' to insert the building block in an existing [`Annotation Table`](https://github.com/nfdi4plants/Swate/wiki/docs02-Annotation-Table). To the right of any currently selected column of the table. 
    - 👀 Swate will automatically skip any, by default, hidden columns.
6. Any input or output building block will only add a <u>single</u> column, any descriptive building block will add <u>three</u> columns or <u>four</u> column if it is created with a unit.

<br>

## Adding/Changing Unit of existing Building Block

<br>

# Building Block Types

Swate and the ARC feature a set of six defined Building Block types. They can be split into input, descriptive and output Building Blocks and you can find additional information on the [nfdi4plant](https://nfdi4plants.github.io/AnnotationPrinciples/) website.

## Input Building Block/Source Name

**Definition:** This is the only input column type and each `Annotation Table` **MUST** contain this column once. 

**Expected Values:** Unique identifier for input.
- **MUST** be unique in the overlaying ARC.
- **MAY** be sample name (think what you would write on the sample in the lab) or file name.
- If the same sample/extract/file is referenced anywhere else in the ARC it **MUST** always be referenced by this identifier.

**Examples:**

<details><summary>Example | Sample pooling.</summary>
<p>

| Source Name  	| Parameter [...]  	| Sample Name  	|
|---	|---	|---	|
| MinimalChlamy1  	| ...  	|  MinimalChlamyHarvested1 	|
| MinimalChlamy2  	| ...  	|  MinimalChlamyHarvested1 	|
| MinimalChlamy3  	| ...  	|  MinimalChlamyHarvested2 	|
| MinimalChlamy4  	| ...  	|  MinimalChlamyHarvested2 	|

- 👀 This example shows a sample pooling, in which two source samples are pooled into one output sample. This can also be done in reverse, where one source can be split into multiple output samples.

</p>
</details>

<details><summary>Example | From physical sample to data file.</summary>
<p>

| Source Name  	| Parameter [...]  	| Data File Name  	|
|---	|---	|---	|
| MinimalChlamyProteins1  	| ...  	|  minimal1.mzLite 	|
| MinimalChlamyProteins2  	| ...  	|  minimal2.mzLite 	|
| MinimalChlamyProteins3  	| ...  	|  minimal3.mzLite 	|
| MinimalChlamyProteins4  	| ...  	|  minimal4.mzLite 	|

</p>
</details>

<details><summary>Example | From data file to data file.</summary>
<p>

| Source Name  	| Parameter [...]  	| Data File Name  	|
|---	|---	|---	|
|  minimal1.mzLite  	| ...  	|  minimal1.prot 	|
|  minimal2.mzLite  	| ...  	|  minimal2.prot 	|
|  minimal3.mzLite  	| ...  	|  minimal3.prot 	|
|  minimal4.mzLite  	| ...  	|  minimal4.prot 	|

</p>
</details>

<br>

## Descriptive Building Blocks

**General Definition:** 
- These Building Blocks **MAY** be added multiple times, but each Building Block combination **MUST** be unique.
- These Building Blocks **MUST** concist of either <u>three</u> columns, or <u>four</u> columns in case they are created with the unit option. 
    - Of which one column, the <u>main column</u> is visible, while the othere <u>reference columns</u> are hidden by default. 
<details><summary>Additional in-depth information.</summary>
<p>

#### About Table Headers

- The main column **MUST** start with `Parameter `, `Characteristic ` or `Factor `. This **MUST** be followed by squared brackets containing a Term name (`[term name]`). If <u>any</u> of the columns of the building block cannot be created, due to Excel requiring unique table headers, one **MUST** add a `#number` between the Term name and the closing squared bracket. Such as `Parameter [term name#1]`. This **MUST** be done for all columns of the building block except the unit column. `#number` must be an positive integer.
    - In the abstract case we have for example `Parameter` and `Factor` with the same Term, only the reference columns would not be unique, but we still add the `#number` to all column header, such as: `Parameter [instrument model#2]`, ``Term Source REF (MS:1000031#2)``, ``Term Accession Number (MS:1000031#2)``
- The columns of a building block **MUST** always be in the following order: main column, unit column (optional), Term Source REF, Term Accession Number.
- Unit column headers **MUST** start with `Unit ` and be made unique with a `(#number)`, such as `Unit`, `Unit (#1)`, `Unit (#2)`, `Unit (#42)`. They **MAY** use ascending numbers. `#number` must be an positive integer.
- The Term Source REF column header **MUST** start with `Term Source REF `, followed by a bracket which **MUST** contain the short Term identifier for the main column, if existing.
    - Example: `Parameter [instrument model]` is the main column, then `Term Source REF (MS:1000031)` must be the Term Source REF.
    - Example free text input. If the main column was created with free text input, such as `Characteristics [free text input]`, the Term Source REF **MUST** be created with an empty bracket `Term Source REF ()`. In this case, headers **MUST** be made unique, by adding `#number` in the empty brackets. For example `Parameter [free text input#2]` and `Term Source REF (#2)`.
- The Term Accession Number column header **MUST** follow the same rules as Term Source REF column headers, with the only difference to replace `Term Source REF ` with `Term Accession Number `.

#### About Table Body

- The table body for a main column with unit **MUST** have the unit as custom number format. This has to be done in the following format `0,00 "unit term name"`.
- Any building block **MAY** contain a Term as value or free text input.
- If a building block has an unit, the unit term name **MUST** be written in the unit column. In this case unit term source ontology and `purl.obolibrary.org` link must be written in Term Source REF and Term Accession Number.

| Parameter [temperature] 	| Unit           	| Term Source REF (PATO:0000146) 	| Term Accession Number (PATO:0000146)      	|
|-------------------------	|----------------	|--------------------------------	|-------------------------------------------	|
| 12,00 degree Celsius    	| degree Celsius 	| UO                             	| http://purl.obolibrary.org/obo/UO_0000027 	|

- If a building block contains an existing Term it **MUST** contain the source ontology name under Term Source REF and a `purl.obolibrary.org` link under Term Accession Number. The link must be created, such as `http://purl.obolibrary.org/obo/{ontology identifier}`, where `{ontology identifier}` **MUST** be replaced with the term unique identifier, with an underscore instead of a colon.
    - Example: `SCIEX instrument model (MS:1000121)` would result in `http://purl.obolibrary.org/obo/MS_1000121`
    - Full example:

| Parameter [instrument model] 	| Term Source REF (MS:1000031) 	| Term Accession Number (MS:1000031)        	|
|------------------------------	|------------------------------	|-------------------------------------------	|
| SCIEX instrument model       	| MS                           	| http://purl.obolibrary.org/obo/MS_1000121 	|

- In the case of any free text input all missing information **MUST** be filled with `user-specific`.
    - Example: 

| Parameter [instrument model] 	| Term Source REF (MS:1000031) 	| Term Accession Number (MS:1000031) 	|
|------------------------------	|------------------------------	|------------------------------------	|
| free text input              	| user-specific                	| user-specific                      	|

- 
    - Example with unit free text input:

| Parameter [day light exposure] 	| Unit    	| Term Source REF (PECO:0007163) 	| Term Accession Number (PECO:0007163) 	|
|--------------------------------	|---------	|--------------------------------	|--------------------------------------	|
| 12,00 bananas                  	| bananas 	| user-specific                  	| user-specific                        	|


</p>
</details>

<br>

### Parameter

**Definition:** Any workflow parameters defining the exact workflow.  

**Expected Values:** **MAY** be any from text, integer or float numbers with or without unit.

**Examples**

<details><summary>Example | Instrument Model.</summary>
<p>

| Parameter [instrument model] 	| Term Source REF (MS:1000031) 	| Term Accession Number (MS:1000031)        	|
|------------------------------	|------------------------------	|-------------------------------------------	|
| SCIEX instrument model       	| MS                           	| http://purl.obolibrary.org/obo/MS_1000121 	|

</p>
</details>

<details><summary>Example | Free text input.</summary>
<p>

| Parameter [Very important   unknown parameter] 	| Term Source REF () 	| Term Accession Number () 	|
|------------------------------------------------	|--------------------	|--------------------------	|
| very important unknown value                   	| user-specific      	| user-specific            	|

- 👀 This example shows free text input. If you cannot find any fitting Ontology Term for either/both Building Block or value you can simply insert free text input. The above table shows how such input would be inserted into an `Annotation table`.
- If you use `Add Building Block` or/and `Term search` to insert your free text input, Swate will handle all formatting for you.

<p align="center">
<img src="images/UserDocs/Swate-FreeTextInput-Exp.jpg?v31.01.202" height="200px">
</p>

</p>
</details>

<br>

### Factor

**Definition:** While `Parameter` and `Characteristic` will be used to describe so called <u>controlled variables</u>, `Factor` **MUST** be used to describe <u>independent variable</u> of your experiment

> **Example: Effect of fertilizer on plant growths.**
In a study measuring the influence of different quantities of fertilizer on plant growth, the <u>independent</u> variable would be the amount of fertilizer used. The <u>dependent variable</u> would be the growth in height or mass of the plant. The <u>controlled variables</u> would be the type of plant, the type of fertilizer, the amount of sunlight the plant gets, the size of the pots, etc. [(source)](https://en.wikipedia.org/wiki/Dependent_and_independent_variables#Examples)

**Expected Values:** **MAY** be any from text, integer or float numbers with or without unit.

**Examples**

<details><summary>Example | Temperature.</summary>
<p>

| Source Name 	| Factor [temperature] 	| Parameter [biological replicate] 	| Sample Name 	|
|-------------	|----------------------	|----------------------------------	|-------------	|
| plant1      	| 10.00 degree Celsius 	| 1                                	| extract1    	|
| plant2      	| 10.00 degree Celsius 	| 1                                	| extract2    	|
| plant3      	| 10.00 degree Celsius 	| 1                                	| extract3    	|
| plant4      	| 28.00 degree Celsius 	| 2                                	| extract4    	|
| plant5      	| 28.00 degree Celsius 	| 2                                	| extract5    	|
| plant6      	| 28.00 degree Celsius 	| 2                                	| extract6    	|

<details><summary>Extended table.</summary>
<p>

| Source Name 	| Factor [temperature] 	| Unit           	| Term Source REF (PATO:0000146) 	| Term Accession Number (PATO:0000146)      	| Parameter [biological replicate] 	| Term Source REF (MS:1001809) 	| Term Accession Number (MS:1001809) 	| Sample Name 	|
|-------------	|----------------------	|----------------	|--------------------------------	|-------------------------------------------	|----------------------------------	|------------------------------	|------------------------------------	|-------------	|
| plant1      	| 10,00 degree Celsius 	| degree Celsius 	| UO                             	| http://purl.obolibrary.org/obo/UO_0000027 	| 1                                	| user-specific                	| user-specific                      	| extract1    	|
| plant2      	| 10,00 degree Celsius 	| degree Celsius 	| UO                             	| http://purl.obolibrary.org/obo/UO_0000027 	| 1                                	| user-specific                	| user-specific                      	| extract2    	|
| plant3      	| 10,00 degree Celsius 	| degree Celsius 	| UO                             	| http://purl.obolibrary.org/obo/UO_0000027 	| 1                                	| user-specific                	| user-specific                      	| extract3    	|
| plant4      	| 28,00 degree Celsius 	| degree Celsius 	| UO                             	| http://purl.obolibrary.org/obo/UO_0000027 	| 2                                	| user-specific                	| user-specific                      	| extract4    	|
| plant5      	| 28,00 degree Celsius 	| degree Celsius 	| UO                             	| http://purl.obolibrary.org/obo/UO_0000027 	| 2                                	| user-specific                	| user-specific                      	| extract5    	|
| plant6      	| 28,00 degree Celsius 	| degree Celsius 	| UO                             	| http://purl.obolibrary.org/obo/UO_0000027 	| 2                                	| user-specific                	| user-specific                      	| extract6    	|

</p>
</details>

</p>
</details>

<br>

### Characteristic

**Definition:** Any workflow parameters describing the source sample.  

**Expected Values:** **MAY** be any from text, integer or float numbers with or without unit.

**Examples**

<details><summary>Example | Plant Growth template.</summary>
<p>

| Characteristics [Organism part] 	| Characteristics [age]       	| Characteristics [Developmental Stage] 	|
|---------------------------------	|-----------------------------	|---------------------------------------	|
| Leaf                            	| 28 days after germination   	| Mature                                	|
| Leaf                            	| 28 days after   germination 	| Mature                                	|
| Leaf                            	| 28 days after germination   	| Mature                                	|
| Leaf                            	| 28 days after   germination 	| Mature                                	|
| Leaf                            	| 28 days after germination   	| Mature                                	|
| Leaf                            	| 28 days after   germination 	| Mature                                	|

<details><summary>Extended table.</summary>
<p>

| Characteristics [Organism part] 	| Term Source REF (NFDI4PSO:0000032) 	| Term Accession Number (NFDI4PSO:0000032)  	| Characteristics [age]       	| Term Source REF (NFDI4PSO:0000033) 	| Term Accession Number (NFDI4PSO:0000033) 	| Characteristics [Developmental Stage] 	| Term Source REF (NFDI4PSO:0000070) 	| Term Accession Number (NFDI4PSO:0000070) 	|
|---------------------------------	|------------------------------------	|-------------------------------------------	|-----------------------------	|------------------------------------	|------------------------------------------	|---------------------------------------	|------------------------------------	|------------------------------------------	|
| Leaf                            	| PO                                 	| http://purl.obolibrary.org/obo/PO_0025034 	| 28 days after germination   	| user-specific                      	| user-specific                            	| Mature                                	| user-specific                      	| user-specific                            	|
| Leaf                            	| PO                                 	| http://purl.obolibrary.org/obo/PO_0025034 	| 28 days after   germination 	| user-specific                      	| user-specific                            	| Mature                                	| user-specific                      	| user-specific                            	|
| Leaf                            	| PO                                 	| http://purl.obolibrary.org/obo/PO_0025034 	| 28 days after germination   	| user-specific                      	| user-specific                            	| Mature                                	| user-specific                      	| user-specific                            	|
| Leaf                            	| PO                                 	| http://purl.obolibrary.org/obo/PO_0025034 	| 28 days after   germination 	| user-specific                      	| user-specific                            	| Mature                                	| user-specific                      	| user-specific                            	|
| Leaf                            	| PO                                 	| http://purl.obolibrary.org/obo/PO_0025034 	| 28 days after germination   	| user-specific                      	| user-specific                            	| Mature                                	| user-specific                      	| user-specific                            	|
| Leaf                            	| PO                                 	| http://purl.obolibrary.org/obo/PO_0025034 	| 28 days after   germination 	| user-specific                      	| user-specific                            	| Mature                                	| user-specific                      	| user-specific                            	|

</p>
</details>

</p>
</details>

<br>

## Output Building Blocks

**General Definition:** Each `Annotation Table` **MUST** contain exactly one output column.

**Expected Values:** as in [Source Name](#input-building-blocksource-name).

**Examples:** as in [Source Name](#input-building-blocksource-name).

### Sample Name

**Definition:** Use this building block type to reference any samples your experimental workflow produced.

### Data File Name

**Definition:** Use this building block type to reference any samples your computational workflow produced.