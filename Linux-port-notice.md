### Executable permission
* `tools/node` and `tools/nodejs/node_modules/.bin/gulp` need executable permission
manual run cmd `chmod +x tools/node` and `chmod +x tools/nodejs/node_modules/.bin/gulp`
* Or add command to app

### Fatal error: watch ENOSPC
* run command `sudo bash -c 'echo 524288 > /proc/sys/fs/inotify/max_user_watches'`
* Or test add command to app

### node executable for linux and sass binding native module
* download node executable for linux put it in `tools/node` 
* download node-sass [native-module](https://github.com/sass/node-sass/releases) put it in `tools/nodejs/node_modules/node-sass/vendor/linux-x64-48/binding.node`

### PATH environment variable separator in linux `:` different with windows `;`
```javascript
var PATH = [
    Path.resolve(Path.join('tools', 'nodejs', 'node_modules', '.bin')) + '/',
    Path.resolve(Path.join('tools', 'nodejs')) + '/',
    Path.resolve(Path.join('tools', 'git', 'bin')) + '/',
    process.env['PATH']
].join(process.platform === 'linux' ? ':' : ';');
```