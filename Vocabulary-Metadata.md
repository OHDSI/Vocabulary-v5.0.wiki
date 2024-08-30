# Description
For Vocabularies, additional metadata is introduced, which is stored in two tables:
- concept_metadata (stores metadata for concepts)
- concept_relationship_metadata (stores metadata for a relationship between two concepts)

# concept_metadata
The concept_metadata table stores metadata for each concept from the main concept table.  
The link between the main concept table and the concept_metadata table is carried out by the concept_id field.  

DDL to create the table:
>CREATE TABLE concept_metadata (  
>    concept_id int NOT NULL,  
>    concept_category varchar(20),  
>    reuse_status varchar(20),  
>    CONSTRAINT chk_concept_category CHECK (concept_category IN ('A', 'SA', 'SC', 'M', 'J')),  
>    CONSTRAINT chk_reuse_status CHECK (reuse_status IS NULL OR reuse_status IN ('RF', 'RP', 'R')),  
>    FOREIGN KEY (concept_id)  
>    REFERENCES concept (concept_id)  
>);

# concept_relationship_metadata
The concept_relationship_metadata table stores metadata for each relationship between concepts from the main concept_relationship table.  
The link between the main concept_relationship table and the concept_relationship_metadata table is carried out by the concept_id_1, concept_id_2 and relationship_id fields.  

DDL to create the table:
>CREATE TABLE concept_relationship_metadata (  
>    concept_id_1 int NOT NULL,  
>    concept_id_2 int NOT NULL,  
>    relationship_id varchar(20) NOT NULL,  
>    relationship_predicate_id VARCHAR(20),  
>    relationship_group INT,  
>    mapping_source VARCHAR(50),  
>    confidence INT,  
>    mapping_tool VARCHAR(50),  
>    mapper VARCHAR(50),  
>    reviewer VARCHAR(50),  
>    FOREIGN KEY (concept_id_1, concept_id_2, relationship_id)  
>        REFERENCES devv5.concept_relationship (concept_id_1, concept_id_2, relationship_id),  
>    CONSTRAINT chk_relationship_predicate_id  
>        CHECK (relationship_predicate_id IN ('Eq', 'up', 'down')),  
>    CONSTRAINT chk_relationship_group  
>        CHECK (relationship_group IN (1, 2, 3)),  
>    CONSTRAINT chk_mapping_source  
>        CHECK (mapping_source IN ('UMLS', 'MEDDRA - SNOMED', 'etc.')),  
>    CONSTRAINT chk_confidence  
>        CHECK (confidence IN (0, 1)),  
>    CONSTRAINT chk_mapping_tool  
>        CHECK (mapping_tool IN ('BuildRxE', 'AM', 'custom BuildRxE')),  
>    CONSTRAINT chk_mapper  
>        CHECK (mapper IN ('OZ', 'AD', 'VK', 'etc.')),  
>    CONSTRAINT chk_reviewer  
>        CHECK (reviewer IN ('OZ', 'AD', 'VK', 'etc.'))  
>);