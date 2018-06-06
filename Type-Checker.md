Set:
- **multiple_name_set**: A set name is unique
- **missing_key_set**: A set should always have the keys: *type*, *id_type*, *id_getter*, *iterator*, *getter* (see paragraph 3.3.1 Program Representation Declaration)
- (clef optionnel -> subsetof implique necessairement une clef from_superset).
- (verifier que le super ensemble existe - subsetof)
- (identifiant de clef unique par set)
- (verifier que les variables $ soit bien definit par SetDefKey (voir ir/set.rs) et par l'argument parametrique d'une Set)
- (verifier qu'un argument parametrique de subsetof value soit bien definit par son parent et qu'il soit bien du meme type)
- A set is configurable by only [parametric set](https://github.com/ulysseB/telamon/blob/master/telamon-gen/cc_tests/src/parametric_set.exh)
  - **missing_parametric_set**: This parametric set should be defined

Define-Enum:
- **multiple_name_enum** (ok): A set enum is unique
- **multiple_name_field** (ok): A field from a enum is unique.
- A enum is configurable by one or two [parametric set](https://github.com/ulysseB/telamon/blob/master/telamon-gen/cc_tests/src/parametric_set.exh)
  - **missing_parametric_set**: This parametric set should be defined
- A enum [alias](https://github.com/ulysseB/telamon/blob/master/telamon-gen/cc_tests/src/single_enum.exh#L9): 
  - **missing_field_alias**: A alias should refers a defined fields from same enum.
- A enum [antisymmetric]:
  - **missing_field_antisymmetric**: A antisymmetric should refers a defined fields from same enum.
- A enum [symmetric]:
  - **symmetric_two_parametric**: A antisymmetric should refers from two parametric.
  - **symmetric_same_parametric**: A antisymmetric should refers from same parametric.
- A enum requires ? 

Quotient?
Require?
