# Corner Pocket Billiards

Play [Corner Pocket Billiards](https://mostrun.github.io/corner-pocket/) free in your browser. Grab the cue to aim, choose from five AI difficulties, play locally, or connect with another player.

## Online play

Choose **Online opponent** and then **Quick match** to wait for another player. To play with a friend, choose **Invite a friend**, then **Share invite**. Your friend opens the link and selects **Join match**. Keep both pages open while playing.

Online connections use PeerJS Cloud for matchmaking and direct browser connections for gameplay. Some networks cannot establish a direct connection. The public service may be unavailable, and this version has no relay or dedicated matchmaking server.

The bundled PeerJS client is distributed under the MIT license in `peerjs-LICENSE.txt`.

## Publish with GitHub Pages

1. Extract the website ZIP on your computer.
2. Create a public repository named `corner-pocket` on GitHub and add a README when prompted.
3. In the repository, choose **Add file → Upload files**.
4. Upload the contents of the extracted website folder, including `index.html`, `sw.js`, `manifest.webmanifest`, the SVG favicon, and both PNG icons.
5. Commit the changes to the `main` branch. Keep the repository's existing README if GitHub asks about a duplicate.
6. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/(root)`. Save.
7. Wait for GitHub Pages to finish publishing. The address will appear in Pages settings, typically `https://YOUR-USERNAME.github.io/corner-pocket/`.

The site uses a service worker for offline play after the first successful visit. Online play requires both players to exchange connection text and may be unavailable on some networks.
