
# Issue: malformed telegrams

* incomplete telegrams:
    * include often strange characters: \x (sign of a corrupt telegram)


# Issue: CSV timestamps in CET


In fa4474f7 I have been trying to convert one CSV to NetCDF. While doing I not a discrepancy in the timestamps of that files 

The timestamp in the fisrt CSV row is (when convert to UTC datetime) `2023-11-05 23:00:51` while it should be `2023-11-06 00:00:51`

While discussing it with @rmackenzie, @rmackenzie thinks that the Parsivel Pi and script might have been running on local time and not UTC


From the top of my head I do now know how to solve this issue.

What I suggest for now is 
* parse_disdro_csv.py script, assuming correct dates 
* do the rest of the work on this MR
* start running the main.py and export_disdrodlDB2NC.py in production Parsivel machines

After handle the CSV. We might do some manipulation of the historical CSV to create "chucks row" between 00:00:00(UTC) and 23:59:58(UTC)


```
Compare: ts_dt 2023-11-05 23:00:51.903300+00:00 Telegram.timestamp: 2023-11-05T23:00:51 telegram_data[datetime]: 2023-11-06T00:00:51 telegram_data[timestamp]: 2023-11-05T23:00:51
Compare: ts_dt 2023-11-05 23:01:51.829183+00:00 Telegram.timestamp: 2023-11-05T23:01:51 telegram_data[datetime]: 2023-11-06T00:01:51 telegram_data[timestamp]: 2023-11-05T23:01:51
Compare: ts_dt 2023-11-05 23:02:51.915506+00:00 Telegram.timestamp: 2023-11-05T23:02:51 telegram_data[datetime]: 2023-11-06T00:02:51 telegram_data[timestamp]: 2023-11-05T23:02:51
```


Let's use the parsivel CSV from PAR007 which are in project drives
* `/staff-umbrella/Parsivel/PAR007_Cabauw_Tower/2023/202305/20230501.csv`
* `/staff-umbrella/Parsivel/PAR007_Cabauw_Tower/2023/202305/20230502.csv`


The table fields: 
* in $`\textcolor{blue}{\text{blue}}`$: come from the CSVs
* in $`\textcolor{red}{\text{red}}`$: calculated by @agoncalvesdeol  in script post below

The table rows present 3 first and 3 last rows of both CSVS

If we start with the first row of `20230501.csv`, we can note that
* the recording of data was started at 2023-05-01T00:00:33 (CET) which in UTC at, that time of year, corresponds to 2023-04-30T22:00:33 

This occurs because the [POSIX or UNIX timestamp](https://en.wikipedia.org/wiki/Unix_time) stored as naive time object (not time-zone info), and as such the computer local timezone was taken and used as the time-reference for conducting the CSV writing operations. (More on Unix time and python at the end of this comment) 


# Note on POSIX timestamps 
Python docs on [datetime.datetime.fromtimestamp](https://docs.python.org/3.3/library/datetime.html#datetime.datetime.fromtimestamp) states that:
> Return the local date and time corresponding to the POSIX timestamp, such as is returned by time.time(). If optional argument tz is None or not specified, the timestamp is converted to the platform’s local date and time, and the returned datetime object is naive.

Hence, to prevent naive dates (without time-zone info), the conversion of a POSIX timestamp (such as the db `timestamps` values to python `datetime` objects, should include the UTC timezone ie. `datetime.fromtimestamp(ts, tz=timezone.utc)`


| $`\textcolor{blue}{\text{datetime}}`$              | $`\textcolor{blue}{\text{ POSIX timestamp}}`$ | $`\textcolor{blue}{\text{telegram}}`$                                 | Source file  | $`\textcolor{red}{\text{Datetime (UTC)}}`$      | $`\textcolor{red}{\text{Datetime (CET)}}`$  |
|---------------------|------------------|------------------------------------------|--------------|---------------------|---------------------|
| 20230501-000033     | 1682892033.18392 | b'0000.000;0066.01;00;00; NP; ...etc...' | 20230501.csv | 2023-04-30T22:00:33 | 2023-05-01T00:00:33 |
| 20230501-000133     | 1682892093.15804 | b'0000.000;0066.01;00;00; NP; ...etc…'   | 20230501.csv | 2023-04-30T22:01:33 | 2023-05-01T00:01:33 |
| 20230501-000233     | 1682892153.22883 | b'0000.011;0066.01;00;00; NP; ...etc…'   | 20230501.csv | 2023-04-30T22:02:33 | 2023-05-01T00:02:33 |
| …fastforward to end |                  |                                          |              |                     |                     |
| 20230501-235833     | 1682978313.2361  | b'0000.000;0066.72;00;00; NP; ...etc…'   | 20230501.csv | 2023-05-01T21:58:33 | 2023-05-01T23:58:33 |
| 20230501-235933     | 1682978373.22492 | b'0000.000;0066.72;00;00; NP; ...etc…'   | 20230501.csv | 2023-05-01T21:59:33 | 2023-05-01T23:59:33 |
| 20230501-000033     | 1682892033.18392 | b'0000.000;0066.01;00;00; NP; ...etc…'   | 20230501.csv | 2023-04-30T22:00:33 | 2023-05-01T00:00:33 |
|                     |                  |                                          |              |                     |                     |
|                     |                  |                                          |              |                     |                     |
| 20230502-000033     | 1682978433.23213 | b'0000.000;0066.72;00;00; NP; ...etc…'   | 20230502.csv | 2023-05-01T22:00:33 | 2023-05-02T00:00:33 |
| 20230502-000133     | 1682978493.23779 | b'0000.000;0066.72;00;00; NP; ...etc…'   | 20230502.csv | 2023-05-01T22:01:33 | 2023-05-02T00:01:33 |
| 20230502-000233     | 1682978553.24405 | b'0000.000;0066.72;00;00; NP;...etc...'  | 20230502.csv | 2023-05-01T22:02:33 | 2023-05-02T00:02:33 |
| …fastforward to end |                  |                                          |              |                     |                     |
| 20230502-235833     | 1683064713.33861 | b'0000.000;0073.85;00;00; NP; ...etc…'   | 20230502.csv | 2023-05-02T21:58:33 | 2023-05-02T23:58:33 |
| 20230502-235933     | 1683064773.39415 | b'0004.797;0073.93;73;75; +SN; ...etc…'  | 20230502.csv | 2023-05-02T21:59:33 | 2023-05-02T23:59:33 |
| 20230502-000033     | 1682978433.23213 | b'0000.000;0066.72;00;00; NP; ...etc...' | 20230502.csv | 2023-05-01T22:00:33 | 2023-05-02T00:00:33 |


> A naive object does not contain enough information to unambiguously locate itself relative to other date/time objects. Whether a naive object represents Coordinated Universal Time (UTC), local time, or time in some other timezone is purely up to the program, just like it is up to the program whether a particular number represents metres, miles, or mass. Naive objects are easy to understand and to work with, at the cost of ignoring some aspects of reality.
https://docs.python.org/3/library/datetime.html#aware-and-naive-objects