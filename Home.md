# Welcome to the node-supervisor wiki!
### Ignore folder "public" changes of `JS` in the watch

    supervisor -i ./public app.js

### No restart node when code have `errors`

    supervisor -i ./public -n error app.js