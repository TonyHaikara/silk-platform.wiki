# Tables and fields

## isco_group 

| name            | type     | length | default | comment |
|-----------------|----------|--------|---------|---------|
| id              | INT      | 11     |         |         |
| concept_type    | VARCHAR  | 255    |         |         |
| concept_uri     | VARCHAR  | 255    |         |         |
| code            | VARCHAR  | 255    |         |         |
| preferred_label | LONGTEXT |        |         |         |
| alt_labels      | LONGTEXT |        | NULL    |         |
| in_scheme       | VARCHAR  | 255    | NULL    |         |
| description     | LONGTEXT |        |         |         |

## notification 

| name       | type     | length | default | comment |
|------------|----------|--------|---------|---------|
| id         | INT      | 11     |         |         |
| title      | VARCHAR  | 255    |         |         |
| is_read    | TINYINT  | 1      |         |         |
| created_at | DATETIME |        | NULL    |         |
| read_at    | DATETIME |        | NULL    |         |

## occupation 

| name                      | type     | length | default | comment |
|---------------------------|----------|--------|---------|---------|
| id                        | INT      | 11     |         |         |
| isco_group_id             | INT      | 11     | NULL    |         |
| concept_type              | VARCHAR  | 255    |         |         |
| concept_uri               | VARCHAR  | 255    |         |         |
| preferred_label           | LONGTEXT |        |         |         |
| alt_labels                | LONGTEXT |        |         |         |
| hidden_labels             | LONGTEXT |        | NULL    |         |
| status                    | VARCHAR  | 255    |         |         |
| modified_at               | DATETIME |        | NULL    |         |
| regulated_profession_note | VARCHAR  | 255    |         |         |
| scope_note                | VARCHAR  | 255    | NULL    |         |
| definition                | LONGTEXT |        | NULL    |         |
| in_scheme                 | LONGTEXT |        |         |         |
| description               | LONGTEXT |        | NULL    |         |
| code                      | VARCHAR  | 255    |         |         |

## occupation_skill 

| name          | type    | length | default | comment |
|---------------|---------|--------|---------|---------|
| id            | INT     | 11     |         |         |
| occupation_id | INT     | 11     |         |         |
| skill_id      | INT     | 11     |         |         |
| relation_type | VARCHAR | 255    |         |         |
| skill_type    | VARCHAR | 255    |         |         |

## occupation_translation 

| name            | type     | length | default | comment |
|-----------------|----------|--------|---------|---------|
| id              | INT      | 11     |         |         |
| occupation_id   | INT      | 11     |         |         |
| locale          | VARCHAR  | 10     |         |         |
| preferred_label | LONGTEXT |        |         |         |
| alt_labels      | LONGTEXT |        | NULL    |         |
| hidden_labels   | LONGTEXT |        | NULL    |         |
| definition      | LONGTEXT |        |         |         |
| description     | LONGTEXT |        | NULL    |         |

## position 

| name          | type     | length          | default | comment                                                                        |
|---------------|----------|-----------------|---------|--------------------------------------------------------------------------------|
| id            | INT      | 11              |         |                                                                                |
| user_id       | INT      | 10              | NULL    |                                                                                |
| creator_id    | INT      | 10              | NULL    |                                                                                |
| occupation_id | INT      | 11              | NULL    |                                                                                |
| name          | VARCHAR  | 255             |         |                                                                                |
| location      | VARCHAR  | 255             | NULL    |                                                                                |
| longitude     | VARCHAR  | 255             | NULL    |                                                                                |
| latitude      | VARCHAR  | 255             | NULL    |                                                                                |
| description   | LONGTEXT |                 | NULL    |                                                                                |
| salary        | DOUBLE   |                 | NULL    |                                                                                |
| currency      | ENUM     | 'euro','złoty' | NULL    |                                                                                |
| created_at    | DATETIME |                 | NULL    |                                                                                |
| start_at      | DATETIME |                 | NULL    |                                                                                |
| end_at        | DATETIME |                 | NULL    |                                                                                |
| score         | INT      | 10              |         | Champs dynamique pour calcul de pondération lors d'une recherche de formation |
| max_score     | INT      | 10              |         | Champs dynamique pour calcul de pondération lors d'une recherche de formation |
| completion    | INT      | 10              |         |                                                                                |
| is_visible    | TINYINT  | 1               | 1       |                                                                                |
| is_validated  | TINYINT  | 1               |         |                                                                                |
| validated_at  | DATETIME |                 | NULL    |                                                                                |
| is_rejected   | TINYINT  | 1               |         |                                                                                |
| rejected_at   | DATETIME |                 | NULL    |                                                                                |
| distance      | INT      | 10              |         | Champs dynamique pour calcul de pondération lors d'une recherche de formation |

## position_skill 

| name        | type | length | default | comment |
|-------------|------|--------|---------|---------|
| position_id | INT  | 11     |         |         |
| skill_id    | INT  | 11     |         |         |

## skill 

| name            | type     | length | default | comment |
|-----------------|----------|--------|---------|---------|
| id              | INT      | 11     |         |         |
| concept_type    | VARCHAR  | 255    |         |         |
| concept_uri     | VARCHAR  | 255    |         |         |
| skill_type      | VARCHAR  | 255    |         |         |
| reuse_level     | VARCHAR  | 255    |         |         |
| preferred_label | LONGTEXT |        |         |         |
| alt_labels      | LONGTEXT |        |         |         |
| hidden_labels   | LONGTEXT |        | NULL    |         |
| status          | VARCHAR  | 255    |         |         |
| modified_at     | DATETIME |        | NULL    |         |
| scope_note      | LONGTEXT |        | NULL    |         |
| definition      | LONGTEXT |        | NULL    |         |
| in_scheme       | LONGTEXT |        | NULL    |         |
| description     | LONGTEXT |        | NULL    |         |

## skill_translation 

| name            | type     | length | default | comment |
|-----------------|----------|--------|---------|---------|
| id              | INT      | 11     |         |         |
| skill_id        | INT      | 11     |         |         |
| locale          | VARCHAR  | 10     |         |         |
| preferred_label | LONGTEXT |        | NULL    |         |
| alt_labels      | LONGTEXT |        | NULL    |         |
| hidden_labels   | LONGTEXT |        | NULL    |         |
| definition      | LONGTEXT |        | NULL    |         |
| description     | LONGTEXT |        | NULL    |         |

## training 

| name                     | type     | length                          | default | comment                                                                        |
|--------------------------|----------|---------------------------------|---------|--------------------------------------------------------------------------------|
| id                       | INT      | 11                              |         |                                                                                |
| user_id                  | INT      | 10                              | NULL    |                                                                                |
| creator_id               | INT      | 10                              | NULL    |                                                                                |
| occupation_id            | INT      | 11                              | NULL    |                                                                                |
| name                     | VARCHAR  | 255                             |         |                                                                                |
| location                 | VARCHAR  | 255                             | NULL    |                                                                                |
| longitude                | VARCHAR  | 255                             | NULL    |                                                                                |
| latitude                 | VARCHAR  | 255                             | NULL    |                                                                                |
| duration_details         | VARCHAR  | 255                             | NULL    | Détails sur la durée                                                         |
| duration_value           | INT      | 10                              | NULL    | Valeur saisie dans l'unité indiquée                                          |
| duration_time_to_seconds | INT      | 11                              | NULL    | Durée convertie en secondes                                                   |
| duration_unity           | ENUM     | 'hours','days','weeks','months' | NULL    |                                                                                |
| description              | LONGTEXT |                                 | NULL    |                                                                                |
| price                    | DOUBLE   |                                 | NULL    |                                                                                |
| currency                 | ENUM     | 'euro','złoty'                 | NULL    |                                                                                |
| language                 | ENUM     | 'en','fr','it','pl'             | NULL    |                                                                                |
| created_at               | DATETIME |                                 | NULL    |                                                                                |
| start_at                 | DATETIME |                                 | NULL    |                                                                                |
| end_at                   | DATETIME |                                 | NULL    |                                                                                |
| has_sessions             | TINYINT  | 1                               |         |                                                                                |
| is_online                | TINYINT  | 1                               |         |                                                                                |
| is_online_monitored      | TINYINT  | 1                               |         |                                                                                |
| is_presential            | TINYINT  | 1                               |         |                                                                                |
| url                      | VARCHAR  | 255                             | NULL    |                                                                                |
| files                    | VARCHAR  | 255                             | NULL    |                                                                                |
| score                    | INT      | 10                              |         | Champs dynamique pour calcul de pondération lors d'une recherche de formation |
| max_score                | INT      | 10                              |         | Champs dynamique pour calcul de pondération lors d'une recherche de formation |
| completion               | INT      | 10                              |         |                                                                                |
| avg_mark                 | DOUBLE   |                                 | NULL    |                                                                                |
| total_mark               | INT      | 10                              |         |                                                                                |
| is_validated             | TINYINT  | 1                               |         |                                                                                |
| validated_at             | DATETIME |                                 | NULL    |                                                                                |
| is_rejected              | TINYINT  | 1                               |         |                                                                                |
| rejected_at              | DATETIME |                                 | NULL    |                                                                                |
| distance                 | INT      | 10                              |         | Champs dynamique pour calcul de pondération lors d'une recherche de formation |

## training_feedback 

| name        | type     | length | default | comment |
|-------------|----------|--------|---------|---------|
| id          | INT      | 11     |         |         |
| training_id | INT      | 11     |         |         |
| user_id     | INT      | 10     |         |         |
| mark        | INT      | 10     |         |         |
| comment     | LONGTEXT |        | NULL    |         |
| created_at  | DATETIME |        | NULL    |         |

## training_session 

| name        | type     | length | default | comment |
|-------------|----------|--------|---------|---------|
| id          | INT      | 11     |         |         |
| training_id | INT      | 11     |         |         |
| name        | VARCHAR  | 255    |         |         |
| location    | VARCHAR  | 255    | NULL    |         |
| duration    | VARCHAR  | 255    | NULL    |         |
| description | LONGTEXT |        | NULL    |         |
| price       | VARCHAR  | 255    | NULL    |         |
| start_at    | DATETIME |        | NULL    |         |
| end_at      | DATETIME |        | NULL    |         |
| url         | VARCHAR  | 255    | NULL    |         |
| files       | VARCHAR  | 255    | NULL    |         |

## training_session_skill 

| name                | type    | length | default | comment |
|---------------------|---------|--------|---------|---------|
| id                  | INT     | 11     |         |         |
| training_session_id | INT     | 11     |         |         |
| skill_id            | INT     | 11     |         |         |
| is_required         | TINYINT | 1      |         |         |
| is_to_acquire       | TINYINT | 1      |         |         |

## training_skill 

| name          | type    | length | default | comment |
|---------------|---------|--------|---------|---------|
| id            | INT     | 11     |         |         |
| training_id   | INT     | 11     |         |         |
| skill_id      | INT     | 11     |         |         |
| is_required   | TINYINT | 1      |         |         |
| is_to_acquire | TINYINT | 1      |         |         |

## user 

| name                    | type     | length | default             | comment         |
|-------------------------|----------|--------|---------------------|-----------------|
| id                      | INT      | 10     |                     |                 |
| lastname                | VARCHAR  | 255    | NULL                |                 |
| firstname               | VARCHAR  | 255    | NULL                |                 |
| username                | VARCHAR  | 100    | NULL                |                 |
| email                   | VARCHAR  | 100    |                     |                 |
| api_token               | VARCHAR  | 100    | NULL                |                 |
| created_at              | DATETIME |        | current_timestamp() |                 |
| updated_at              | DATETIME |        | NULL                |                 |
| token_created_at        | DATETIME |        |                     |                 |
| roles                   | LONGTEXT |        |                     | (DC2Type:array) |
| password                | VARCHAR  | 255    |                     |                 |
| homepage                | VARCHAR  | 255    | NULL                |                 |
| date_of_birth           | DATETIME |        | NULL                |                 |
| address                 | LONGTEXT |        | NULL                |                 |
| completion              | INT      | 10     |                     |                 |
| is_validated            | TINYINT  | 1      |                     |                 |
| is_suspended            | TINYINT  | 1      |                     |                 |
| is_suspected            | TINYINT  | 1      |                     |                 |
| is_searches_kept        | TINYINT  | 1      | 1                   |                 |
| is_listening_position   | TINYINT  | 1      | 1                   |                 |
| up_to_distance          | INT      | 10     | NULL                |                 |
| professional_experience | INT      | 10     | NULL                |                 |
| code                    | INT      | 10     | NULL                |                 |
| code_created_at         | DATETIME |        | NULL                |                 |

## user_activity 

| name        | type     | length | default | comment |
|-------------|----------|--------|---------|---------|
| id          | INT      | 11     |         |         |
| training_id | INT      | 11     |         |         |
| user_id     | INT      | 10     |         |         |
| score       | INT      | 10     |         |         |
| created_at  | DATETIME |        | NULL    |         |
| updated_at  | DATETIME |        | NULL    |         |

## user_occupation 

| name          | type    | length | default | comment |
|---------------|---------|--------|---------|---------|
| id            | INT     | 11     |         |         |
| user_id       | INT     | 10     |         |         |
| occupation_id | INT     | 11     |         |         |
| is_current    | TINYINT | 1      |         |         |
| is_previous   | TINYINT | 1      |         |         |
| is_desired    | TINYINT | 1      |         |         |

## user_search 

| name           | type     | length | default             | comment |
|----------------|----------|--------|---------------------|---------|
| id             | INT      | 11     |                     |         |
| user_id        | INT      | 10     |                     |         |
| occupation_id  | INT      | 11     | NULL                |         |
| skill_id       | INT      | 11     | NULL                |         |
| created_at     | DATETIME |        | current_timestamp() |         |
| count_results  | INT      | 10     |                     |         |
| count_searches | INT      | 10     |                     |         |
| is_active      | TINYINT  | 1      | 1                   |         |

## user_skill 

| name        | type    | length | default | comment |
|-------------|---------|--------|---------|---------|
| id          | INT     | 11     |         |         |
| user_id     | INT     | 10     |         |         |
| skill_id    | INT     | 11     |         |         |
| is_selected | TINYINT | 1      |         |         |

## user_training 

| name        | type | length | default | comment |
|-------------|------|--------|---------|---------|
| user_id     | INT  | 10     |         |         |
| training_id | INT  | 11     |         |         |
