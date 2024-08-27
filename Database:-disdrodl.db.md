The SQLite database `/data/disdroDL/disdrodl.db` is where the telegram messages received in DisdroDL main.py are stored, to be later exported into daily NetCDFs.

# Query disdrodl.db

Request all column names: `sqlite3 /data/disdroDL/disdrodl.db "PRAGMA table_info(disdrodl);"`

```
0|id|INTEGER|0||1
1|timestamp|REAL|0||0
2|datetime|TEXT|0||0
3|sensor_id|TEXT|0||0
4|telegram|TEXT|0||0

```

## First record:

`sqlite3 /data/disdroDL/disdrodl.db "SELECT id, timestamp, datetime FROM disdrodl ORDER BY id LIMIT 1;"`

`1|1724752800.49947|2024-08-27T10:00:00.499470+00:00`

## Last record:

`sqlite3 /data/disdroDL/disdrodl.db "SELECT id, timestamp, datetime FROM disdrodl ORDER BY id DESC LIMIT 1;"`

`13|1724753520.40454|2024-08-27T10:12:00.404541+00:00`

## Find Empty telegram between dates:

`sqlite3 /data/disdroDL/disdrodl.db " SELECT datetime, telegram FROM disdrodl WHERE timestamp >= 1713139200 AND timestamp < 1713225599 AND telegram = '';"`


# Note on POSIX timestamps 
Python docs on [datetime.datetime.fromtimestamp](https://docs.python.org/3.3/library/datetime.html#datetime.datetime.fromtimestamp) states that:
> Return the local date and time corresponding to the POSIX timestamp, such as is returned by time.time(). If optional argument tz is None or not specified, the timestamp is converted to the platform’s local date and time, and the returned datetime object is naive.

Hence, to prevent naive dates (without time-zone info), the conversion of a POSIX timestamp (such as the db `timestamps` values to python `datetime` objects, should include the UTC timezone ie. `datetime.fromtimestamp(ts, tz=timezone.utc)`

