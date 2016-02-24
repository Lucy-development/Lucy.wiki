## Schema
![Lucy database ver 0.1](http://kodu.ut.ee/~ppaluoja/lucy/db3.JPG)

## Code (PostgreSQL)
```sql


CREATE SEQUENCE file_id_seq;

CREATE TABLE file (
                id INTEGER NOT NULL DEFAULT nextval('file_id_seq'),
                timestamp TIMESTAMP NOT NULL,
                sender INTEGER NOT NULL,
                recipient INTEGER NOT NULL,
                file BYTEA NOT NULL,
                meta VARCHAR(200),
                CONSTRAINT file_pk PRIMARY KEY (id)
);


ALTER SEQUENCE file_id_seq OWNED BY file.id;

CREATE SEQUENCE message_id_seq;

CREATE TABLE message (
                id INTEGER NOT NULL DEFAULT nextval('message_id_seq'),
                timestamp TIMESTAMP NOT NULL,
                sender INTEGER,
                recipient INTEGER NOT NULL,
                content VARCHAR(10000),
                meta VARCHAR(200),
                CONSTRAINT message_pk PRIMARY KEY (id)
);


ALTER SEQUENCE message_id_seq OWNED BY message.id;

CREATE SEQUENCE person_id_seq;

CREATE TABLE person (
                id INTEGER NOT NULL DEFAULT nextval('person_id_seq'),
                f_name VARCHAR(100),
                l_name VARCHAR(100),
                nickname VARCHAR(100),
                b_day DATE,
                email VARCHAR(254),
                phone VARCHAR(50),
                meta VARCHAR(200),
                CONSTRAINT person_pk PRIMARY KEY (id)
);
COMMENT ON COLUMN person.id IS 'ID-card';


ALTER SEQUENCE person_id_seq OWNED BY person.id;
```


## Code (Generic SQL-92)
```sql

CREATE TABLE file (
                id INTEGER NOT NULL,
                timestamp TIMESTAMP NOT NULL,
                sender INTEGER NOT NULL,
                recipient INTEGER NOT NULL,
                file BLOB NOT NULL,
                meta VARCHAR(200),
                CONSTRAINT file_pk PRIMARY KEY (id)
);


CREATE TABLE message (
                id INTEGER NOT NULL,
                timestamp TIMESTAMP NOT NULL,
                sender INTEGER,
                recipient INTEGER NOT NULL,
                content VARCHAR(10000),
                meta VARCHAR(200),
                CONSTRAINT message_pk PRIMARY KEY (id)
);


CREATE TABLE person (
                id INTEGER NOT NULL,
                f_name VARCHAR(100),
                l_name VARCHAR(100),
                nickname VARCHAR(100),
                b_day DATE,
                email VARCHAR(254),
                phone VARCHAR(50),
                meta VARCHAR(200),
                CONSTRAINT person_pk PRIMARY KEY (id)
);
COMMENT ON COLUMN person.id IS 'ID-card';
```