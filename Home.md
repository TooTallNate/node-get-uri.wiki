Welcome to the node-get-uri wiki!

The `get-uri` Node.js module aims to support as many protocols supported by `curl(1)` as possible:

| Protocol  | `get-uri` Implementation?                                            |
|:---------:|:--------------------------------------------------------------------:|
| `dict`    |  ✗                                                                   |
| `file`    | [✓](https://github.com/TooTallNate/node-get-uri/blob/master/file.js) |
| `ftp`     | [✓](https://github.com/TooTallNate/node-get-uri/blob/master/ftp.js)  |
| `ftps`    |  ✗                                                                   |
| `gopher`  |  ✗                                                                   |
| `http`    | [✓](https://github.com/TooTallNate/node-get-uri/blob/master/http.js) |
| `https`   | [✓](https://github.com/TooTallNate/node-get-uri/blob/master/https.js) |
| `imap`    |  ✗                                                                   |
| `imaps`   |  ✗                                                                   |
| `ldap`    |  ✗                                                                   |
| `ldaps`   |  ✗                                                                   |
| `pop3`    |  ✗                                                                   |
| `pop3s`   |  ✗                                                                   |
| `rtmp`    |  ✗                                                                   |
| `rtsp`    |  ✗                                                                   |
| `scp`     |  ✗                                                                   |
| `sftp`    |  ✗                                                                   |
| `smtp`    |  ✗                                                                   |
| `smtps`   |  ✗                                                                   |
| `telnet`  |  ✗                                                                   |
| `tftp`    |  ✗                                                                   |