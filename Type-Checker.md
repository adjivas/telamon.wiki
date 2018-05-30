Set:
- **multiple_name_set**: A set name is unique
- **missing_key_set**: A set should always have the keys: *type*, *id_type*, *id_getter*, *iterator*, *getter* (see paragraph 3.3.1 Program Representation Declaration)
- A set is configurable by only one [parametric set](https://github.com/ulysseB/telamon/blob/master/telamon-gen/cc_tests/src/parametric_set.exh)
  - **missing_parametric_set**: This parametric set should be defined

Define-Enum:
- **multiple_name_enum**: A set enum is unique
- **multiple_name_field**: A field from a enum is unique.
- A enum is configurable by one or two [parametric set](https://github.com/ulysseB/telamon/blob/master/telamon-gen/cc_tests/src/parametric_set.exh)
  - **missing_parametric_set**: This parametric set should be defined
- A enum [alias](https://github.com/ulysseB/telamon/blob/master/telamon-gen/cc_tests/src/single_enum.exh#L9) : 
