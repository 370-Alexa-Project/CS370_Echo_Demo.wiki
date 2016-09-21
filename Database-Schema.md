## Design

A database schema must find the intersection between the information needed by the application, the performance requirements of the application, the desire to minimize the use of resources (memory, bandwidth, storage, power, ...), and security considerations (principle of least privilege).

The process for reaching this intersection starts with gathering the data requirements of the application (what information is needed?) and transforming that group of fields into a database schema that minimizes the use of resource, through the process of database normalization.

A spreadsheet with some dummy data was used to help with this process, [and can be found here](https://docs.google.com/spreadsheets/d/1vtQ4-_PDPbjfDUF8oAocxdEU1J9fbBrSxp68MA6Phcc). Normalization is an iterative process. The multiple sheets in the spreadsheet correspond to the successive stages of normalization. Starting with the set of desired fields deemed relevant to the application (how that was determined is described in [Calendar Fields](https://github.com/370-Alexa-Project/CS370_Echo_Demo/wiki/Calendar-Fields)), an unnormalized, flat table schema is produced (and filled with some sample data). Then the schema is tweaked to satisfy first normal form, second normal form, and finally third normal form. The result is a (roughly) database schema optimized for space.

Performance optimizations are kept in mind to an extent, by not normalizing certain fields (thus reducing the number of joins) where it does not pose a significant space problem. This is really just an excuse to be lazy, at this point. Further performance optimizations will come with performance testing, at a later time. Don't worry too much about performance until you know it is a problem. Then you will be able to identify the bottlenecks and focus effort where it matters.

Security is fairly straightforward in this application. Consider that the users of our skill will never need to modify the calendar. Therefore, our schema should include a role with read-only access, to be used by the skill application. The scraper will never need to create a table or alter roles, but it will need to modify rows of tables. So we will create a role for the scraper with only those permissions it requires. We will also create one administrative role with access to the whole schema.

## Diagram

[![diagram of schema](https://lh4.googleusercontent.com/aOTk4sj2xOqJg1rQ_1kWhYdOl73YPMhQ08OZqYbQo1-th3LUPKz0XM_nIkw1vkewrfT-k00aSGVTGdo=w2558-h1384)](https://drive.google.com/file/d/0B278JiGOOVgiRi1kVG01cWZZRms/view)

## SQL

The database was modeled in pgModeler, and the following SQL was exported.

At this time, the model is untested (though it does pass validation). This model should serve as a starting point for later refinement.

There is still work to be done (in random order):
* Deciding what indexes to create
* Deciding how to perform updates
* Creating views
* Testing roles/privileges (are we missing a REVOKE?)
* Thinking about the CASCADEs (I punted for now)
* Normalizing user input
* "Speechifying" output (replacing problem words with SSML markup, removing HTML tags, etc.)
* ... 

```sql
-- Database generated with pgModeler (PostgreSQL Database Modeler).
-- pgModeler  version: 0.8.2
-- PostgreSQL version: 9.5
-- Project Site: pgmodeler.com.br
-- Model Author: Ryan Moeller


-- object: scraper | type: ROLE --
-- DROP ROLE IF EXISTS scraper;
CREATE ROLE scraper WITH ;
-- ddl-end --
COMMENT ON ROLE scraper IS 'The scraper should be allowed to make any necessary modifications to rows.';
-- ddl-end --

-- object: ssucalendar | type: ROLE --
-- DROP ROLE IF EXISTS ssucalendar;
CREATE ROLE ssucalendar WITH ;
-- ddl-end --
COMMENT ON ROLE ssucalendar IS 'Owner of ssucalendar data.';
-- ddl-end --

-- object: alexaskill | type: ROLE --
-- DROP ROLE IF EXISTS alexaskill;
CREATE ROLE alexaskill WITH ;
-- ddl-end --
COMMENT ON ROLE alexaskill IS 'The Alexa skill only needs to be able to read data, never to make changes.';
-- ddl-end --


-- Database creation must be done outside an multicommand file.
-- These commands were put in this file only for convenience.
-- NOTE: The owner will be different on Amazon RDS.
-- -- object: "SSUCalendar" | type: DATABASE --
-- -- DROP DATABASE IF EXISTS "SSUCalendar";
-- CREATE DATABASE "SSUCalendar"
-- 	ENCODING = 'UTF8'
-- 	LC_COLLATE = 'en_US.UTF8'
-- 	LC_CTYPE = 'en_US.UTF8'
-- 	TABLESPACE = pg_default
-- 	OWNER = postgres
-- ;
-- -- ddl-end --
-- 

-- object: ssucalendar | type: SCHEMA --
-- DROP SCHEMA IF EXISTS ssucalendar CASCADE;
CREATE SCHEMA ssucalendar;
-- ddl-end --
ALTER SCHEMA ssucalendar OWNER TO ssucalendar;
-- ddl-end --

SET search_path TO pg_catalog,public,ssucalendar;
-- ddl-end --

-- object: ssucalendar.event_categories | type: TABLE --
-- DROP TABLE IF EXISTS ssucalendar.event_categories CASCADE;
CREATE TABLE ssucalendar.event_categories(
	event_id smallint NOT NULL,
	category_id smallint NOT NULL,
	CONSTRAINT event_categories_id PRIMARY KEY (event_id,category_id)

);
-- ddl-end --
ALTER TABLE ssucalendar.event_categories OWNER TO ssucalendar;
-- ddl-end --

-- object: ssucalendar.events | type: TABLE --
-- DROP TABLE IF EXISTS ssucalendar.events CASCADE;
CREATE TABLE ssucalendar.events(
	event_id integer NOT NULL,
	summary text NOT NULL,
	description text NOT NULL,
	location_id smallint NOT NULL,
	all_day_event boolean NOT NULL DEFAULT FALSE,
	start timestamp with time zone NOT NULL,
	"end" timestamp with time zone NOT NULL,
	event_type_id smallint NOT NULL,
	general_admission_fee text,
	student_admission_fee text,
	open_to_public boolean,
	website_url text,
	ticket_sales_url text,
	contact_id smallint,
	CONSTRAINT event_id PRIMARY KEY (event_id)

);
-- ddl-end --
COMMENT ON COLUMN ssucalendar.events.event_id IS 'http://uid.trumba.com/event/{uid}';
-- ddl-end --
ALTER TABLE ssucalendar.events OWNER TO ssucalendar;
-- ddl-end --

-- object: ssucalendar.locations | type: TABLE --
-- DROP TABLE IF EXISTS ssucalendar.locations CASCADE;
CREATE TABLE ssucalendar.locations(
	location_id smallserial NOT NULL,
	name text NOT NULL,
	CONSTRAINT location_id PRIMARY KEY (location_id)

);
-- ddl-end --
ALTER TABLE ssucalendar.locations OWNER TO ssucalendar;
-- ddl-end --

-- object: ssucalendar.event_types | type: TABLE --
-- DROP TABLE IF EXISTS ssucalendar.event_types CASCADE;
CREATE TABLE ssucalendar.event_types(
	event_type_id smallserial NOT NULL,
	name text NOT NULL,
	CONSTRAINT event_type_id PRIMARY KEY (event_type_id)

);
-- ddl-end --
ALTER TABLE ssucalendar.event_types OWNER TO ssucalendar;
-- ddl-end --

-- object: ssucalendar.contacts | type: TABLE --
-- DROP TABLE IF EXISTS ssucalendar.contacts CASCADE;
CREATE TABLE ssucalendar.contacts(
	contact_id smallserial NOT NULL,
	name text,
	phone text,
	email text,
	CONSTRAINT contact_id PRIMARY KEY (contact_id)

);
-- ddl-end --
ALTER TABLE ssucalendar.contacts OWNER TO ssucalendar;
-- ddl-end --

-- object: ssucalendar.categories | type: TABLE --
-- DROP TABLE IF EXISTS ssucalendar.categories CASCADE;
CREATE TABLE ssucalendar.categories(
	category_id smallserial NOT NULL,
	name text NOT NULL,
	CONSTRAINT category_id PRIMARY KEY (category_id)

);
-- ddl-end --
ALTER TABLE ssucalendar.categories OWNER TO ssucalendar;
-- ddl-end --

-- object: event_id | type: CONSTRAINT --
-- ALTER TABLE ssucalendar.event_categories DROP CONSTRAINT IF EXISTS event_id CASCADE;
ALTER TABLE ssucalendar.event_categories ADD CONSTRAINT event_id FOREIGN KEY (event_id)
REFERENCES ssucalendar.events (event_id) MATCH FULL
ON DELETE NO ACTION ON UPDATE NO ACTION;
-- ddl-end --

-- object: category_id | type: CONSTRAINT --
-- ALTER TABLE ssucalendar.event_categories DROP CONSTRAINT IF EXISTS category_id CASCADE;
ALTER TABLE ssucalendar.event_categories ADD CONSTRAINT category_id FOREIGN KEY (category_id)
REFERENCES ssucalendar.categories (category_id) MATCH FULL
ON DELETE NO ACTION ON UPDATE NO ACTION;
-- ddl-end --

-- object: location_id | type: CONSTRAINT --
-- ALTER TABLE ssucalendar.events DROP CONSTRAINT IF EXISTS location_id CASCADE;
ALTER TABLE ssucalendar.events ADD CONSTRAINT location_id FOREIGN KEY (location_id)
REFERENCES ssucalendar.locations (location_id) MATCH FULL
ON DELETE NO ACTION ON UPDATE NO ACTION;
-- ddl-end --

-- object: event_type_id | type: CONSTRAINT --
-- ALTER TABLE ssucalendar.events DROP CONSTRAINT IF EXISTS event_type_id CASCADE;
ALTER TABLE ssucalendar.events ADD CONSTRAINT event_type_id FOREIGN KEY (event_type_id)
REFERENCES ssucalendar.event_types (event_type_id) MATCH FULL
ON DELETE NO ACTION ON UPDATE NO ACTION;
-- ddl-end --

-- object: contact_id | type: CONSTRAINT --
-- ALTER TABLE ssucalendar.events DROP CONSTRAINT IF EXISTS contact_id CASCADE;
ALTER TABLE ssucalendar.events ADD CONSTRAINT contact_id FOREIGN KEY (contact_id)
REFERENCES ssucalendar.contacts (contact_id) MATCH FULL
ON DELETE NO ACTION ON UPDATE NO ACTION;
-- ddl-end --

-- object: grant_12831d6797 | type: PERMISSION --
GRANT CONNECT
   ON DATABASE "SSUCalendar"
   TO scraper,alexaskill;
-- ddl-end --

-- object: grant_72f0eeca73 | type: PERMISSION --
GRANT CREATE,CONNECT
   ON DATABASE "SSUCalendar"
   TO ssucalendar;
-- ddl-end --

-- object: grant_4a2ad2ffc9 | type: PERMISSION --
GRANT CREATE,USAGE
   ON SCHEMA ssucalendar
   TO ssucalendar;
-- ddl-end --

-- object: grant_38ffa274e7 | type: PERMISSION --
GRANT USAGE
   ON SCHEMA ssucalendar
   TO alexaskill,scraper;
-- ddl-end --

-- object: grant_b3589d28bc | type: PERMISSION --
GRANT SELECT
   ON TABLE ssucalendar.events
   TO alexaskill;
-- ddl-end --

-- object: grant_da13024d59 | type: PERMISSION --
GRANT SELECT,INSERT,UPDATE,DELETE,TRUNCATE,REFERENCES,TRIGGER
   ON TABLE ssucalendar.events
   TO scraper;
-- ddl-end --

-- object: grant_3fcda2d5d7 | type: PERMISSION --
GRANT SELECT
   ON TABLE ssucalendar.event_categories
   TO alexaskill;
-- ddl-end --

-- object: grant_f52a0221b4 | type: PERMISSION --
GRANT SELECT,INSERT,UPDATE,DELETE,TRUNCATE,REFERENCES,TRIGGER
   ON TABLE ssucalendar.event_categories
   TO scraper;
-- ddl-end --

-- object: grant_ee188014c3 | type: PERMISSION --
GRANT SELECT
   ON TABLE ssucalendar.locations
   TO alexaskill;
-- ddl-end --

-- object: grant_b42ea4fc6f | type: PERMISSION --
GRANT SELECT,INSERT,UPDATE,DELETE,TRUNCATE,REFERENCES,TRIGGER
   ON TABLE ssucalendar.locations
   TO scraper;
-- ddl-end --

-- object: grant_c930cee991 | type: PERMISSION --
GRANT SELECT
   ON TABLE ssucalendar.event_types
   TO alexaskill;
-- ddl-end --

-- object: grant_d854f04aad | type: PERMISSION --
GRANT SELECT,INSERT,UPDATE,DELETE,TRUNCATE,REFERENCES,TRIGGER
   ON TABLE ssucalendar.event_types
   TO scraper;
-- ddl-end --

-- object: grant_e13bd6ba74 | type: PERMISSION --
GRANT SELECT
   ON TABLE ssucalendar.contacts
   TO alexaskill;
-- ddl-end --

-- object: grant_94d700f137 | type: PERMISSION --
GRANT SELECT,INSERT,UPDATE,DELETE,TRUNCATE,REFERENCES,TRIGGER
   ON TABLE ssucalendar.contacts
   TO scraper;
-- ddl-end --

-- object: grant_6e967c1a64 | type: PERMISSION --
GRANT SELECT
   ON TABLE ssucalendar.categories
   TO alexaskill;
-- ddl-end --

-- object: grant_6ebf452e06 | type: PERMISSION --
GRANT SELECT,INSERT,UPDATE,DELETE,TRUNCATE,REFERENCES,TRIGGER
   ON TABLE ssucalendar.categories
   TO scraper;
-- ddl-end --
```