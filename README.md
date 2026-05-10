load_config_map is a simple vendorable library for parsing config files to a dict

all parsing api's are lazy loaded. 
supported apis:
tomlkit (if installed)
tomllib (falls back to if tomkit is not available)
json


api:
parse(path:Path, defaults:dict|None=None, parser_override: Parser|None=None)

