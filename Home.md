# Resources

## LSQ

* Website: https://dice-group.github.io/LSQ/
* Code: https://github.com/dice-group/LSQ
* Code: https://github.com/AKSW/LSQ (https://github.com/AKSW/LSQ/issues/7)
* Run: `lsq -f input.log -o output.ttl -r q` (Tested with part of SWDF.log, 1.1 GB, link at LSQ website)
* Run from Eclipse: Use project _lsq-cli_ and class _org.aksw.simba.lsq.cli.main.MainLSQ_. Set CL arguments.

### LSQ coding

* Input formats: [WebLogParser.java](https://github.com/dice-group/LSQ/blob/master/lsq-core/src/main/java/org/aksw/simba/lsq/util/WebLogParser.java)
* Input formats seem to be loaded by using [default-log-formats.ttl](https://github.com/dice-group/LSQ/blob/master/lsq-cli/src/main/java/org/aksw/simba/lsq/cli/main/LsqCliParser.java#L89)

## Weka / ARFF

* https://www.cs.waikato.ac.nz/ml/weka/
* https://waikato.github.io/weka-wiki/arff/