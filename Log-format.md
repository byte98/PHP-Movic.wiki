Log format is string containing special characters to describe format of log.    
| Content                                |
|----------------------------------------|
|[1. General syntax](#general-syntax)    |
|[2. Data symbols](#data-symbols)        |
|[3. Format symbols](#format-symbols)    |
|[    3.1 Color symbols](#color-symbols) |
|[    3.2 Style symbols](#style-symbols) |
|[    3.2 Reset symbol](#reset-symbol)   |

# General syntax
Syntax of log format string is based on general PHP-Movic syntax:    
`%X%`    
Where `X` can be any of [data symbol](#data-symbols), [format symbol](#format-symbols) or [reset symbol](#reset-symbol).    

Symbols in format string can be repeated. For example:    
`%X% [%Y%]: %Z%`    
Until all of `X`, `Y`and `Z` are valid symbols, log format string is valid too.

# Data symbols
Data symbols contains some information connected with log. List of symbols is following:
- `DATE`:    Represents date and time of log creation formatted according to the [configuration](https://github.com/byte98/PHP-Movic/wiki/Configuration#dateformat)
- `LEVEL`:   Represents level of log
- `PDLVL`:   Represents level of log padded to the length of longest level (all levels will have same length)
- `MESSAGE`: Represents message of log

# Format symbols
Format symbols affects appearance of logs. This is mostly designed for [logging to standard output](https://github.com/byte98/PHP-Movic/wiki/Configuration#LogStdout). If you want to format only standard output, look at [configuration](https://github.com/byte98/PHP-Movic/wiki/Configuration#LogUseFormat) wiki page.

## Color symbols
Color symbols enables coloring of output. General syntax is following:    
`%CB[<COLOR>]%` for background color, or    
`%CF[<COLOR>]%` for foreground color.    
Where `<COLOR>` can be any of following: `BLACK`, `GRAY`, `WHITE`, `RED`, `GREEN`, `BLUE`, `CYAN`, `MAGENTA`or `YELLOW`.

## Style symbols
Style symbols can change style of output. This feature is not supported everywhere, so it may not appear in output.    
Style symbols uses general syntax:    
`%<STYLE>%`, where `<STYLE>` can be anything from list below:
- `B` for **bold** text
- `I` for _italic_ text
- `U` for underlined text

Note: This symbols works only in supported enivronments.

## Reset symbol
Reset symbols resets all currently set formatting and sets everything to system defaults.    
Syntax: `%FR%`
