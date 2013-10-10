    select pg_terminate_backend(procpid) from pg_stat_activity where datname='kms_dev';
    drop database kms_dev;
    create database kms_dev;