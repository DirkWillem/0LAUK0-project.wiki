Below the DDL (Data Definition Language) is stated for the cloud database. The database was run in the test and cloud environments using PostgreSQL 9.6

```sql
create sequence users_id_seq;
create sequence medications_id_seq;
create sequence doses_id_seq;
create sequence dosehistory_id_seq;
create sequence dispensers_id_seq;

create table users
(
  id integer default nextval('users_id_seq'::regclass) not null
    constraint users_id_pk
    primary key,
  username varchar(255) not null,
  fullname varchar(255) not null,
  passwordhash varchar(255) not null,
  role varchar(255) not null,
  email varchar(255),
  birthdate date,
  gender varchar(16),
  phone varchar(16)
);

create table patientrelations
(
  patientid integer not null
    constraint patientrelationspatient
    references users,
  relationid integer not null
    constraint patientrelationsrelation
    references users,
  constraint patientrelations_patientid_relationid_pk
  primary key (patientid, relationid)
);

create table medications
(
  id integer default nextval('medications_id_seq'::regclass) not null
    constraint medications_pkey
    primary key,
  title varchar(255) not null,
  description text not null
);

create table doses
(
  id integer default nextval('doses_id_seq'::regclass) not null
    constraint doses_id_pk
    primary key,
  title varchar(255) not null,
  dispenseafter time not null,
  dispensebefore time not null,
  description text,
  userid integer not null
    constraint doseusers
    references users,
  createdon timestamp with time zone default now() not null
);

create table dosemedications
(
  doseid integer not null
    constraint dosemedicationdose
    references doses,
  medicationid integer not null
    constraint dosemedicationmedication
    references medications,
  amount integer not null,
  constraint dosemedications_doseid_medicationid_pk
  primary key (doseid, medicationid)
);

create table dosehistory
(
  id integer default nextval('dosehistory_id_seq'::regclass) not null
    constraint dosehistory_pkey
    primary key,
  doseid integer not null
    constraint dosehistorydose
    references doses,
  dispensedday date not null,
  dispensedtime time with time zone not null
);

create table dispensers
(
  id integer default nextval('dispensers_id_seq'::regclass) not null
    constraint dispensers_pkey
    primary key,
  title varchar(255) not null,
  authtoken varchar(255) not null
);

create table prnmedications
(
  id serial not null
    constraint prnmedications_pkey
    primary key,
  userid integer not null
    constraint prnmedicationsuser
    references users
    on update cascade on delete cascade,
  medicationid integer not null
    constraint prnmedicationsmedication
    references medications
    on update cascade on delete cascade,
  maxdaily integer,
  mininterval integer,
  description text
);

create unique index prnmedications_userid_medicationid_uindex
  on prnmedications (userid, medicationid);

create table prnhistory
(
  id serial not null
    constraint prnhistory_pkey
    primary key,
  prnmedicationid integer
    constraint prnhistoryprnmedication
    references prnmedications
    on update cascade on delete cascade,
  dispensedtime time with time zone,
  dispensedday date
);

``` 