Log format is string containing special characters to describe format of log.    
| Content                            |
|------------------------------------|
|[1. General syntax](#general-syntax)|
|[2. Data symbols](#data-symbols)    |
|[3. Format symbols](#format-symbols)|

# General syntax
Syntax of log format string is based on general PHP-Movic syntax:    
`%X%`    
Where `X` can be any of [data symbol](#data-symbols) or [format symbol](#format-symbols).    

Symbols in format string can be repeated. For example:    
`%X% [%Y%]: %Z%`    
Until all of `X`, `Y`and `Z` are valid symbols, log format string is valid too.

# Data symbols
Data symbols contains some information connected with log. List of symbols is following:
- `DATE`:    Represents date of log creation
- `TIME`:    Represents time of log creation
- `LEVEL`:   Represents level of log
- `MESSAGE`: Represents message of log

# Format symbols
Format symbols affects appearance of logs. This is mostly designed for [logging to standard output](https://github.com/byte98/PHP-Movic/wiki/Configuration#LogStdout). If you want to format only standard output, look at [configuration](https://github.com/byte98/PHP-Movic/wiki/Configuration#LogUseFormat) wiki page.