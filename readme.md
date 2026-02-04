Really Simple Logger
--------------------

Really simple logger class, originally created for the
https://github.com/uaf-arctic-eco-modeling/Input_production
project

installation
------------

Install with `pip install really-simple-logger`

use
---

The logger has 4 logging levels DEBUG, INFO, WARN, and ERROR. What these mean is up to the user!

Example usage

```
import rs_logger

## create a log that will print INFO, WARN, and ERROR 
## messages
log = rs_logger.Logger(verbose_levels=rs_logger.INFO)

## will print: 
## INFO [2026-01-23 09:11:02.439872]: The first message!
log.info('The first message!')

## Will not print anything.
log.debug('The second message!')

## Will print:
## ERROR [2026-01-23 09:11:02.440048]: The third message!
## Note you must manually throw an error if you want
## that behavior.
log.error('The third message!')

## Saves to example-log.txt
log.save('example-log.txt')

```


Result in example-log.txt
```
INFO [2026-01-23 09:11:02.439872]: The first message!
DEBUG [2026-01-23 09:11:02.440011]: The second message!
ERROR [2026-01-23 09:11:02.440048]: The third message!
```
