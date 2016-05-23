# Usage:

Imagine you have a data-center with multiple probes (Humidity,temperature, pressure ...) and you wand to calculate an average or the probes need a gauging factor.

This little check-script does this job.

Example: Multiplication

`./check_snmp_numeracy.pl -H 10.10.30.168 -C secret -o .1.3.6.1.4.1.13595.2.2.3.1.4.324.0 -u % --label=Humidity --calc='#oid# * 0.02'`

Example: Multiplication and average

`./check_snmp_numeracy.pl -H 10.10.30.168 -C secret -o .1.3.6.1.4.1.13595.2.2.3.1.4.84.0,.1.3.6.1.4.1.13595.2.2.3.1.4.164.0,.1.3.6.1.4.1.13595.2.2.3.1.4.244.0 -u % --label=Humidity --calc='((#oid0# * 0.02) + (#oid1# * 0.02) + (#oid2# * 0.02))/3'`

## Option: --calc

* There have to ba as may #oidX#-wildcards as there are OID's
* #oidX#-wildcards  can be usde multiple times. Example: -–calc='( #oid0# *(#oid0#/2))'
* if there is no option --calc an average will be calculated automatically.

# ;)

Nowadays [graphite](http://graphite.wikidot.com/) will probably do a better job than my script  ...