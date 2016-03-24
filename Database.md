## Schema
![Lucy database ver 0.1](http://kodu.ut.ee/~ppaluoja/lucy/db4.JPG)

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


CREATE TABLE public.contact (
                person_id INTEGER NOT NULL,
                contact_id INTEGER NOT NULL,
                CONSTRAINT contact_pk PRIMARY KEY (person_id)
);
COMMENT ON COLUMN public.contact.person_id IS 'ID-card';


ALTER TABLE public.contact ADD CONSTRAINT person_contact_fk
FOREIGN KEY (person_id)
REFERENCES public.person (id)
ON DELETE NO ACTION
ON UPDATE NO ACTION
NOT DEFERRABLE;


CREATE VIEW v_person AS
SELECT id, f_name, l_name, b_day, email, phone, meta FROM person;

CREATE VIEW v_friends AS SELECT person_id, contact_id FROM contact;

CREATE VIEW messages AS
SELECT timestamp, sender, recipient, content 
FROM message;


CREATE VIEW birthday_today AS
SELECT person.id AS person_id,
message.id AS message_id FROM message
INNER JOIN person ON (message.recipient = person.id) 
WHERE person.b_day = CURRENT_DATE;



CREATE OR REPLACE FUNCTION person_by_email(in_email VARCHAR)
  RETURNS TABLE(id INTEGER,f_name VARCHAR,l_name VARCHAR,b_day DATE, email VARCHAR, phone VARCHAR, meta VARCHAR)
AS
  $BODY$
    SELECT * FROM v_person WHERE email = in_email;
  $BODY$
LANGUAGE sql STABLE ;



CREATE OR REPLACE FUNCTION person_by_id(in_id INTEGER)
  RETURNS TABLE(id INTEGER,f_name VARCHAR,l_name VARCHAR,b_day DATE, email VARCHAR, phone VARCHAR, meta VARCHAR)
AS
  $BODY$
    SELECT * FROM v_person WHERE id = in_id;
  $BODY$
LANGUAGE sql STABLE ;



CREATE OR REPLACE FUNCTION messages_today_by(person_id INTEGER)
  RETURNS BIGINT
AS
  $BODY$
    SELECT
      COUNT(message.id)
    FROM
      v_person INNER JOIN message ON (v_person.id = message.sender)
      WHERE 
      person_id = v_person.id AND
      message.timestamp::date = CURRENT_DATE;
  $BODY$
LANGUAGE sql STABLE ;



CREATE OR REPLACE FUNCTION person_friends(in_id INTEGER)
  RETURNS TABLE(contact_id INTEGER)
AS
  $BODY$
    SELECT contact_id FROM v_friends WHERE person_id = in_id;
  $BODY$
LANGUAGE sql STABLE;



CREATE OR REPLACE FUNCTION messages_by_sender_id(in_id INTEGER, n INTEGER)
  RETURNS TABLE(timestamp_ TIMESTAMP,sender INTEGER,recipient INTEGER, content_ VARCHAR)
AS
  $BODY$
    SELECT * FROM messages WHERE sender = in_id ORDER BY TIMESTAMP DESC NULLS LAST LIMIT n;
  $BODY$
LANGUAGE sql STABLE;



CREATE OR REPLACE FUNCTION messages_by_recipient_id(in_id INTEGER, n INTEGER)
  RETURNS TABLE(timestamp_ TIMESTAMP,sender INTEGER,recipient INTEGER, content_ VARCHAR)
AS
  $BODY$
    SELECT * FROM messages WHERE recipient = in_id ORDER BY TIMESTAMP DESC NULLS LAST LIMIT n;
  $BODY$
LANGUAGE sql STABLE;



CREATE FUNCTION insert_sent_message(_timestamp TIMESTAMP, _sender INTEGER, _recipient INTEGER, _content VARCHAR(10000), _meta VARCHAR(200))
  RETURNS void AS
  $BODY$
      BEGIN
      INSERT INTO message(timestamp, sender, recipient, content, meta)VALUES (_timestamp, _sender, _recipient, _content, _meta);
      END;
  $BODY$
  LANGUAGE 'plpgsql' VOLATILE;



CREATE FUNCTION insert_person(_f_name VARCHAR(100),_l_name VARCHAR(100),_b_day DATE,_email VARCHAR (254),_phone VARCHAR(50),_meta VARCHAR(200))
  RETURNS void AS
  $BODY$
      BEGIN
      INSERT INTO person(f_name,l_name,b_day,email,phone,meta)VALUES (_f_name,_l_name,_b_day,_email,_phone,_meta);
      END;
  $BODY$
  LANGUAGE 'plpgsql' VOLATILE;

```