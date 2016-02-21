## Schema
![Lucy database ver 0.1](http://kodu.ut.ee/~ppaluoja/lucy/db.jpg)

## Code
```sql

CREATE TABLE conversation (
                id VARCHAR(1000) NOT NULL,
                CONSTRAINT conversation_pk PRIMARY KEY (id)
);


CREATE TABLE file (
                id VARCHAR(1000) NOT NULL,
                loc VARCHAR(1000),
                date DATE NOT NULL,
                CONSTRAINT file_pk PRIMARY KEY (id)
);


CREATE TABLE message (
                conversation_id VARCHAR(1000) NOT NULL,
                sender VARCHAR(11),
                recipient VARCHAR(11),
                content VARCHAR(100000),
                date DATE NOT NULL,
                CONSTRAINT message_pk PRIMARY KEY (conversation_id)
);


CREATE TABLE country (
                name VARCHAR(200) NOT NULL,
                calling_code VARCHAR(10),
                capital VARCHAR(200),
                CONSTRAINT country_pk PRIMARY KEY (name)
);


CREATE TABLE city (
                country_name VARCHAR(200) NOT NULL,
                city_name VARCHAR(200) NOT NULL,
                CONSTRAINT city_pk PRIMARY KEY (country_name)
);


CREATE TABLE person (
                id VARCHAR(11) NOT NULL,
                f_name VARCHAR(100),
                l_name VARCHAR(100),
                nickname VARCHAR(100),
                b_day DATE,
                web VARCHAR(2000),
                meta VARCHAR(10000),
                pswd VARCHAR(1000),
                salt VARCHAR(20),
                CONSTRAINT person_pk PRIMARY KEY (id)
);
COMMENT ON COLUMN person.id IS 'ID-card';


CREATE TABLE participant (
                conversation_id VARCHAR(1000) NOT NULL,
                participant_id VARCHAR(11) NOT NULL,
                CONSTRAINT participant_pk PRIMARY KEY (conversation_id)
);
COMMENT ON COLUMN participant.participant_id IS 'ID-card';


CREATE TABLE address (
                id VARCHAR(11) NOT NULL,
                Country VARCHAR(200),
                State VARCHAR(200),
                City VARCHAR(200),
                zip VARCHAR(32),
                CONSTRAINT address_pk PRIMARY KEY (id)
);
COMMENT ON COLUMN address.id IS 'ID-card';


CREATE TABLE email (
                id VARCHAR(11) NOT NULL,
                email VARCHAR,
                priority INTEGER,
                CONSTRAINT email_pk PRIMARY KEY (id)
);
COMMENT ON COLUMN email.id IS 'ID-card';


CREATE TABLE phone (
                id VARCHAR(11) NOT NULL,
                phone_nr VARCHAR(50),
                priority INTEGER,
                CONSTRAINT phone_pk PRIMARY KEY (id)
);
COMMENT ON COLUMN phone.id IS 'ID-card';


ALTER TABLE message ADD CONSTRAINT conservation_message_fk
FOREIGN KEY (conversation_id)
REFERENCES conversation (id)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;

ALTER TABLE file ADD CONSTRAINT conservation_file_fk
FOREIGN KEY (id)
REFERENCES conversation (id)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;

ALTER TABLE participant ADD CONSTRAINT conservation_participant_fk
FOREIGN KEY (conversation_id)
REFERENCES conversation (id)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;

ALTER TABLE city ADD CONSTRAINT country_city_fk
FOREIGN KEY (country_name)
REFERENCES country (name)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;

ALTER TABLE phone ADD CONSTRAINT person_phone_fk
FOREIGN KEY (id)
REFERENCES person (id)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;

ALTER TABLE email ADD CONSTRAINT person_email_fk
FOREIGN KEY (id)
REFERENCES person (id)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;

ALTER TABLE address ADD CONSTRAINT person_address_fk
FOREIGN KEY (id)
REFERENCES person (id)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;

ALTER TABLE participant ADD CONSTRAINT person_participant_fk
FOREIGN KEY (participant_id)
REFERENCES person (id)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;
```