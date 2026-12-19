# lif-basic

A minimal React webapp for LIF: [lif-basic.pub.site](https://lif-basic.pub.site)

Three files, no build step:

- `package.json`: the name of the app, and its start file in `lif.webapp`
- `main.jsx`: the React app
- `style.css`

[lif-kernel](https://github.com/lif-zone/lif-kernel) loads the source code
directly from npm or GitHub, and transpiles and links it in the browser:
`import` an npm package (`react`, `canvas-confetti`) and it just works.

## Run locally

    npm run serve

Then open http://localhost:3000

## Make your own app

1. Copy this repository, and change the `name` in `package.json`.
2. Edit `main.jsx`.
3. Publish it: push it to GitHub or GitLab, or `npm publish`.
4. Register a domain name in the [wallet](https://wallet.pub.site), and set
   its webapp to your code: `git://github.com/my-user/my-app` or
   `npm:my-app`.

Your app is now live at `https://my-name.pub.site`, and in every other LIF
site.
