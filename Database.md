## Schema
![Lucy database ver 0.1](http://kodu.ut.ee/~ppaluoja/lucy/db2.jpg)

## Code (PostgreSQL)
```sql


CREATE SEQUENCE public.message_id_seq;

CREATE TABLE public.message (
                id INTEGER NOT NULL DEFAULT nextval('public.message_id_seq'),
                sender INTEGER,
                recipient INTEGER NOT NULL,
                content VARCHAR(100000),
                meta VARCHAR(10000),
                file BYTEA,
                CONSTRAINT message_pk PRIMARY KEY (id)
);


ALTER SEQUENCE public.message_id_seq OWNED BY public.message.id;

CREATE SEQUENCE public.person_id_seq;

CREATE TABLE public.person (
                id INTEGER NOT NULL DEFAULT nextval('public.person_id_seq'),
                f_name VARCHAR(100),
                l_name VARCHAR(100),
                nickname VARCHAR(100),
                b_day DATE,
                email VARCHAR(254),
                phone VARCHAR(50),
                web VARCHAR(2000),
                meta VARCHAR(10000),
                pswd VARCHAR(1000),
                salt VARCHAR(200),
                CONSTRAINT person_pk PRIMARY KEY (id)
);
COMMENT ON COLUMN public.person.id IS 'ID-card';


ALTER SEQUENCE public.person_id_seq OWNED BY public.person.id;
```


## Code (Generic SQL-92)
```sql

CREATE TABLE message (
                id INTEGER NOT NULL,
                sender INTEGER,
                recipient INTEGER NOT NULL,
                content VARCHAR(100000),
                meta VARCHAR(10000),
                file BLOB,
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
                web VARCHAR(2000),
                meta VARCHAR(10000),
                pswd VARCHAR(1000),
                salt VARCHAR(200),
                CONSTRAINT person_pk PRIMARY KEY (id)
);
COMMENT ON COLUMN person.id IS 'ID-card';
```