## Database diagram

![Знімок екрана з 2023-09-07 14-51-57](https://github.com/aghorianducalis/lifetime/assets/24479164/bcc48309-9b84-4a53-9306-fea5eeb64ee4)

## Schema (PostgreSQL)

`create table if not exists users`
`(`
    `id                uuid         not null`
        `primary key,`
    `name              varchar(255) not null,`
    `email             varchar(255) not null`
        `constraint users_email_unique`
            `unique,`
    `email_verified_at timestamp(0),`
    `password          varchar(255) not null,`
    `remember_token    varchar(100),`
    `created_at        timestamp(0),`
    `updated_at        timestamp(0)`
`);`

`create table if not exists coordinates`
`(`
    `id         bigserial`
        `primary key,`
    `x          double precision not null,`
    `y          double precision not null,`
    `z          double precision not null,`
    `t          timestamp(0)     not null,`
    `created_at timestamp(0),`
    `updated_at timestamp(0)`
`);`

`create table if not exists coordinate_user`
`(`
    `id            bigserial`
        `primary key,`
    `coordinate_id bigint not null`
        `constraint coordinate_user_coordinate_id_foreign`
            `references coordinates`
            `on delete cascade,`
    `user_id       uuid   not null`
        `constraint coordinate_user_user_id_foreign`
            `references users`
            `on delete cascade`
`);`

`create table if not exists events`
`(`
    `id          uuid         not null`
        `primary key,`
    `title       varchar(255) not null`
        `constraint events_title_unique`
            `unique,`
    `description text         not null,`
    `created_at  timestamp(0),`
    `updated_at  timestamp(0)`
`);`

`create table if not exists event_user`
`(`
    `id       bigserial`
        `primary key,`
    `event_id uuid not null`
        `constraint event_user_event_id_foreign`
            `references events`
            `on delete cascade,`
    `user_id  uuid not null`
        `constraint event_user_user_id_foreign`
            `references users`
            `on delete cascade`
`);`

`create table if not exists coordinate_event`
`(`
    `id            bigserial`
        `primary key,`
    `coordinate_id bigint`
        `constraint coordinate_event_coordinate_id_foreign`
            `references coordinates`
            `on delete set null,`
    `event_id      uuid not null`
        `constraint coordinate_event_event_id_foreign`
            `references events`
            `on delete cascade`
`);`

`create table if not exists resource_types`
`(`
    `id          uuid         not null`
        `primary key,`
    `title       varchar(255) not null`
        `constraint resource_types_title_unique`
            `unique,`
    `description text         not null,`
    `created_at  timestamp(0),`
    `updated_at  timestamp(0)`
`);`

`create table if not exists resource_type_user`
`(`
    `id               bigserial`
        `primary key,`
    `resource_type_id uuid not null`
        `constraint resource_type_user_resource_type_id_foreign`
            `references resource_types`
            `on delete cascade,`
    `user_id          uuid not null`
        `constraint resource_type_user_user_id_foreign`
            `references users`
            `on delete cascade`
`);`

`create table if not exists resources`
`(`
    `id               uuid             not null`
        `primary key,`
    `amount           double precision not null,`
    `resource_type_id uuid             not null`
        `constraint resources_resource_type_id_foreign`
            `references resource_types`
            `on delete restrict,`
    `created_at       timestamp(0),`
    `updated_at       timestamp(0)`
`);`

`create table if not exists resource_user`
`(`
    `id          bigserial`
        `primary key,`
    `resource_id uuid not null`
        `constraint resource_user_resource_id_foreign`
            `references resources`
            `on delete cascade,`
    `user_id     uuid not null`
        `constraint resource_user_user_id_foreign`
            `references users`
            `on delete cascade`
`);`

`create table if not exists event_resource`
`(`
    `id          bigserial`
        `primary key,`
    `event_id    uuid not null`
        `constraint event_resource_event_id_foreign`
            `references events`
            `on delete cascade,`
    `resource_id uuid not null`
        `constraint event_resource_resource_id_foreign`
            `references resources`
            `on delete cascade`
`);`

`create table if not exists locations`
`(`
    `id            uuid         not null`
        `primary key,`
    `title         varchar(255) not null`
        `constraint locations_title_unique`
            `unique,`
    `description   text         not null,`
    `coordinate_id bigint`
        `constraint locations_coordinate_id_foreign`
            `references coordinates`
            `on delete set null,`
    `created_at    timestamp(0),`
    `updated_at    timestamp(0)`
`);`

