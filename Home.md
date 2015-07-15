Welcome to the ratelimitd wiki!

# ratelimitd : Rate Limiting Solution With [Redis](http://redis.io) Backend For [Postfix](http://www.postfix.org)

  - Uses the policyd protocol to communicate with [Postfix](http://www.postfix.org)
  - Uses [Redis](http://redis.io) As its data store for quota
  - Provides various lookup methods to differentiate keys.(ip,sender etc) so that they can have different rate limits
  - Its a single threaded server and uses async network programming [Poll]

ratelimitd is a lightweight rate limiting daemon based on the policyd protocol provided by [Postfix](http://www.postfix.org). It is similar to the way policyd/cluebringer programs except that this is written in python and uses [Redis](http://redis.io) as its data store for speed.

### Version
1.0

### Installation

For RHEL based systems
    
    simply download the rpm and then
```
sudo yum install filename.rpm
```

### Requirements

ratelimitd needs the following packages/libs

* Python 2.6+. [3.x Not Supported]
* Pip packages
    * redis  [Please install redis python lib from pip only]
    * hiredis [For Performance]
* [Redis](http://redis.io) Server 3+

### Links To Help Setup ratelimitd

* [Getting Started Guide](https://github.com/EnduranceIndia/ratelimitd/wiki/Getting-Started)
* [Help On ProfileLookUp Methods](https://github.com/EnduranceIndia/ratelimitd/wiki/ProfileLookUp-Methods)


### Todo

* Add more Lookup Types For Profile
    *   postgresql
    *   mysql

### License

Apache License, Version 2.0
