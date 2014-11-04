See https://github.com/4teamwork/errbit-python#ignore-file for more information.

ErrBit Ignore file:
```json
{
  "exception_msg": [
    ".*Couldn't lock .*\\.lock",
    ".*PreconditionFailed.*",
    ".*Token 'ATOM' required, u'AND' found.*",
    ".*\\{'info': 'NDS error: failed authentication \\(-669\\)', 'desc': 'Invalid credentials'\\}.*",
    ".*info': '80090308: LdapErr: DSID-0C0903A9, comment: AcceptSecurityContext error.*"
  ]
}
```

Please be aware that these are python regular expression strings, so escape special characters when needed. Please also be aware that these are JSON file so backslashes need to be escaped as well.

Default path for the configuration file is: `/home/zope/.errbit/errbit_ignore.json`
