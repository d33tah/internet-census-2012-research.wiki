# Importing serviceprobes to a PostgreSQL database

## Import raw data

    ALTER TABLE probe ALTER COLUMN fingerprint_md5 SET (n_distinct = -0.33);
    ANALYZE probe;

# Testing viewer

1. See if all of the views actually load in a sensible time.