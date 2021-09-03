This page details the structure of the database and the meaning of each table and field.
This project being under constant development, this document is very likely outdated already. Please refer to the document history for more information regarding the last update time.

## isco_group

This table represents the ESCO framework for occupations and skills, structured as needed for our use case.

| Field           | Type         | Null | Key | Default | Purpose          |
|-----------------|--------------|------|-----|---------|----------------|
| id              | int(11)      | NO   | PRI | NULL    | Internal ID |
| concept_type    | varchar(255) | NO   |     | NULL    | Internal type code for ESCO |
| concept_uri     | varchar(255) | NO   |     | NULL    | The URI of this particular item in the ESCO framework  |
| code            | varchar(255) | NO   |     | NULL    | Numerical code (usually part of the URI) |
| preferred_label | longtext     | NO   |     | NULL    | Short title |
| alt_labels      | longtext     | YES  |     | NULL    | Alternative titles |
| in_scheme       | varchar(255) | YES  |     | NULL    | Comma-separated URIs of ESCO schemes |
| description     | longtext     | NO   |     | NULL    | Long description |


## notification

This table collects messages meant for the administrator. They are used to notify the admin of important events on the platform.

| Field      | Type         | Null | Key | Default | Purpose        |
|------------|--------------|------|-----|---------|----------------|
| id         | int(11)      | NO   | PRI | NULL    | Internal ID |
| title      | varchar(255) | NO   |     | NULL    | Subject |
| is_read    | tinyint(1)   | NO   |     | 0       | Whether it has been read by the admin or not |
| created_at | datetime     | YES  |     | NULL    | Timestamp |
| read_at    | datetime     | YES  |     | NULL    | Timestamp |


## occupation

This table describes the occupations (as in "jobs") listed in the ESCO framework and linked to ESCO groups (table `isco_group`)

| Field                     | Type         | Null | Key | Default | Purpose  |
|---------------------------|--------------|------|-----|---------|----------------|
| id                        | int(11)      | NO   | PRI | NULL    | Internal ID |
| isco_group_id             | int(11)      | YES  | MUL | NULL    | Link to the `isco_group` table, to place this occupation inside a category in the framework |
| concept_type              | varchar(255) | NO   |     | NULL    | Always "Occupation" in this table |
| concept_uri               | varchar(255) | NO   |     | NULL    | The URL to the full description of the occupation in the online ESCO framework |
| preferred_label           | longtext     | NO   |     | NULL    | A short description of the occupation |
| alt_labels                | longtext     | NO   |     | NULL    | Alternative descriptins |
| hidden_labels             | longtext     | YES  |     | NULL    | Internal ways of calling the occupation (like "dr" or "g.p.") |
| status                    | varchar(255) | NO   |     | NULL    | Always "released" |
| modified_at               | datetime     | YES  |     | NULL    | Timestamp |
| regulated_profession_note | varchar(255) | NO   |     | NULL    | Link to the online ESCO framework to specify whether this profession is regulated or unregulated |
| scope_note                | varchar(255) | YES  |     | NULL    | Text describing whether this occupation includes or exlucdes some particular profession variation |
| definition                | longtext     | YES  |     | NULL    | Long text definition of the occupation |
| in_scheme                 | longtext     | NO   |     | NULL    | Link to the online ESCO framework pages about concept schemes |
| description               | longtext     | YES  |     | NULL    | Long text description of the occupation |
| code                      | varchar(255) | NO   |     | NULL    | Numerical codes (may include separating dots) |

## occupation_skill

This table forms the relationship between the occupation and the skill tables.

| Field         | Type         | Null | Key | Default | Purpose          |
|---------------|--------------|------|-----|---------|----------------|
| id            | int(11)      | NO   | PRI | NULL    | Internal ID |
| occupation_id | int(11)      | NO   | MUL | NULL    | Link to occupation.id  |
| skill_id      | int(11)      | NO   | MUL | NULL    | Link to skill.id |
| relation_type | varchar(255) | NO   |     | NULL    | Whether this skills is "optional" or "essential" for this occupation |
| skill_type    | varchar(255) | NO   |     | NULL    | Whether the skill is a "knowledge" or a "skill/competence" for this occupation |


## position

This table defines records of positions/vacancies available and registered and published by a recruiter user.

| Field         | Type                  | Null | Key | Default | Purpose          |
+---------------+-----------------------+------+-----+---------+----------------+
| id            | int(11)               | NO   | PRI | NULL    | Internal ID |
| user_id       | int(10) unsigned      | YES  | MUL | NULL    | Link to user.id |
| creator_id    | int(10) unsigned      | YES  | MUL | NULL    | Link to user.id (the creator of this record) |
| occupation_id | int(11)               | YES  | MUL | NULL    | Optional link to occupation.id |
| name          | varchar(255)          | NO   |     | NULL    | The name of the vacancy |
| location      | varchar(255)          | YES  |     | NULL    | The location, in words |
| longitude     | varchar(255)          | YES  |     | NULL    | The longitude |
| latitude      | varchar(255)          | YES  |     | NULL    | The latitude |
| description   | longtext              | YES  |     | NULL    | A long text description of the vacancy. |
| salary        | double                | YES  |     | NULL    | The offered salary. |
| currency      | enum('euro','złoty')  | YES  |     | NULL    | The currency for the salary (currently we only support 'euro' and 'złoty'). |
| created_at    | datetime              | YES  |     | NULL    | Timestamp. |
| start_at      | datetime              | YES  |     | NULL    | ? |
| end_at        | datetime              | YES  |     | NULL    | ? |
| score         | int(10) unsigned      | NO   |     | 0       | ? |
| max_score     | int(10) unsigned      | NO   |     | 0       | ? |
| completion    | int(10) unsigned      | NO   |     | 0       | ? |
| is_validated  | tinyint(1)            | NO   |     | 0       | Whether this position has been validated or not. |
| validated_at  | datetime              | YES  |     | NULL    | Timestamp. |
| is_rejected   | tinyint(1)            | NO   |     | 0       | Whether this position has been rejected by an admin or not. |
| rejected_at   | datetime              | YES  |     | NULL    | Timestamp. |
| distance      | int(10) unsigned      | NO   |     | 0       | ? |
| is_visible    | tinyint(1)            | NO   |     | 1       | Whether this offer is published for other users to see or... not yet. |

## position_skill

A list of skills required for this position/vacancy (link between the `position` and the `skill` tables).

| Field       | Type    | Null | Key | Default | Purpose |
|-------------|---------|------|-----|---------|-------|
| position_id | int(11) | NO   | PRI | NULL    | Link to position.id |
| skill_id    | int(11) | NO   | PRI | NULL    | Link to skill.id |


## skill

Skills list extracted from the ESCO framework.

| Field           | Type         | Null | Key | Default | Purpose    |
|-----------------|--------------|------|-----|---------|----------------|
| id              | int(11)      | NO   | PRI | NULL    | Internal ID |
| concept_type    | varchar(255) | NO   |     | NULL    | Always `KnowledgeSkillCompetence` |
| concept_uri     | varchar(255) | NO   |     | NULL    | URI pointing to this skill in the online ESCO framework page. |
| skill_type      | varchar(255) | NO   |     | NULL    | `skill/competence`, `knowledge` or `skill/competence knowledge` as defined in ESCO|
| reuse_level     | varchar(255) | NO   |     | NULL    | Description of how widespread/reused this skill is across sectors of activity. |
| preferred_label | longtext     | NO   |     | NULL    | Skill label |
| alt_labels      | longtext     | NO   |     | NULL    | Alternative labels |
| hidden_labels   | longtext     | YES  |     | NULL    | Internal labels |
| status          | varchar(255) | NO   |     | NULL    | Whether it has been `released` |
| modified_at     | datetime     | YES  |     | NULL    | Timestamp |
| scope_note      | longtext     | YES  |     | NULL    | Text describing whether this skill includes others or not |
| definition      | longtext     | YES  |     | NULL    | Definition of the skill. |
| in_scheme       | longtext     | YES  |     | NULL    | Link to the online ESCO framework pages about concept schemes. |
| description     | longtext     | YES  |     | NULL    | Description of the skill. |


## training

List of training sessions registered on the platform. During the first phase of the project, these training sessions might not have dates. Later on, they should have start/end dates.
As a training-recommendation platform, this table is kind of essential to the platform :-)

| Field                    | Type                                  | Null | Key | Default | Extra          |
|--------------------------|---------------------------------------|------|-----|---------|----------------|
| id                       | int(11)                               | NO   | PRI | NULL    | Internal ID |
| user_id                  | int(10) unsigned                      | YES  | MUL | NULL    | Link to user.id  |
| creator_id               | int(10) unsigned                      | YES  | MUL | NULL    | Link to user.id |
| occupation_id            | int(11)                               | YES  | MUL | NULL    | Link to occupation.id |
| name                     | varchar(255)                          | NO   |     | NULL    | Name of the training |
| location                 | varchar(255)                          | YES  |     | NULL    | Textual description of the location |
| description              | longtext                              | YES  |     | NULL    | Description of the training. |
| price                    | double                                | YES  |     | NULL    | The cost of the training. |
| created_at               | datetime                              | YES  |     | NULL    | Timestamp. |
| start_at                 | datetime                              | YES  |     | NULL    | At what date the training session starts. |
| end_at                   | datetime                              | YES  |     | NULL    | At what date the training session ends. |
| has_sessions             | tinyint(1)                            | NO   |     | 0       | ? |
| is_online                | tinyint(1)                            | NO   |     | 0       | Whether this training is at least partly online. |
| is_online_monitored      | tinyint(1)                            | NO   |     | 0       | If online, whether this training is tutored. |
| is_presential            | tinyint(1)                            | NO   |     | 0       | Whether this training is at least partly in person. |
| url                      | varchar(255)                          | YES  |     | NULL    | URL for more info. |
| files                    | varchar(255)                          | YES  |     | NULL    | Attached file. |
| score                    | int(10) unsigned                      | NO   |     | 0       | ? |
| completion               | int(10) unsigned                      | NO   |     | 0       | ? |
| is_validated             | tinyint(1)                            | NO   |     | 0       | Whether this training has been approved by an admin. |
| validated_at             | datetime                              | YES  |     | NULL    | Timestamp. |
| is_rejected              | tinyint(1)                            | NO   |     | 0       | Whether this training has been rejected by an admin. |
| rejected_at              | datetime                              | YES  |     | NULL    | Timestamp. |
| longitude                | varchar(255)                          | YES  |     | NULL    | Longitude |
| latitude                 | varchar(255)                          | YES  |     | NULL    | Latitude |
| duration_details         | varchar(255)                          | YES  |     | NULL    | Textual description of the duration. |
| duration_value           | int(10) unsigned                      | YES  |     | NULL    | Numeric duration ("4" if "4 days") |
| duration_time_to_seconds | int(11)                               | YES  |     | NULL    | Numeric duration *in seconds* |
| duration_unity           | enum('hours','days','weeks','months') | YES  |     | NULL    | Numeric duration scale (hours, days, weeks or months) |
| currency                 | enum('euro','złoty')                  | YES  |     | NULL    | Currency in which the cost is expressed. |
| max_score                | int(10) unsigned                      | NO   |     | 0       | ? |
| avg_mark                 | double                                | YES  |     | NULL    | ? |
| total_mark               | int(10) unsigned                      | NO   |     | 0       | ? |
| distance                 | int(10) unsigned                      | NO   |     | 0       | ? |



## training_feedback

## training_session

## training_session_skill

## training_skill

## user

## user_activity

## user_occupation

## user_search

## user_skill

## user_training
