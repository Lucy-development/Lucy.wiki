![Lucy database ver 0.1](http://kodu.ut.ee/~ppaluoja/lucy/db.jpg)

```sql


CREATE TABLE public.conservation (
                id VARCHAR(1000) NOT NULL,
                CONSTRAINT conservation_pk PRIMARY KEY (id)
);


CREATE SEQUENCE public.file_date_seq;

CREATE TABLE public.file (
                id VARCHAR(1000) NOT NULL,
                loc VARCHAR(1000),
                date DATE NOT NULL DEFAULT nextval('public.file_date_seq'),
                CONSTRAINT file_pk PRIMARY KEY (id)
);


ALTER SEQUENCE public.file_date_seq OWNED BY public.file.date;

CREATE SEQUENCE public.message_date_seq;

CREATE TABLE public.message (
                conservation_id VARCHAR(1000) NOT NULL,
                sender VARCHAR(11),
                recipient VARCHAR(11),
                content VARCHAR(100000),
                date DATE NOT NULL DEFAULT nextval('public.message_date_seq'),
                CONSTRAINT message_pk PRIMARY KEY (conservation_id)
);


ALTER SEQUENCE public.message_date_seq OWNED BY public.message.date;

CREATE TABLE public.country (
                name VARCHAR(200) NOT NULL,
                calling_code VARCHAR(10),
                capital VARCHAR(200),
                CONSTRAINT country_pk PRIMARY KEY (name)
);


CREATE TABLE public.city (
                country_name VARCHAR(200) NOT NULL,
                city_name VARCHAR(200) NOT NULL,
                CONSTRAINT city_pk PRIMARY KEY (country_name)
);


CREATE TABLE public.person (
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
COMMENT ON COLUMN public.person.id IS 'ID-card';


CREATE TABLE public.participant (
                conservation_id VARCHAR(1000) NOT NULL,
                participant_id VARCHAR(11) NOT NULL,
                CONSTRAINT participant_pk PRIMARY KEY (conservation_id)
);
COMMENT ON COLUMN public.participant.participant_id IS 'ID-card';


CREATE TABLE public.address (
                id VARCHAR(11) NOT NULL,
                Country VARCHAR(200),
                State VARCHAR(200),
                City VARCHAR(200),
                zip VARCHAR(32),
                CONSTRAINT address_pk PRIMARY KEY (id)
);
COMMENT ON COLUMN public.address.id IS 'ID-card';


CREATE TABLE public.email (
                id VARCHAR(11) NOT NULL,
                email VARCHAR,
                priority INTEGER,
                CONSTRAINT email_pk PRIMARY KEY (id)
);
COMMENT ON COLUMN public.email.id IS 'ID-card';


CREATE TABLE public.phone (
                id VARCHAR(11) NOT NULL,
                phone_nr VARCHAR(50),
                priority INTEGER,
                CONSTRAINT phone_pk PRIMARY KEY (id)
);
COMMENT ON COLUMN public.phone.id IS 'ID-card';


ALTER TABLE public.message ADD CONSTRAINT conservation_message_fk
FOREIGN KEY (conservation_id)
REFERENCES public.conservation (id)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;

ALTER TABLE public.file ADD CONSTRAINT conservation_file_fk
FOREIGN KEY (id)
REFERENCES public.conservation (id)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;

ALTER TABLE public.participant ADD CONSTRAINT conservation_participant_fk
FOREIGN KEY (conservation_id)
REFERENCES public.conservation (id)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;

ALTER TABLE public.city ADD CONSTRAINT country_city_fk
FOREIGN KEY (country_name)
REFERENCES public.country (name)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;

ALTER TABLE public.phone ADD CONSTRAINT person_phone_fk
FOREIGN KEY (id)
REFERENCES public.person (id)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;

ALTER TABLE public.email ADD CONSTRAINT person_email_fk
FOREIGN KEY (id)
REFERENCES public.person (id)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;

ALTER TABLE public.address ADD CONSTRAINT person_address_fk
FOREIGN KEY (id)
REFERENCES public.person (id)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;

ALTER TABLE public.participant ADD CONSTRAINT person_participant_fk
FOREIGN KEY (participant_id)
REFERENCES public.person (id)
ON DELETE CASCADE
ON UPDATE CASCADE
NOT DEFERRABLE;
```