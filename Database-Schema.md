# THE SCHEMA ON THIS PAGE IS NOT UPDATED WITH THE PRODUCTION SCHEMA OR THE SCHEMA IN THE CODE REPO, DO NOT RUN THIS
# [THE LATEST PRODUCTION SCHEMA CAN BE FOUND HERE](https://github.com/370-Alexa-Project/CS370_Echo_Demo/blob/ssu-calendar/Database/schema.sql)

## Design

### Motivation

A database schema must find the intersection between the information needed by the application, the performance requirements of the application, the desire to minimize the use of resources (memory, bandwidth, storage, power, ...), and security considerations (principle of least privilege).

### Process

The process for reaching this intersection starts with gathering the data requirements of the application (what information is needed?) and transforming that group of fields into a database schema that minimizes the use of resource, through the process of database normalization.

A spreadsheet with some dummy data was used to help with this process, [and can be found here](https://docs.google.com/spreadsheets/d/1vtQ4-_PDPbjfDUF8oAocxdEU1J9fbBrSxp68MA6Phcc). Normalization is an iterative process. The multiple sheets in the spreadsheet correspond to the successive stages of normalization. 

#### Data and Storage (Normalization)

Starting with the set of desired fields deemed relevant to the application (how that was determined is described in [Calendar Fields](https://github.com/370-Alexa-Project/CS370_Echo_Demo/wiki/Calendar-Fields)), an unnormalized, flat table schema is produced (and filled with some sample data). Then the schema is tweaked to satisfy first normal form, second normal form, and finally third normal form. The result is a database schema optimized (roughly) for space.

#### Performance

Performance optimizations are kept in mind to an extent, by not normalizing certain fields (thus reducing the number of joins) where it does not pose a significant space problem. This is really just an excuse to be lazy, at this point. Further performance optimizations will come with performance testing, at a later time. Don't worry too much about performance until you know it is a problem. Then you will be able to identify the bottlenecks and focus effort where it matters.

#### Security

Security is fairly straightforward in this application. Consider that the users of our skill will never need to modify the calendar. Therefore, our schema should include a role with read-only access, to be used by the skill application. The scraper will never need to create a table or alter roles, but it will need to modify rows of tables. So we will create a role for the scraper with only those permissions it requires. We will also create one administrative role with access to the whole schema.

## Diagram

[![diagram of schema](https://whynot.click/images/SSUCalendar.png)](https://whynot.click/images/SSUCalendar.png)

## SQL

The database was modeled in pgModeler and exported as SQL, then modified to reach the code below.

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

_NOTE: You will need to change the line `CREATE ROLE ssuadmin WITH ROLE wolfpack;` near the beginning of the file to use your actual username for the database._
_Also change the database name at the end of the file where indicated if your database is not named "SSUCalendar"._

```sql
--
-- Roles
--

CREATE ROLE scraper;
CREATE ROLE ssuadmin WITH ROLE wolfpack; -- EDIT HERE --
CREATE ROLE alexaskill;


--
-- Schema
--

CREATE SCHEMA ssucalendar;
ALTER SCHEMA ssucalendar OWNER TO ssuadmin;

SET search_path TO pg_catalog,public,ssucalendar;


--
-- Tables
--

CREATE TABLE ssucalendar.event_categories(
  event_id smallint NOT NULL,
  category_id smallint NOT NULL,
  CONSTRAINT event_categories_id PRIMARY KEY (event_id,category_id)
);
ALTER TABLE ssucalendar.event_categories OWNER TO ssuadmin;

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
ALTER TABLE ssucalendar.events OWNER TO ssuadmin;

CREATE TABLE ssucalendar.locations(
  location_id smallserial NOT NULL,
  name text NOT NULL,
  CONSTRAINT location_id PRIMARY KEY (location_id)
);
ALTER TABLE ssucalendar.locations OWNER TO ssuadmin;

CREATE TABLE ssucalendar.event_types(
  event_type_id smallserial NOT NULL,
  name text NOT NULL,
  CONSTRAINT event_type_id PRIMARY KEY (event_type_id)
);
ALTER TABLE ssucalendar.event_types OWNER TO ssuadmin;

CREATE TABLE ssucalendar.contacts(
  contact_id smallserial NOT NULL,
  name text,
  phone text,
  email text,
  CONSTRAINT contact_id PRIMARY KEY (contact_id)
);
ALTER TABLE ssucalendar.contacts OWNER TO ssuadmin;

CREATE TABLE ssucalendar.categories(
  category_id smallserial NOT NULL,
  name text NOT NULL,
  CONSTRAINT category_id PRIMARY KEY (category_id)
);
ALTER TABLE ssucalendar.categories OWNER TO ssuadmin;


--
-- Foreign key constraints
--

-- TODO: figure out correct ON DELETE behaviors

ALTER TABLE ssucalendar.event_categories ADD CONSTRAINT event_id FOREIGN KEY (event_id)
  REFERENCES ssucalendar.events (event_id) MATCH FULL
  ON DELETE NO ACTION ON UPDATE NO ACTION;

ALTER TABLE ssucalendar.event_categories ADD CONSTRAINT category_id FOREIGN KEY (category_id)
  REFERENCES ssucalendar.categories (category_id) MATCH FULL
  ON DELETE NO ACTION ON UPDATE NO ACTION;

ALTER TABLE ssucalendar.events ADD CONSTRAINT location_id FOREIGN KEY (location_id)
  REFERENCES ssucalendar.locations (location_id) MATCH FULL
  ON DELETE NO ACTION ON UPDATE NO ACTION;

ALTER TABLE ssucalendar.events ADD CONSTRAINT event_type_id FOREIGN KEY (event_type_id)
  REFERENCES ssucalendar.event_types (event_type_id) MATCH FULL
  ON DELETE NO ACTION ON UPDATE NO ACTION;

ALTER TABLE ssucalendar.events ADD CONSTRAINT contact_id FOREIGN KEY (contact_id)
  REFERENCES ssucalendar.contacts (contact_id) MATCH FULL
  ON DELETE NO ACTION ON UPDATE NO ACTION;


--
-- Permissions
--

GRANT CONNECT
  ON DATABASE "SSUCalendar" -- put your database name here if different
  TO scraper,alexaskill;

GRANT CREATE,CONNECT
  ON DATABASE "SSUCalendar" -- put your database name here if different
  TO ssuadmin;

GRANT CREATE,USAGE
  ON SCHEMA ssucalendar
  TO ssuadmin;

GRANT USAGE
  ON SCHEMA ssucalendar
  TO alexaskill,scraper;

GRANT SELECT
  ON TABLE ssucalendar.events
  TO alexaskill;

GRANT SELECT,INSERT,UPDATE,DELETE,TRUNCATE,REFERENCES,TRIGGER
  ON TABLE ssucalendar.events
  TO scraper;
```

For testing purposes, the following SQL will clear out the database so you can start over from scratch:

```sql
-- This file will wipe out SSUCalendar! BE CAREFUL! --

-- Change the database names here if yours differ. --
REVOKE ALL ON DATABASE "SSUCalendar" FROM alexaskill;
REVOKE ALL ON DATABASE "SSUCalendar" FROM scraper;
REVOKE ALL ON DATABASE "SSUCalendar" FROM ssuadmin;

DROP SCHEMA ssucalendar CASCADE;

DROP ROLE alexaskill;
DROP ROLE scraper;
DROP ROLE ssuadmin;
```