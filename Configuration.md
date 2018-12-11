Configuration file could be set in command line by <i>--config</i> option or it will be read from <i>./config.yaml</i> from current directory. If config file was not set, default config values.

endpoints_file - file to read API Endpoints definitions from. Default is ./endpoints.yaml

endpoints_dir: - directory to search files *.yaml to read API Endpoints definitions from. Default is ./endpoints

generators_file: - file to read generators definitions from. Default is ./generators.yaml

generators_dir:  - directory to search files *.yaml to read generetors definitions from. Default is ./generators

http_connect_timeout: - HTTP connection timeout in seconds. Default 0 - no timeout

http_read_timeout: - HTTP read timeout in seconds. Default is value of default_socket_timeout PHP ini setting

http_max_redirects: - maximal count of HTTP redirects allowed. Default is 0 - no redirects allowed

default_date_format: - format to convert Dates to Strings. Default is \DateTime::ISO8601

default_timezone: - system timezone

json_max_depth: - 512 -

random_seed: - integer seed for initiate random functions. Default value selected randomly.

faker_locale: en_US