### Kevoree configuration file

#### Location
`$HOME/.kevoree/config.json`

#### Sample config.json
```json
{
  "user": {
    "login": "kevoree",
    "password": "theKevoreePassword"
  },
  "registry": {
    "host": "registry.kevoree.org",
    "port": 443,
    "ssl": true,
    "oauth": {
      "client_secret": "kevoree_registryapp_secret",
      "client_id": "kevoree_registryapp"
    }
  }
}
```

### Kevoree Node.js command-line client "init"
The new Node.js `kevoree`  command-line client has a tool to create that file for you using answer to prompted questions:

```sh
$ npm i -g kevoree-cli
```

```sh
$ kevoree init
```

