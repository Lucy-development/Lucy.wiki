## Schema
![Lucy database ver 0.1](http://kodu.ut.ee/~ppaluoja/lucy/db10.JPG)

## Code (PostgreSQL)
```sql
-- DROP SCHEMA public CASCADE;
-- CREATE SCHEMA public;


CREATE TABLE public.message (
  id        VARCHAR(50) NOT NULL,
  timestamp TIMESTAMP   NOT NULL,
  sender    VARCHAR(50),
  recipient VARCHAR(50),
  content   VARCHAR(10000),
  meta      VARCHAR(200),
  longitude VARCHAR(100),
  latitude  VARCHAR(100),
  location  VARCHAR(100),
  CONSTRAINT message_pk PRIMARY KEY (id)
);


CREATE TABLE public.person (
  id     VARCHAR(50) NOT NULL,
  f_name VARCHAR(100),
  l_name VARCHAR(100),
  b_day  DATE,
  email  VARCHAR(254),
  phone  VARCHAR(50),
  meta   VARCHAR(200),
  CONSTRAINT person_pk PRIMARY KEY (id)
);


CREATE SEQUENCE public.contact_id_seq;

CREATE TABLE public.contact (
  id         INTEGER     NOT NULL DEFAULT nextval('public.contact_id_seq'),
  contact_id VARCHAR(50) NOT NULL,
  person_id  VARCHAR(50) NOT NULL,
  CONSTRAINT contact_pk PRIMARY KEY (id)
);


ALTER SEQUENCE public.contact_id_seq OWNED BY public.contact.id;

ALTER TABLE public.contact ADD CONSTRAINT person_contact_fk
FOREIGN KEY (person_id)
REFERENCES public.person (id)
ON DELETE NO ACTION
ON UPDATE NO ACTION
NOT DEFERRABLE;
CREATE VIEW v_person AS
  SELECT
    id,
    f_name,
    l_name,
    b_day,
    email,
    phone,
    meta
  FROM person;


CREATE VIEW v_friends AS
  SELECT
    person_id,
    contact_id
  FROM contact;


CREATE VIEW v_messages AS
  SELECT
    id,
    timestamp,
    sender,
    recipient,
    content,
    meta,
    latitude,
    longitude,
    location
  FROM message;


CREATE VIEW v_birthday_today AS
  SELECT
    person.id  AS person_id,
    message.id AS message_id
  FROM message
    INNER JOIN person ON (message.recipient = person.id)
  WHERE person.b_day = CURRENT_DATE;


CREATE OR REPLACE FUNCTION person_by_email(in_email VARCHAR)
  RETURNS TABLE(id VARCHAR, f_name VARCHAR, l_name VARCHAR, b_day DATE, email VARCHAR, phone VARCHAR, meta VARCHAR)
AS
$BODY$
SELECT *
FROM v_person
WHERE email = in_email;
$BODY$
LANGUAGE SQL STABLE;


CREATE OR REPLACE FUNCTION person_by_id(in_id VARCHAR)
  RETURNS TABLE(id VARCHAR, f_name VARCHAR, l_name VARCHAR, b_day DATE, email VARCHAR, phone VARCHAR, meta VARCHAR)
AS
$BODY$
SELECT *
FROM v_person
WHERE id = in_id;
$BODY$
LANGUAGE SQL STABLE;


CREATE OR REPLACE FUNCTION messages_today_by(person_id VARCHAR)
  RETURNS BIGINT
AS
$BODY$
SELECT COUNT(message.id)
FROM
  v_person
  INNER JOIN message ON (v_person.id = message.sender)
WHERE
  person_id = v_person.id AND
  message.timestamp :: DATE = CURRENT_DATE;
$BODY$
LANGUAGE SQL STABLE;


CREATE OR REPLACE FUNCTION person_friends(in_id VARCHAR)
  RETURNS TABLE(contact_id VARCHAR)
AS
$BODY$
SELECT contact_id
FROM v_friends
WHERE person_id = in_id;
$BODY$
LANGUAGE SQL STABLE;


CREATE OR REPLACE FUNCTION messages_by_sender_id(in_id VARCHAR, n INTEGER)
  RETURNS TABLE(id VARCHAR, timestamp_ TIMESTAMP, sender VARCHAR, recipient VARCHAR, content VARCHAR, meta VARCHAR, latitude VARCHAR, longitude VARCHAR, location VARCHAR)
AS
$BODY$
SELECT *
FROM v_messages
WHERE sender = in_id
ORDER BY TIMESTAMP DESC NULLS LAST
LIMIT n;
$BODY$
LANGUAGE SQL STABLE;


CREATE OR REPLACE FUNCTION messages_by_recipient_id(in_id VARCHAR, n INTEGER)
  RETURNS TABLE(id VARCHAR, timestamp_ TIMESTAMP, sender VARCHAR, recipient VARCHAR, content VARCHAR, meta VARCHAR, latitude VARCHAR, longitude VARCHAR, location VARCHAR)
AS
$BODY$
SELECT *
FROM v_messages
WHERE recipient = in_id
ORDER BY TIMESTAMP DESC NULLS LAST
LIMIT n;
$BODY$
LANGUAGE SQL STABLE;


CREATE FUNCTION insert_sent_message(_id       VARCHAR, _timestamp TIMESTAMP, _sender VARCHAR, _recipient VARCHAR,
                                    _content  VARCHAR(10000),
                                    _meta     VARCHAR(200), _latitude VARCHAR(100), _longitude VARCHAR(100),
                                    _location VARCHAR(100))
  RETURNS VOID AS
$BODY$
BEGIN
  INSERT INTO message (id, timestamp, sender, recipient, content, meta, latitude, longitude, location)
  VALUES (_id, _timestamp, _sender, _recipient, _content, _meta, _latitude, _longitude, _location);
END;
$BODY$
LANGUAGE 'plpgsql' VOLATILE;


CREATE FUNCTION insert_person(id_    VARCHAR(50), _f_name VARCHAR(100), _l_name VARCHAR(100), _b_day DATE,
                              _email VARCHAR(254), _phone VARCHAR(50), _meta VARCHAR(200))
  RETURNS VOID AS
$BODY$
BEGIN
  INSERT INTO person (id, f_name, l_name, b_day, email, phone, meta)
  VALUES (id_, _f_name, _l_name, _b_day, _email, _phone, _meta);
END;
$BODY$
LANGUAGE 'plpgsql' VOLATILE;


CREATE FUNCTION insert_friend(person_id_ VARCHAR(50), friend_id_ VARCHAR(50))
  RETURNS VOID AS
$BODY$
BEGIN
  INSERT INTO contact (contact_id, person_id)
  VALUES (friend_id_, person_id_);
END;
$BODY$
LANGUAGE 'plpgsql' VOLATILE;


CREATE OR REPLACE FUNCTION delete_all_contacts(person_id_ VARCHAR)
  RETURNS VOID
AS
$BODY$  BEGIN
  DELETE FROM contact
  WHERE person_id = person_id_;
END;$BODY$
LANGUAGE plpgsql VOLATILE;


CREATE OR REPLACE FUNCTION messages_by_interval(in_id VARCHAR, from_ INTEGER, to_ INTEGER)
  RETURNS TABLE(id VARCHAR,
  timestamp_ TIMESTAMP, sender VARCHAR, recipient VARCHAR, content VARCHAR, meta VARCHAR, latitude VARCHAR, longitude VARCHAR, location VARCHAR)
AS
$BODY$
SELECT *
FROM v_messages
WHERE recipient = in_id OR sender = in_id
ORDER BY TIMESTAMP DESC NULLS LAST
LIMIT to_
OFFSET from_;
$BODY$
LANGUAGE SQL STABLE;
```