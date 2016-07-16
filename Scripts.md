## Create user programmatically

```javascript
process.umask(077);

var argv = process.argv;

if (argv.length < 4) {
  console.log("2 arguments required, example: node x.js username password");
  process.exit(0);
  return;
}

var reStore = require('restore'),
    store   = new reStore.FileTree({path: '/path/to/restore'}),
//or redis

server  = new reStore({
  store:  store,
  http:   {host: '127.0.0.1', port: 8001},
  allow: {signup: true}
});

server._store.createUser({
  username: argv[2],
  password: argv[3],
  email: 'test@sagnitude.com'
}, function(err) {
  if (err) {
    console.log('ERROR: ' + JSON.stringify())
  } else {
    console.log('Success');
  }
});
```