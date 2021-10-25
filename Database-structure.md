## Tables and fields

### isco_group

|Field|Definition|
|---|---|
| id | Internal ID |
| concept_type |  |
| concept_uri | The URI to the concept @esco |
| code | A unique code for this group |
| preferred_label | |
| alt_labels | |
| in_scheme | Scheme in which this group is|
| description | |

### Notification

|Field|Description|
|---|---|
|id||
|title||
|is_read||
|created_at||
|read_at||

### Occupation

|Field|Description|
|---|---|
|id||
|isco_group_id||
|concept_type||
|concept_uri||
|preferred_label||
|alt_labels||
|hidden_labels||
|status||
|modified_at||
|regulated_profession_onte||
|scope_note||
|definition||
|in_scheme||
|description||
|code||

### Occupation_skill

| Field | Definition |
| ----- | ---------- |
| id | Internal ID |
| occupation_id | |
| skill_id | |
| relation_type | |
| skill_type | |

### Occupation_translation

Table to manage translations of occupations, as provided by ESCO

| Field | Definition |
| ----- | ---------- |
| id | Internal ID |
| occupation_id | |
| locale | |
| preferred_label | |
| alt_labels | |
| hiddent_labels | |
| definition | |
| description | |

### Position

| Field | Definition |
| ----- | ---------- |
| id | Internal ID |
| user_id | |
| creator_id | |
| occupation_id | |
| name | |
| location | |
| longitude | |
| latitude | |
| description | |
| salary | |
| currency | |
| created_at | |
| start_at | |
| end_at | |
| score | |
| max_score | |
| completion | |
| is_visible | |
| is_validated | |
| validated_at | |
| is_rejected | |
| rejected_at | |
| distance | |

### User

Contains details about all users registered on the platform.

| Field | Definition |
| ----- | ---------- |
| id | Internal ID |
| lastname | Last name |
| firstname | First name |
| username | Username (login)|
| email | email address |
| api_token | Personal token for use of the API |
| created_at | Time and date the user was created at |
| updated_at | Time and date the user was last updated at |
| token_created_at | Time and date the last api_token was generated |
| roles | A JSON representation of the roles of this user |
| password | |
| homepage | |
| date_of_birth | |
| address | |
| completion | |
| is_validated | |
| is_suspended | |
| is_suspected | |
| is_searches_kept | |
| is_listening_position | |
| up_to_distance | |
| professional_experience | |
| code | |
| code_created_at | |
