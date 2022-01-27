> To start quick make sure you have [installation step](https://github.com/chkware/cli/wiki/2.Installation_Guide) completed.

To quick start let's try with something fresh, and live. We will test COVID-19 data from RapidAPI.

### Steps:

1. Setup `chk`
2. Register or login to https://rapidapi.com
3. Subscribe to https://rapidapi.com/Gramzivi/api/covid-19-data/ this source.
4. Create a directory called `~/project` and `covid-19.chk` in it
5. Now open `covid-19.chk` file and add following data
```yaml
---
request:
  url: https://covid-19-data.p.rapidapi.com/report/country/code
  url_params:
    code: bd
    date: "2020-04-01"
  method: GET
  headers:
    X-RapidAPI-Host: "covid-19-data.p.rapidapi.com"
    X-RapidAPI-Key: "<your X-RapidAPI-Key>"
```
5. hit enter writing following command on terminal
```bash
$ cd ~/project
$ chk covid-19.chk
```
6. You'll get output like this
```text
HTTP/1.1 200 OK
Cache-Control: no-cache, private
Content-Type: application/json
Date: Sun, 23 Jan 2022 04:28:35 GMT
ETag: "69236d0ee4cbd7e37314028f0a8b01be"
Server: RapidAPI-1.2.8
Vary: Accept
X-RapidAPI-Region: AWS - ap-southeast-1
X-RapidAPI-Version: 1.2.8
X-RateLimit-Requests-Limit: 50000
X-RateLimit-Requests-Remaining: 49988
X-RateLimit-Requests-Reset: 2175151
Content-Length: 182
Connection: keep-alive

[{'country': 'Bangladesh', 'provinces': [{'province': 'Bangladesh', 'confirmed': 54, 'recovered': 25, 'deaths': 6, 'active': 23}], 'latitude': 23.684994, 'longitude': 90.356331, 'date': '2020-04-01'}]
```

Bazinga!!! You just fetch a live API. Further, you can save `.chk` files in git so that you can run it from anywhere, where **Chkware** is installed. Cheers.
