> NOTE: This is a simple rough draft for developers to plan the vocabulary autofill, and can be deleted soon

## Material Possible Categories
* [material identifiers](https://criptapp.org/keys/material-identifier-key/)
    * `identifier`

* [material properties](https://criptapp.org/keys/material-property-key/)
    * `property`

* [material properties](https://criptapp.org/keys/material-property-key/) : attributes
    * `property: attribute`

* [material properties](https://criptapp.org/keys/material-property-key/) : relations
    * `property:relation`

* [material properties](https://criptapp.org/keys/material-property-key/) : [conditions](https://criptapp.org/keys/condition-key/)
    * `property:condition`

* [material properties](https://criptapp.org/keys/material-property-key/) : [citation type](https://criptapp.org/keys/citation-type/)
    * `property:type`

* [material properties](https://criptapp.org/keys/material-property-key/) : [property methods](https://criptapp.org/keys/property-method/)
    * `property: method`

* `use_existing`

* [material keywords](https://criptapp.org/keys/material-keyword/)?

---


## Process
* [process property](https://criptapp.org/keys/process-property-key/)
    * `property`

* [process property](https://criptapp.org/keys/process-property-key/) : [property methods](https://criptapp.org/keys/property-method/)
   *`property:method`

* [condition](https://criptapp.org/keys/condition-key/)
    * `condition`

* [process property](https://criptapp.org/keys/process-property-key/) : [condition](https://criptapp.org/keys/condition-key/)
    * `property: condition`

---


## Software Configuration Sheet
* [algorithm](https://criptapp.org/keys/algorithm-key/) ✅ 

| algorithm                        |
|----------------------------------|
| advanced_sampling                |
| no units                         |
| pick an algorithm from this link |




* [algorithm](https://criptapp.org/keys/algorithm-key/) : [parameter](https://criptapp.org/keys/parameter-key/)
    * `algorithm: parameter` ✅ 



* [algorithm](https://criptapp.org/keys/algorithm-key/): citation
    * `relation`

| relation                                 |
|------------------------------------------|
| algorithm:citation                       |
| no units                                 |
| pick from *name column of citation sheet |


---


## Computational_Process
* relation

| relation  |
|-----------|
| algorithm |
| ....      |


* [property](https://criptapp.org/keys/computational-process-property-key/)
    * `property` ✅ 

* [condition](https://criptapp.org/keys/condition-key/)
    * `condition`

* [property](https://criptapp.org/keys/computational-process-property-key/) : [condition](https://criptapp.org/keys/condition-key/)
    * `property: condition`

* [property](https://criptapp.org/keys/computational-process-property-key/): citation
    * `property: relation`

* citation
    * `relation`

* ingredient: [quantity](https://criptapp.org/keys/quantity-key/)
    * `relation: quantity` or `relation` ?

* software_configuration
    * `relation` ?


---
## Reference
* [data model diagram](https://pubs.acs.org/doi/suppl/10.1021/acscentsci.3c00011/suppl_file/oc3c00011_si_001.pdf#page=17)