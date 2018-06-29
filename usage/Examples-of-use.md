1.  Launch as a service against localhost:

    `tng-sdk-traffic --service --address 127.0.0.1 --port 8000`

2.  List the traffic objects created:

    `tng-sdk-traffic traffic-object --list`

3.  Add a traffic object to the DB:

    `tng-sdk-traffic traffic-object --add '{"name": "object1", "protocol": "UDP"}'`

4.  View details of a traffic object:

    `tng-sdk-traffic traffic-object --detail 805e130b-3e54-11e8-819f-a0c5897a10ac`

5.  Remove a traffic object:

    `tng-sdk-traffic traffic-object --remove 805e130b-3e54-11e8-819f-a0c5897a10ac`

6.  Start a traffic flow:

    `tng-sdk-traffic flow --start 805e130b-3e54-11e8-819f-a0c5897a10ac`
