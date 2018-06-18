Issue: https://github.com/mozilla/hubs/issues/411


- Create a new environment. You'll probably need an m3.medium instance at least, since yarn can consume a lot of memory at times.
- Upgrade nodejs: `$ nvm install 9`
- Install yarn
- Run `$ git clone https://github.com/mozilla/hubs`
- Setup Hubs:
  - `$ cd hubs`
  - `$ yarn install`
- Configure Hubs for Cloud9 by editing `webpack.config.js`
  - Set `https` to `false` under `devServer`
  - Add `disableHostCheck: true` under `devServer`
- Run `$ yarn start`
- Preview the running app by clicking on the "Preview" menu item and then "Preview Running Application"
