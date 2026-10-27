<!-- SPDX-License-Identifier: Apache-2.0 -->
# Getting started

Run the development build on your own computer. No account, hosting provider or application server storage is required.

## Before you start

You need Git, **Node.js 24.22.1**, **npm 11.19.1**, and Chrome or Safari on the same computer. The exact runtime versions come from the [toolchain contract](https://github.com/nextphase-software/nextphase-board/blob/main/docs/architecture/0001-toolchain-v1.md).

Use disposable content. Board currently saves one board in browser storage for this address and browser profile. A different browser or profile starts empty; clearing site data can delete the saved board. Export and import are not available yet.

## Install and run

```sh
git clone https://github.com/nextphase-software/nextphase-board.git
cd nextphase-board
npm --prefix apps/web ci --ignore-scripts --no-audit --no-fund
npm --prefix apps/web run build
npm --prefix apps/web run serve
```

Open **<http://127.0.0.1:4173>**. Use that exact address: `localhost:4173` and network addresses are refused by the local server. Stop the server with Ctrl+C.

## Make your first board

1. Name the board through the upper-left menu.
2. Choose Sticky or Text, place an object on the canvas and type an idea.
3. Add a second idea and move the objects to arrange them.
4. Click **Save** and wait for **Locally saved**.
5. Reload the page to reopen the saved board.

The [Using Board guide](https://github.com/nextphase-software/nextphase-board/wiki/Using-Board) introduces sections, shapes, connectors and keyboard editing.

## Update

Stop the server, run `git pull` from the repository folder, then repeat the install, build and serve commands above. Keep the same browser profile and address to find your saved board. Avoid opening a newer saved board with an older app version.

## If something goes wrong

- **Port in use:** stop the other process using port 4173, then run the serve command again. Changing the address also changes where the browser looks for saved content.
- **Read-only second tab:** close the editing tab, then choose **Retry editing** in the remaining tab.
- **Save blocked on an unnamed board:** enter a valid board name; you can still edit before naming it.
- **Dependency or build error:** include the error and your Node/npm versions in an [issue](https://github.com/nextphase-software/nextphase-board/issues). Keep credentials and private content out of reports.

The [repository try-and-test guide](https://github.com/nextphase-software/nextphase-board/blob/main/docs/guides/try-board.md) contains fuller setup and optional verification procedures. Network hosting, phone access and container deployment are outside the current local preview.
